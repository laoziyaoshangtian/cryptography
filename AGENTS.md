# AGENTS.md

## Cursor Cloud specific instructions

This is a **pure documentation repository** (Markdown book about cryptography). There is no source code, no build system, no automated tests, and no native application.

### Services

| Service | How to run | Notes |
|---------|-----------|-------|
| Documentation preview | `docsify serve . --port 3000` | Requires `index.html` at repo root (created during setup). Renders all `.md` files as a browsable website at `http://localhost:3000`. |

### Linting

- **Markdown linting:** `markdownlint-cli2 "**/*.md"` — lints all 20 Markdown files. The repo has many pre-existing lint warnings (line-length, trailing spaces, etc.) that are not regressions.

### Key caveats

- There are no automated tests in this repo.
- The `index.html` file used by docsify is not committed to the repo. If missing, create a minimal docsify `index.html` at the repo root (see docsify docs for the template) before running `docsify serve`.
- Chapter links in `README.md` point to absolute GitHub URLs. When previewing locally with docsify, use the sidebar navigation or docsify hash-routing (e.g., `http://localhost:3000/#/history/README`) to navigate between chapters.
