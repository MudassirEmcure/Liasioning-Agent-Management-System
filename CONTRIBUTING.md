# Contributing Guide

Thank you for contributing! Please read this guide before opening a PR.

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Python | ≥ 3.12 | [python.org](https://python.org) |
| Node.js | ≥ 20 LTS | [nodejs.org](https://nodejs.org) |
| pre-commit | ≥ 3.8 | `pip install pre-commit` |
| Docker | latest | [docker.com](https://docker.com) |

## First-time Setup

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
make install-dev                  # installs deps + registers git hooks
cp .env.example .env              # fill in your local values
make migrate                      # apply DB migrations
make seed                         # optional: seed test data
```

### Frontend

```bash
cd frontend
npm install
```

### Register pre-commit hooks (repo root)

```bash
pip install pre-commit
pre-commit install
pre-commit install --hook-type commit-msg
```

## Development Workflow

1. Create a branch from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. Make your changes and commit using [Conventional Commits](https://www.conventionalcommits.org/):
   ```
   feat(auth): add OAuth2 PKCE flow
   fix(orders): correct pagination offset calculation
   docs(readme): update setup instructions
   ```
3. Pre-commit hooks run automatically on `git commit`. To run them manually:
   ```bash
   pre-commit run --all-files
   ```
4. Push and open a Pull Request targeting `main`.

## Commit Message Format

```
<type>(<scope>): <short summary>

[optional body]

[optional footer(s)]
```

Types: `feat` · `fix` · `docs` · `style` · `refactor` · `perf` · `test` · `build` · `ci` · `chore` · `revert`

## Code Quality

### Backend

```bash
make lint        # ruff check
make format      # ruff format
make type-check  # mypy
make test        # pytest
make test-cov    # pytest + coverage report
```

### Frontend

```bash
npm run lint     # eslint
npm run build    # tsc + vite build
npm run test     # vitest --run
```

## Branch Protection

Direct commits to `main` and `master` are **blocked** by the pre-commit hook `no-commit-to-branch`. Always work on a feature branch.
