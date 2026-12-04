# Project context

This file is project-specific guidance, not a Claude Code settings schema.

- Stack: discover from repository manifests and existing source files.
- Architecture: discover existing module boundaries; prefer current patterns.
- Test/lint/typecheck/build commands: discover from manifests, CI and README.
- Runtime requirements: discover; report missing dependencies explicitly.
- Domain constraints: read repository guidance; ask about material ambiguity.
- Additional constraints: none specified yet.

Optional: replace these entries with exact commands and boundaries once known.
Writing the exact build/test commands here saves every agent from rediscovering
them (fewer tokens, the same command each time), e.g.:
- Build: `<command>`; Tests: `<command>`; Focused test: `<command>`
- Required checks for a change: `<which ones>`
- Code index (optional, codebase-memory-mcp): project `<index project name>`;
  refresh: `codebase-memory-mcp cli index_repository` with
  `{"repo_path":"<absolute repository root>","mode":"fast"}` on stdin.
Do not invent a command, silently install dependencies, or report unrun checks
as passing. Run focused relevant tests plus the required repository checks.
