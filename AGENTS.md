# Repository Guidelines

## Project Structure & Module Organization
- Keep application code in `src/`, organized by feature (`src/api/`, `src/ui/`, `src/lib/`), not by layer-only.
- Put automated tests in `tests/`, mirroring module paths (`src/foo/bar.py` → `tests/foo/test_bar.py`).
- Store reusable helper scripts in `scripts/`; static assets belong in `assets/` or `public/`.
- Configuration should live at the root (`.env.example`, formatter/linter configs). Use `docs/` for design notes and ADRs.

## Build, Test, and Development Commands
- Install dependencies via a single entrypoint: `make setup` if available, or `npm install` / `pip install -r requirements.txt`. Add a helper in `scripts/` if the flow is non-standard.
- Run locally with `make run`, `npm run dev`, or `python -m app` depending on the runtime; document the active command in `README`.
- Build/package with `npm run build` or `python -m build` when producing artifacts.
- Test through `npm test` or `pytest` (ideally wrapped by `make test`); keep a fast loop using `npm test -- --watch` or `pytest -q`.

## Coding Style & Naming Conventions
- Match existing file styles; default to spaces over tabs (2 spaces for JS/TS, 4 for Python).
- Names: camelCase for variables/functions, PascalCase for classes/types, UPPER_SNAKE_CASE for constants; keep filenames kebab-case or snake_case per ecosystem norms.
- Keep modules focused; avoid cyclic imports by extracting shared helpers into `src/lib` or `src/utils`.
- Run formatters/linters before committing (e.g., `npm run lint`, `ruff`, or `flake8`); enable pre-commit hooks if present.

## Testing Guidelines
- Place tests in `tests/` mirroring the code under test; name files `test_<module>.py` or `<module>.spec.ts`.
- Aim for high coverage on core logic and add regression cases for fixed bugs.
- Prefer fixtures/fakes over hitting live services. Use snapshot tests only for stable outputs (schemas, UI render).
- Include small integration tests around critical flows; keep seeds deterministic and timeouts explicit.

## Commit & Pull Request Guidelines
- Write concise, present-tense commit messages; prefer Conventional Commits (`feat: add auth middleware`, `fix: guard null user`).
- Each PR should include a clear summary, linked issue/ticket, test evidence (command output or steps), and screenshots for UI changes.
- Keep PRs small and focused; note follow-ups in the description. Update docs and examples when behavior changes.

## Security & Configuration Tips
- Keep secrets out of the repo; add placeholders to `.env.example` and load via environment variables.
- Check new dependencies for licenses and supply-chain risk; pin versions and lockfiles.
- Validate inputs at boundaries (API handlers, CLI args). Log only non-sensitive diagnostics.
