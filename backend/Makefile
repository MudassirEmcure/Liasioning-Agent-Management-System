# =============================================================================
# Makefile — backend developer commands
# Usage: make <target>
# =============================================================================

.PHONY: help install install-dev run run-dev test test-cov lint format \
        type-check migrate migrate-create migrate-rollback seed \
        docker-up docker-down clean

PYTHON     := python
PIP        := pip
UVICORN    := uvicorn
APP_MODULE := src.main:app
ALEMBIC    := alembic

# ─── Help ────────────────────────────────────────────────────────────────────
help: ## Show this help message
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | \
		awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-22s\033[0m %s\n", $$1, $$2}'

# ─── Install ─────────────────────────────────────────────────────────────────
install: ## Install production dependencies
	$(PIP) install -r requirements/prod.txt

install-dev: ## Install development dependencies + pre-commit hooks
	$(PIP) install -r requirements/dev.txt
	pre-commit install
	pre-commit install --hook-type commit-msg

# ─── Run ─────────────────────────────────────────────────────────────────────
run: ## Start the server (production mode)
	$(UVICORN) $(APP_MODULE) --host 0.0.0.0 --port 8000

run-dev: ## Start the server with hot-reload (development)
	$(UVICORN) $(APP_MODULE) --host 0.0.0.0 --port 8000 --reload

# ─── Tests ───────────────────────────────────────────────────────────────────
test: ## Run the test suite
	pytest -v

test-cov: ## Run tests with coverage report
	pytest --cov=src --cov-report=term-missing --cov-report=html --cov-fail-under=80

# ─── Linting & Formatting ────────────────────────────────────────────────────
lint: ## Lint with ruff (no auto-fix)
	ruff check src tests

lint-fix: ## Lint and auto-fix with ruff
	ruff check --fix src tests

format: ## Format code with ruff
	ruff format src tests

type-check: ## Static type checking with mypy
	mypy src

check: lint type-check ## Run all quality checks (lint + types)

# ─── Database / Migrations ───────────────────────────────────────────────────
migrate: ## Apply all pending migrations
	$(ALEMBIC) upgrade head

migrate-create: ## Create a new migration (usage: make migrate-create MSG="add users table")
	$(ALEMBIC) revision --autogenerate -m "$(MSG)"

migrate-rollback: ## Roll back one migration
	$(ALEMBIC) downgrade -1

migrate-history: ## Show migration history
	$(ALEMBIC) history --verbose

# ─── Seed ────────────────────────────────────────────────────────────────────
seed: ## Seed the database with base data
	$(PYTHON) scripts/seed_data.py

seed-rbac: ## Seed RBAC roles and permissions
	$(PYTHON) scripts/seed_rbac.py

seed-workflow: ## Seed workflow definitions
	$(PYTHON) scripts/seed_workflow.py

# ─── Docker ──────────────────────────────────────────────────────────────────
docker-up: ## Start all services via docker-compose
	docker compose -f deployment/docker/docker-compose.yml up -d

docker-down: ## Stop all services
	docker compose -f deployment/docker/docker-compose.yml down

docker-logs: ## Tail service logs
	docker compose -f deployment/docker/docker-compose.yml logs -f

docker-test: ## Run tests inside Docker
	docker compose -f deployment/docker/docker-compose.test.yml up --abort-on-container-exit

# ─── Cleanup ─────────────────────────────────────────────────────────────────
clean: ## Remove build artifacts and caches
	find . -type d -name __pycache__ -exec rm -rf {} + 2>/dev/null || true
	find . -type f -name "*.pyc" -delete
	rm -rf .pytest_cache .mypy_cache .ruff_cache htmlcov .coverage coverage.xml
