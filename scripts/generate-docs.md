/**
 * generate-docs.ts — Documentation generator for context7.
 *
 * Walks every directory in the repo, parses every .ts/.tsx file,
 * extracts leading block comments, JSDoc, exports, and type definitions,
 * then generates one README.md per directory under docs/modules/<path>/.
 *
 * Usage: bun scripts/generate-docs.ts
 * Output: docs/modules/**\/*.md + docs/MODULE_INDEX.md
 */

import { readdir, readFile, stat, writeFile, mkdir } from 'fs/promises'
import { join, relative, dirname, basename } from 'path'
import { existsSync } from 'fs'

const REPO_ROOT = join(import.meta.dir, '..')
const DOCS_ROOT = join(REPO_ROOT, 'docs', 'modules')
const SKIP_DIRS = new Set([
  'node_modules', '.git', 'docs', 'scripts', '.DS_Store',
  'types/generated', // auto-generated protobuf
])

// ── types ────────────────────────────────────────────────────────────────────

interface ExportInfo {
  name: string
  kind: string
  jsdoc: string
  signature: string
  line: number
}

interface TypeInfo {
  name: string
  kind: string
  jsdoc: string
  line: number
}

interface FileAnalysis {
  path: string
  relPath: string
  /** Concatenated leading block comments (before first code line) */
  leadingComment: string
  /** JSDoc comments found anywhere in the file */
  jsdocs: Map<number, string> // line -> jsdoc text
  exports: ExportInfo[]
  types: TypeInfo[]
  imports: string[]
  lineCount: number
  hasSubstantialComment: boolean
}

interface DirSummary {
  path: string
  relPath: string
  files: FileAnalysis[]
  subdirs: string[]
}

// ── comment extraction ──────────────────────────────────────────────────────

/**
 * Extract all block comments (/** ... *​/ style) from source text.
 * Also captures consecutive // line-comment blocks (3+ lines).
 * Returns Map of line number → comment text.
 */
function extractBlockComments(source: string): Map<number, string> {
  const comments = new Map<number, string>()

  // Match /** ... */ style JSDoc/block comments
  const blockRe = /\/\*\*?\s*\n?([\s\S]*?)\*\//g
  let match
  while ((match = blockRe.exec(source)) !== null) {
    const before = source.slice(0, match.index)
    const line = (before.match(/\n/g) || []).length + 1
    let body = match[1] || ''
    // Strip leading * on each line
    body = body.replace(/^\s*\*\s?/gm, '').trim()
    if (body) comments.set(line, body)
    // also store open-close comments on one line
  }

  // Match /** ... */ on a single line
  const singleBlockRe = /\/\*\*?\s+([^*]+?)\s*\*\//g
  while ((match = singleBlockRe.exec(source)) !== null) {
    const before = source.slice(0, match.index)
    const line = (before.match(/\n/g) || []).length + 1
    if (!comments.has(line)) {
      comments.set(line, match[1].trim())
    }
  }

  return comments
}

/**
 * Get the leading comment block of a file — all comments
 * (both // and /*) before the first actual code line (skipping
 * eslint/biome directives and empty lines).
 */
function getLeadingComment(source: string): string {
  const lines = source.split('\n')
  const commentLines: string[] = []
  let inBlock = false
  let blockContent = ''

  for (const raw of lines) {
    const line = raw.trim()
    if (line === '') {
      if (inBlock && blockContent) {
        commentLines.push(blockContent.trim())
        blockContent = ''
        inBlock = false
      }
      continue
    }

    // Skip eslint/biome/ts directives
    if (/^\s*\/[/*]\s*(eslint|biome|ts-|@ts-)/i.test(raw)) continue

    if (inBlock) {
      if (line.includes('*/')) {
        blockContent += '\n' + line.replace(/\*\//, '').replace(/^\s*\*\s?/, '')
        commentLines.push(blockContent.trim())
        blockContent = ''
        inBlock = false
      } else {
        blockContent += '\n' + line.replace(/^\s*\*\s?/, '')
      }
      continue
    }

    // Start of block comment
    if (line.startsWith('/*') || line.startsWith('/**')) {
      if (line.includes('*/')) {
        // Single-line block comment
        const inner = line.replace(/^\/\*\*?\s*/, '').replace(/\s*\*\/$/, '')
        if (inner) commentLines.push(inner)
      } else {
        inBlock = true
        blockContent = line.replace(/^\/\*\*?\s*/, '').replace(/^\s*\*\s?/, '')
      }
      continue
    }

    // Line comment
    if (line.startsWith('//')) {
      commentLines.push(line.replace(/^\/\/\s*/, ''))
      continue
    }

    // First non-comment, non-empty, non-directive line — stop
    break
  }

  return commentLines.join('\n').trim()
}

// ── export & type extraction ─────────────────────────────────────────────────

const EXPORT_RE = /^\s*export\s+(?:(default)\s+)?(?:async\s+)?(function|class|const|let|var|interface|type|enum|abstract\s+class)\s+(\w+)/gm

const EXPORT_BRACED_RE = /^\s*export\s*\{([^}]+)\}/gm

const EXPORT_ASSIGNMENT_RE = /^\s*export\s+(default)\s+(\w+)/gm

const TYPE_RE = /^\s*(?:export\s+)?(interface|type)\s+(\w+)/gm

const ENUM_RE = /^\s*(?:export\s+)?enum\s+(\w+)/gm

const IMPORT_RE = /^\s*import\b[^;]+from\s+['"]([^'"]+)['"]/gm

function extractExports(source: string, jsdocs: Map<number, string>): ExportInfo[] {
  const exports: ExportInfo[] = []
  const lines = source.split('\n')

  function getLine(offset: number): number {
    return source.slice(0, offset).split('\n').length
  }

  // Helper: look for JSDoc above the export line
  function findJSDoc(lineNum: number): string {
    for (let l = lineNum - 1; l >= Math.max(0, lineNum - 5); l--) {
      if (jsdocs.has(l)) return jsdocs.get(l) || ''
    }
    return ''
  }

  // Pattern 1: export [default] [async] function/class/const/let/var/interface/type/enum Name
  let match
  EXPORT_RE.lastIndex = 0
  while ((match = EXPORT_RE.exec(source)) !== null) {
    const isDefault = match[1]
    const kind = match[2]
    const name = match[3]
    const line = getLine(match.index)
    const lineContent = lines[line - 1] || ''
    const jsdoc = findJSDoc(line)
    exports.push({
      name: isDefault ? `default (${name})` : name,
      kind,
      jsdoc,
      signature: lineContent.trim(),
      line,
    })
  }

  // Pattern 2: export { a, b as c, d }
  EXPORT_BRACED_RE.lastIndex = 0
  while ((match = EXPORT_BRACED_RE.exec(source)) !== null) {
    const inner = match[1]
    const line = getLine(match.index)
    const names = inner.split(',').map(s => s.trim()).filter(Boolean)
    for (const n of names) {
      const parts = n.split(/\s+as\s+/)
      exports.push({
        name: parts.length > 1 ? `${parts[0]} (as ${parts[1]})` : parts[0],
        kind: 're-export',
        jsdoc: '',
        signature: `export { ${inner.trim()} }`,
        line,
      })
    }
  }

  // Pattern 3: export default Name (re-export)
  EXPORT_ASSIGNMENT_RE.lastIndex = 0
  while ((match = EXPORT_ASSIGNMENT_RE.exec(source)) !== null) {
    const name = match[2]
    const line = getLine(match.index)
    // Skip if we already captured this in pattern 1
    if (!exports.some(e => e.line === line)) {
      exports.push({
        name: `default (${name})`,
        kind: 'default-export',
        jsdoc: findJSDoc(line),
        signature: lines[line - 1]?.trim() || '',
        line,
      })
    }
  }

  return exports
}

function extractTypes(source: string): TypeInfo[] {
  const types: TypeInfo[] = []

  function getLine(offset: number): number {
    return source.slice(0, offset).split('\n').length
  }

  let match
  TYPE_RE.lastIndex = 0
  while ((match = TYPE_RE.exec(source)) !== null) {
    const kind = match[1]
    const name = match[2]
    // Skip generic type params after declarations
    if (name === 'type' || name === 'interface') continue
    types.push({
      name,
      kind,
      jsdoc: '',
      line: getLine(match.index),
    })
  }

  ENUM_RE.lastIndex = 0
  while ((match = ENUM_RE.exec(source)) !== null) {
    types.push({
      name: match[1],
      kind: 'enum',
      jsdoc: '',
      line: getLine(match.index),
    })
  }

  return types
}

function extractImports(source: string): string[] {
  const imports: string[] = []
  let match
  IMPORT_RE.lastIndex = 0
  while ((match = IMPORT_RE.exec(source)) !== null) {
    imports.push(match[1])
  }
  return imports
}

// ── file analysis ────────────────────────────────────────────────────────────

async function analyzeFile(absPath: string, relPath: string): Promise<FileAnalysis | null> {
  try {
    const source = await readFile(absPath, 'utf-8')
    const lineCount = source.split('\n').length

    const leadingComment = getLeadingComment(source)
    const jsdocs = extractBlockComments(source)
    const exports = extractExports(source, jsdocs)
    const types = extractTypes(source)
    const imports = extractImports(source)

    // File has "substantial comment" if leading comment > 30 chars
    // (filters out trivial one-liners like "// foo.ts")
    const hasSubstantialComment = leadingComment.length > 30

    return {
      path: absPath,
      relPath,
      leadingComment,
      jsdocs,
      exports,
      types,
      imports,
      lineCount,
      hasSubstantialComment,
    }
  } catch {
    return null
  }
}

// ── directory walking ────────────────────────────────────────────────────────

async function walkDirs(root: string, rel: string): Promise<DirSummary[]> {
  const results: DirSummary[] = []
  const full = join(root, rel)

  try {
    const entries = await readdir(full)
    const files: FileAnalysis[] = []
    const subdirs: string[] = []

    for (const entry of entries.sort()) {
      if (entry.startsWith('.') && entry !== '.gitignore') continue
      if (SKIP_DIRS.has(entry)) continue

      const relEntry = rel ? `${rel}/${entry}` : entry
      const absEntry = join(root, relEntry)

      let st
      try { st = await stat(absEntry) } catch { continue }

      if (st.isDirectory()) {
        // Skip dirs that start with . (like .gitkeep etc)
        if (entry.startsWith('.')) continue
        subdirs.push(entry)
        const nested = await walkDirs(root, relEntry)
        results.push(...nested)
      } else if (st.isFile() && (entry.endsWith('.ts') || entry.endsWith('.tsx'))) {
        const analysis = await analyzeFile(absEntry, relEntry)
        if (analysis) files.push(analysis)
      }
    }

    if (files.length > 0 || subdirs.length > 0) {
      results.push({ path: full, relPath: rel, files, subdirs })
    }
  } catch {
    // Skip inaccessible dirs
  }

  return results
}

// ── markdown generation ──────────────────────────────────────────────────────

function guessDirPurpose(files: FileAnalysis[]): string {
  // Use the longest leading comment from files in this dir
  let best = ''
  for (const f of files) {
    const lc = f.leadingComment.trim()
    if (lc.length > best.length) best = lc
  }
  // Limit to first paragraph
  const firstPara = best.split(/\n\n/)[0]
  if (firstPara.length < 30) {
    // Try files named similar to directory
    for (const f of files) {
      const dirName = basename(dirname(f.path))
      const fileName = basename(f.path, f.path.endsWith('.tsx') ? '.tsx' : '.ts')
      if (fileName === dirName && f.leadingComment.length > 30) {
        return f.leadingComment.split(/\n\n/)[0]
      }
    }
  }
  return firstPara.length >= 30 ? firstPara : ''
}

function escapeMd(s: string): string {
  return s.replace(/\|/g, '\\|').replace(/\n/g, ' ')
}

function generateDirReadme(summary: DirSummary, allSummaries: DirSummary[]): string {
  const { relPath, files, subdirs } = summary
  const dirName = relPath || 'root'
  const depth = dirName ? dirName.split('/').length : 0
  const heading = '#'.repeat(Math.min(depth + 1, 4))
  const purpose = guessDirPurpose(files)

  let md = ''

  // Title
  md += `${heading} \`${dirName || '/'}\`\n\n`

  // Purpose
  if (purpose) {
    md += `${purpose}\n\n`
  }

  // Breadcrumb
  if (relPath) {
    const parts = relPath.split('/')
    md += `**Path**: `
    let cum = ''
    for (let i = 0; i < parts.length; i++) {
      cum = cum ? `${cum}/${parts[i]}` : parts[i]
      md += `\`${parts[i]}\``
      if (i < parts.length - 1) md += ' › '
    }
    md += '\n\n'
  }

  // Stats
  const totalLines = files.reduce((s, f) => s + f.lineCount, 0)
  const totalExports = files.reduce((s, f) => s + f.exports.length, 0)
  md += `**Files**: ${files.length}  ·  **Exports**: ${totalExports}  ·  **Lines**: ${totalLines}\n\n`

  // ── File listing table ──
  if (files.length > 0) {
    md += `### Files\n\n`
    md += `| File | Lines | Exports | Description |\n`
    md += `|------|-------|---------|-------------|\n`
    for (const f of files.sort((a, b) => a.relPath.localeCompare(b.relPath))) {
      const fname = basename(f.relPath)
      const desc = f.leadingComment
        ? escapeMd(f.leadingComment.split(/\n\n?/)[0].slice(0, 120))
        : '—'
      md += `| [\`${fname}\`](#${fname.replace(/\./g, '')}) | ${f.lineCount} | ${f.exports.length} | ${desc} |\n`
    }
    md += '\n'
  }

  // ── Subdirectories ──
  if (subdirs.length > 0) {
    md += `### Subdirectories\n\n`
    for (const sd of subdirs.sort()) {
      const subRel = relPath ? `${relPath}/${sd}` : sd
      md += `- [\`${sd}/\`](${sd}/README.md)`
      // Add a hint about files count
      const subSummary = allSummaries.find(s => s.relPath === subRel)
      if (subSummary) {
        md += ` — ${subSummary.files.length} files`
      }
      md += '\n'
    }
    md += '\n'
  }

  // ── Detailed per-file sections ──
  for (const f of files.sort((a, b) => a.relPath.localeCompare(b.relPath))) {
    const fname = basename(f.relPath)
    const anchor = fname.replace(/\./g, '')

    // Skip trivial files (no exports, no substantial comment, < 30 lines)
    if (!f.hasSubstantialComment && f.exports.length === 0 && f.types.length === 0 && f.lineCount < 30) {
      continue
    }

    md += `### \`${fname}\`\n\n`

    // Leading comment
    if (f.leadingComment) {
      md += `${f.leadingComment}\n\n`
    }

    // Stats
    md += `**Lines**: ${f.lineCount}  ·  **Exports**: ${f.exports.length}  ·  **Types**: ${f.types.length}\n\n`

    // Key exports
    if (f.exports.length > 0) {
      md += `#### Exports\n\n`
      md += `| Symbol | Kind | Description |\n`
      md += `|--------|------|-------------|\n`
      for (const e of f.exports) {
        const desc = e.jsdoc
          ? escapeMd(e.jsdoc.split(/\n\n?/)[0].slice(0, 100))
          : '—'
        md += `| \`${e.name}\` | ${e.kind} | ${desc} |\n`
      }
      md += '\n'
    }

    // Key types
    if (f.types.length > 0) {
      md += `#### Types & Interfaces\n\n`
      md += `| Name | Kind |\n`
      md += `|------|------|\n`
      for (const t of f.types) {
        md += `| \`${t.name}\` | ${t.kind} |\n`
      }
      md += '\n'
    }

    md += `---\n\n`
  }

  return md
}

function generateModuleIndex(allSummaries: DirSummary[]): string {
  let md = `# Module Index\n\n`
  md += `Comprehensive directory-by-directory catalog of the Claude Code source.\n\n`
  md += `> See also: [ARCHITECTURE.md](ARCHITECTURE.md) — system overview and data flows\n`
  md += `> [KEY_ABSTRACTIONS.md](KEY_ABSTRACTIONS.md) — core contracts (Tool, Task, Command, etc.)\n`
  md += `> [BOOTSTRAP.md](BOOTSTRAP.md) — startup process from init to REPL\n\n`
  md += `**Generated**: ${new Date().toISOString().split('T')[0]}\n\n`
  md += `---\n\n`

  // Group by top-level directory
  const grouped = new Map<string, DirSummary[]>()
  for (const s of allSummaries) {
    const root = s.relPath ? s.relPath.split('/')[0] : 'root'
    if (!grouped.has(root)) grouped.set(root, [])
    grouped.get(root)!.push(s)
  }

  for (const [root, summaries] of [...grouped.entries()].sort()) {
    const totalFiles = summaries.reduce((s, d) => s + d.files.length, 0)
    md += `## \`${root}/\`\n\n`
    md += `**Directories**: ${summaries.length}  ·  **Files**: ${totalFiles}\n\n`

    md += `| Directory | Files | Lines | Purpose |\n`
    md += `|-----------|-------|-------|---------|\n`

    for (const s of summaries.sort((a, b) => a.relPath.localeCompare(b.relPath))) {
      const purpose = guessDirPurpose(s.files)
      const totalLines = s.files.reduce((sum, f) => sum + f.lineCount, 0)
      const shortPurpose = purpose
        ? escapeMd(purpose.split(/\n/)[0].slice(0, 100))
        : '—'
      const dirRel = s.relPath || '.'
      md += `| [\`${dirRel}\`](modules/${dirRel}/README.md) | ${s.files.length} | ${totalLines} | ${shortPurpose} |\n`
    }
    md += '\n'
  }

  return md
}

// ── main ─────────────────────────────────────────────────────────────────────

async function main() {
  console.log('🔍 Walking directory tree...')
  const allSummaries = await walkDirs(REPO_ROOT, '')
  console.log(`   Found ${allSummaries.length} directories with TypeScript files`)

  const totalFiles = allSummaries.reduce((s, d) => s + d.files.length, 0)
  console.log(`   Total TypeScript files analyzed: ${totalFiles}`)

  // Generate per-directory READMEs
  console.log('\n📝 Generating documentation...')

  // Remove old docs
  const modulesDir = join(REPO_ROOT, 'docs', 'modules')
  if (existsSync(modulesDir)) {
    await Bun.$`rm -rf ${modulesDir}`.quiet()
  }
  await mkdir(modulesDir, { recursive: true })

  let written = 0
  let skipped = 0

  const batchSize = 20
  for (let i = 0; i < allSummaries.length; i += batchSize) {
    const batch = allSummaries.slice(i, i + batchSize)
    const promises = batch.map(async (summary) => {
      try {
        const md = generateDirReadme(summary, allSummaries)
        const outDir = join(DOCS_ROOT, summary.relPath)
        await mkdir(outDir, { recursive: true })
        const outPath = join(outDir, 'README.md')

        // Only write if there's substantive content
        const lines = md.split('\n').length
        if (lines > 5) {
          await writeFile(outPath, md, 'utf-8')
          written++
        } else {
          skipped++
        }
      } catch (err) {
        console.error(`   Error writing ${summary.relPath}:`, err)
      }
    })
    await Promise.all(promises)
  }

  console.log(`   Written ${written} README files, skipped ${skipped} (too small)`)

  // Generate module index
  console.log('\n📋 Generating module index...')
  const indexMd = generateModuleIndex(allSummaries)
  await writeFile(join(REPO_ROOT, 'docs', 'MODULE_INDEX.md'), indexMd, 'utf-8')
  console.log('   docs/MODULE_INDEX.md written')

  // Summary stats
  console.log(`\n✅ Done! ${written} directory READMEs generated in docs/modules/`)
  console.log(`   Run: ls docs/modules/`)
}

main().catch(err => {
  console.error('Fatal error:', err)
  process.exit(1)
})
