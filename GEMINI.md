@AGENTS.md

## Gemini / Antigravity specifics

- Run `make validate` and `make catalog` before committing; commit any `README.md` catalog diff.
- Follow the repo's Conventional Commits style (`feat(skills): ...`, `docs: ...`). Do not add `Co-Authored-By` trailers; instead, record the session at the bottom with an `Antigravity-Session: <conversation-id>` (or `Gemini-Session: <id>`) trailer line.
- Package individual skills for upload with `make package name=<skill-name>` (writes `dist/<skill-name>.zip`).
