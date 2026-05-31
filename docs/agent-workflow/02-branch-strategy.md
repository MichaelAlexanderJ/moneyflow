# MoneyFlow — Branch Strategy
Last Updated: 2026-05-31

---

## Branch Model

```
main                    ← production-ready, protected
  └── develop           ← integration branch, all domains merge here first
        ├── feat/schema            (Step 1 — sequential)
        ├── feat/models            (Step 1 — sequential)
        ├── feat/core-ios          (Step 1 — sequential)
        ├── feat/auth              (Step 2 — parallel)
        ├── feat/accounts          (Step 2 — parallel)
        ├── feat/transactions      (Step 2 — parallel)
        ├── feat/budgets           (Step 2 — parallel)
        ├── feat/goals             (Step 2 — parallel)
        ├── feat/analytics         (Step 2 — parallel)
        ├── feat/notifications     (Step 2 — parallel)
        ├── feat/infra             (Step 3 — independent)
        └── feat/integration-tests (Step 4 — after Step 2)
```

---

## Rules

1. **Never commit directly to `main` or `develop`** — all work via feature branches
2. **One domain = one branch** — agents do not share branches
3. **Merge order for Step 1:** schema → models → core-ios (sequential, each waits for previous)
4. **Merge to `develop` first** — only `develop` → `main` after full integration test pass
5. **Reviewer agent runs on every PR** — no merge without reviewer output attached to PR description

---

## Branch Lifecycle

```
git checkout develop
git checkout -b feat/auth        ← agent starts here

... agent writes code ...

git add backend/internal/auth/ ios/MoneyFlow/Features/Auth/
git commit -m "feat(auth): implement auth domain"
git push origin feat/auth

→ open PR: feat/auth → develop
→ run Reviewer Agent on diff
→ fix findings
→ merge to develop
→ delete branch
```

---

## Naming Conventions

| Type | Pattern | Example |
|---|---|---|
| Feature | `feat/<domain>` | `feat/auth`, `feat/transactions` |
| Bug fix | `fix/<domain>-<short-desc>` | `fix/auth-token-expiry` |
| Infra | `feat/infra` | — |
| Hotfix | `hotfix/<desc>` | `hotfix/budget-calculation` |
| Docs | `docs/<desc>` | `docs/openapi-update` |

---

## Commit Message Format

Follow Conventional Commits:

```
feat(auth): implement JWT login and refresh endpoints

- POST /auth/login returns access + refresh tokens
- POST /auth/refresh rotates tokens
- Rate limit: 10 req/min enforced

AC-001, AC-002, AC-010, AC-011 covered.
```

Format: `type(scope): short description`
Types: `feat`, `fix`, `chore`, `docs`, `test`, `refactor`
Scope: domain name (`auth`, `transaction`, `budget`, etc.)

**Always reference AC IDs** covered by the commit.

---

## PR Template

When opening PR, include:

```markdown
## Domain
[auth / accounts / transactions / budgets / goals / analytics / notifications / infra]

## AC Items Covered
- AC-001: ...
- AC-002: ...

## Changes
- backend/internal/auth/handler.go — login, refresh, logout endpoints
- backend/internal/auth/service.go — JWT issue/validate, bcrypt
- ios/MoneyFlow/Features/Auth/ — LoginView, RegisterView, AuthViewModel

## Reviewer Agent Output
[paste reviewer agent findings here]

## Checklist
- [ ] OpenAPI spec matches implementation
- [ ] go build ./... passes
- [ ] Unit tests pass
- [ ] No hardcoded secrets
- [ ] All AC items listed above verified manually
```

---

## Conflict Resolution

If two agents produce conflicting code (e.g., different User model fields):
1. Run Investigator agent: "find all usages of User struct across codebase"
2. Fix `docs/api/openapi.yaml` as canonical source
3. Builder agent updates conflicting file to match spec
4. Re-run Reviewer agent on fix
