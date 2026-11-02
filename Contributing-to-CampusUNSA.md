# Contributing to CampusUNSA

## Table of Contents
* [Welcome & Expectations](#welcome--expectations)
* [Local Development Environment Setup](#local-development-environment-setup)
* [Branching & Git Workflow](#branching--git-workflow)
* [Quality Gates & Verification](#quality-gates--verification)
* [Submitting a Pull Request](#submitting-a-pull-request)

---

## Welcome & Expectations

Thank you for contributing to CampusUNSA! Our platform is engineered by and for the UNSA academic community.

### Inviolable Engineering Rules:
1. **Zero Emojis:** Strictly prohibited across all code, docstrings, commits, and PRs.
2. **English Only:** All artifacts must be written in technical English.
3. **No-Force Git Policy:** Never execute `git push --force` or `--force-with-lease`.
4. **TDD First:** Write failing unit tests before implementing business logic (coverage >= 80%).

---

## Local Development Environment Setup

```bash
# 1. Clone repository
git clone https://github.com/MarcoXMarquez/CampusUNSA.git
cd CampusUNSA

# 2. Configure environment
cp .env.example .env

# 3. Bootstrap containerized stack
docker compose up -d

# 4. Verify running health
docker compose ps
```

---

## Quality Gates & Verification

Before submitting any work, run the unified verification oracle:

```bash
# Linux / macOS / WSL
./scripts/verify.sh

# Windows PowerShell
./scripts/verify.ps1
```
