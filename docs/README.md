# Claude Code — Documentation

Comprehensive documentation of the Claude Code source code (TypeScript, Bun runtime, ~512K lines across ~1,900 files in ~300 directories).

## Documentation types

### Architecture & Design
- **[ARCHITECTURE.md](ARCHITECTURE.md)** — Layered architecture diagram, app lifecycle, subsystem connectivity, data flow diagrams
- **[KEY_ABSTRACTIONS.md](KEY_ABSTRACTIONS.md)** — The six core contracts (Tool, Task, Command, Agent, Message, AppState) and cross-cutting systems (permissions, hooks, plugins, MCP)
- **[BOOTSTRAP.md](BOOTSTRAP.md)** — Startup process from `process.argv` through `init()` and `setup()` to the REPL prompt, including performance checkpoints

### Module Catalog
- **[MODULE_INDEX.md](MODULE_INDEX.md)** — Every directory in the repo with file counts, line counts, and one-line purpose descriptions. The primary lookup table for finding modules.

### Per-Directory Reference
- **[modules/](modules/)** — 283 directory-specific README files, one per directory. Each contains:
  - Directory purpose (extracted from inline developer comments)
  - Complete file listing with descriptions
  - All exported symbols with JSDoc annotations
  - Type and interface definitions
  - Subdirectory cross-references

## How to use this documentation

1. **To understand the architecture**: Start with `ARCHITECTURE.md`, then `KEY_ABSTRACTIONS.md`
2. **To trace the startup flow**: Read `BOOTSTRAP.md`
3. **To find a specific module**: Use `MODULE_INDEX.md` to locate the directory, then read its README in `modules/<path>/README.md`
4. **To understand a specific file**: Navigate to its directory's README for exports, types, and inline developer comments
5. **For context7 retrieval**: All files are structured Markdown with clear headings, designed for embedding-based retrieval

## File Statistics

| Metric | Count |
|--------|-------|
| Total documentation files | 287 |
| Hand-written architecture docs | 3 |
| Auto-generated directory READMEs | 283 |
| Module index | 1 |
| Source files documented | ~1,900 |
| Source directories documented | 283 |

## Regeneration

To regenerate the `modules/` directory documentation after source changes:

```bash
bun scripts/generate-docs.ts
```
