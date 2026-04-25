# Contributing to NotebookLM Claude Code Skill

This is a personal fork of [PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) maintained for use in a professional development environment.

## Fork Purpose

- Personal skill collection and reference
- Integration with vendored Claude Code skillpack
- Potential enhancements for local workflow

## Development Workflow

### Branch Strategy

- **`master`** -- Stable, mirrors upstream with local additions
- **`feature/*`** -- New features or enhancements
- **`fix/*`** -- Bug fixes
- Never commit directly to `master`

### Making Changes

1. Create a feature branch from `master`:
   ```bash
   git checkout -b feature/descriptive-name
   ```
2. Make changes and commit with descriptive messages:
   ```bash
   git commit -m "type: descriptive message"
   ```
   Commit types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`
3. Push and create a pull request:
   ```bash
   git push origin feature/descriptive-name
   ```
4. Merge via PR after review

### Syncing with Upstream

```bash
git fetch upstream
git checkout master
git merge upstream/master
```

Resolve conflicts carefully -- preserve local additions (FORK-NOTICE.md, CONTRIBUTING.md, .github/).

## Quality Standards

- All Python scripts must run cleanly through the `run.py` wrapper
- Sensitive data (`data/`, `.env`, auth tokens) must never be committed
- Test changes locally before pushing
- Keep `.gitignore` updated for any new artifact types

## Security

- **Never commit** contents of the `data/` directory
- **Never commit** `.env` files or authentication tokens
- Use a dedicated Google account for automation (recommended)
- Review upstream changes before merging for supply chain safety

## Attribution

This fork maintains full attribution to the original [PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) project. See `FORK-NOTICE.md`.
