# MoneyFlow — Agent Workflow Overview
Last Updated: 2026-05-31

---

## Philosophy

Each agent owns one domain end-to-end. No agent touches another agent's domain.
`docs/api/openapi.yaml` is the source of truth — all agents treat it as contract. Never deviate.

---

## Agent Types

| Type | Use When | Output |
|---|---|---|
| **Investigator** | Locating code, mapping dependencies, auditing AC coverage | File:line table, no fixes |
| **Builder** | Implementing 1–2 files in one domain | Working code, no scope creep |
| **Reviewer** | Auditing a diff before merge | Severity-tagged findings per AC |
| **Orchestrator** | You (main thread) | Task assignment, conflict resolution |

---

## Dependency Map

```
Step 1 (sequential):
  Schema Agent        → writes 9 SQL migrations
      ↓
  Models Agent        → Go structs + Swift Codable from schema
      ↓
  Core iOS Agent      → APIClient, AuthManager, KeychainManager

Step 2 (parallel — unblocked after Step 1):
  Auth Agent          → auth domain (Go + iOS)
  Accounts Agent      → account domain (Go + iOS)
  Transactions Agent  → transaction domain (Go + iOS)
  Budgets Agent       → budget domain (Go + iOS)
  Goals Agent         → goal domain (Go + iOS)
  Analytics Agent     → analytics domain (Go + iOS)
  Notifications Agent → notification domain (Go + iOS)

Step 3 (parallel — independent from Step 1):
  Infra Agent         → Docker, Terraform, CI/CD (starts day 1)

Step 4 (after Step 2 complete):
  Integration Agent   → cross-domain integration tests
  Reviewer Agent      → audits each domain PR before merge
```

---

## Parallel Track Layout

```
┌─────────────────────────────────────────────────────────────┐
│  ORCHESTRATOR (main Claude thread)                          │
│  - assigns tasks to agents                                  │
│  - resolves interface conflicts                             │
│  - approves PRs after reviewer output                       │
└────────┬──────────────┬──────────────┬──────────────────────┘
         │              │              │
    BACKEND          iOS APP       INFRA/CI
    AGENTS           AGENTS        AGENTS
    (Go)             (Swift)       (Terraform/GH Actions)
```

---

## Per-Domain Agent Flow

```
Builder writes:
  Go:    handler.go → service.go → repository.go → dto.go
  Swift: FeatureViewModel.swift → FeatureView files
      ↓
Investigator verifies:
  Go response structs match Swift Codable structs
  All AC items from PRD addressed in code
      ↓
Reviewer audits diff:
  Correctness, security, edge cases
  Maps findings to AC-xxx IDs from PRD
      ↓
Orchestrator approves → merge to main
```

---

## Interface Contract Rule

**All agents MUST:**
1. Read `docs/api/openapi.yaml` before writing any handler or API client code
2. Never add fields not in the OpenAPI spec without updating the spec first
3. Match JSON field names exactly between Go (`json:"field_name"`) and Swift (`CodingKeys`)

**Conflict resolution:** If Go response and Swift model disagree → fix OpenAPI spec first, then both sides update.

---

## Branch Strategy

See `docs/agent-workflow/02-branch-strategy.md`

---

## Agent Prompts Index

| # | Agent | Prompt File |
|---|---|---|
| 00 | Schema | `prompts/00-schema-agent.md` |
| 01 | Models | `prompts/01-models-agent.md` |
| 02 | Core iOS | `prompts/02-core-ios-agent.md` |
| 03 | Auth | `prompts/03-auth-agent.md` |
| 04 | Accounts | `prompts/04-accounts-agent.md` |
| 05 | Transactions | `prompts/05-transactions-agent.md` |
| 06 | Budgets | `prompts/06-budgets-agent.md` |
| 07 | Goals | `prompts/07-goals-agent.md` |
| 08 | Analytics | `prompts/08-analytics-agent.md` |
| 09 | Notifications | `prompts/09-notifications-agent.md` |
| 10 | Infra | `prompts/10-infra-agent.md` |
| 11 | Integration Tests | `prompts/11-integration-test-agent.md` |
| 12 | Reviewer | `prompts/12-reviewer-agent.md` |

---

## Quality Gates (before any merge)

- [ ] All AC items for domain covered (check PRD `docs/prd/PRD_Expanded.md`)
- [ ] OpenAPI spec matches implementation
- [ ] Reviewer agent output: no CRITICAL or HIGH findings unresolved
- [ ] Go: `go build ./...` passes
- [ ] Swift: `xcodebuild test` passes (unit tests)
- [ ] No hardcoded secrets, no `.env` values in code
