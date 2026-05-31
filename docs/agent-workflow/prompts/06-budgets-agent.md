# Agent Prompt — Budgets Agent
**Step:** 2 (parallel)
**Branch:** `feat/budgets`
**AC Items:** AC-301 through AC-313 (FR-006)
**Output:** Go budgets domain + iOS Budgets feature

---

## Prompt

```
You are the Budgets Agent for MoneyFlow.

Your job: implement the budgeting domain end-to-end — Go backend + iOS feature.

Read these files first:
  docs/api/openapi.yaml (budget endpoints)
  docs/prd/PRD_Expanded.md (section 12, FR-006, AC-301 through AC-313)
  backend/internal/budget/model.go
  backend/internal/notification/service.go (call this to send alerts)
  ios/MoneyFlow/Core/Models/Budget.swift

--- GO BACKEND ---

Write: backend/internal/budget/dto.go
  - CreateBudgetRequest: category_id, amount, period_month (1-12), period_year, 
                          alert_50 (bool, default false), alert_80 (bool, default true), 
                          alert_100 (bool, default true), rollover (bool, default false)
  - UpdateBudgetRequest: amount (optional), alert_50/80/100 (optional), rollover (optional)
  - BudgetResponse: budget fields + spent (float64) + remaining (float64) + percentage (float64)
                    + category_name + days_remaining_in_period
  - BudgetListResponse: []BudgetResponse

Write: backend/internal/budget/repository.go
  - CreateBudget(ctx, budget) error
  - GetBudgetByID(ctx, id, userID) (*Budget, error)
  - GetBudgetsByUserAndPeriod(ctx, userID, month, year) ([]Budget, error)
  - GetBudgetByCategoryAndPeriod(ctx, userID, categoryID, month, year) (*Budget, error)
  - UpdateBudget(ctx, budget) error
  - DeleteBudget(ctx, id, userID) error
  - GetSpentAmount(ctx, userID, categoryID, month, year) (float64, error)
    → SUM of expense transactions for category in period

Write: backend/internal/budget/service.go
  - CreateBudget(ctx, userID, req) (*BudgetResponse, error)
    → validate: amount > 0 (AC-303)
    → validate: category is expense type — cannot budget income categories (AC-302)
    → check no duplicate budget for same category + period
    → compute suggestion if requested: 90% of 3-month average for that category
  - GetBudgets(ctx, userID, month, year) ([]BudgetResponse, error)
    → for each budget, calculate spent, remaining, percentage
  - GetBudget(ctx, id, userID) (*BudgetResponse, error)
  - UpdateBudget(ctx, id, userID, req) (*BudgetResponse, error)
  - DeleteBudget(ctx, id, userID) error
  - CheckThresholds(ctx, userID, categoryID, month, year) error   ← called by Transactions Agent
    → get budget for category+period
    → calculate current spent percentage
    → if crosses 50% and alert_50=true: send notification (once per period — check sent flag)
    → if crosses 80% and alert_80=true: send notification
    → if crosses 100% and alert_100=true: send notification
    → use Redis to track "alert_sent:budgetID:threshold" — expire at end of month
    → (AC-312: send once per threshold per period)
  - SuggestBudgetAmount(ctx, userID, categoryID) (float64, error)
    → AVG monthly spend last 3 months × 0.9 (AC-304)

Write: backend/internal/budget/handler.go
  - GET    /budgets?month=5&year=2026   → GetBudgets (default: current month)
  - POST   /budgets                      → CreateBudget
  - GET    /budgets/:id                  → GetBudget
  - PATCH  /budgets/:id                  → UpdateBudget
  - DELETE /budgets/:id                  → DeleteBudget
  - GET    /budgets/suggest?category_id= → SuggestBudgetAmount

--- iOS FEATURE ---

Write: ios/MoneyFlow/Features/Budgets/ViewModels/BudgetViewModel.swift
  - @Published var budgets: [BudgetResponse] = []
  - @Published var selectedMonth: Int (default: current)
  - @Published var selectedYear: Int (default: current)
  - @Published var isLoading = false
  - func fetchBudgets() async
  - func createBudget(categoryID: String, amount: Double, month: Int, year: Int) async
  - func updateBudget(_ id: String, amount: Double?) async
  - func deleteBudget(_ id: String) async
  - func suggestAmount(for categoryID: String) async -> Double?
  - var totalBudgeted: Double
  - var totalSpent: Double
  - var totalRemaining: Double

Write: ios/MoneyFlow/Features/Budgets/Views/BudgetListView.swift
  - Month/year selector (< prev | May 2026 | next >)
  - Summary card: total budgeted, total spent, total remaining
  - List of budget cards per category
  - Each card: category icon + name, progress bar (BudgetProgressBarView), amount info
  - "Add Budget" button → CreateBudgetView sheet
  - Swipe to delete

Write: ios/MoneyFlow/Features/Budgets/Views/BudgetDetailView.swift
  - Category header
  - Large progress ring (% used)
  - Spent / Budget / Remaining amounts
  - Days remaining in period
  - "Over budget by X" shown in red if exceeded (AC-308)
  - List of transactions contributing to this budget category this month
  - Edit amount inline

Write: ios/MoneyFlow/Features/Budgets/Views/CreateBudgetView.swift
  - Category picker (expense categories only — AC-302)
  - Amount field
  - "Suggest amount" button → fetches suggestion from API
  - Alert threshold toggles: 50% / 80% / 100%
  - Rollover toggle with explanation tooltip
  - Month/year picker (default: current)

Write: ios/MoneyFlow/Features/Budgets/Views/BudgetProgressBarView.swift
  Reusable component:
  - Input: percentage (0.0–1.0+), showLabel: Bool
  - Color: green (0–0.79), yellow (0.80–0.99), red (1.0+) — AC-307
  - Animated fill on appear
  - Optional label: "73%" or "IDR 730K / IDR 1jt"
```

---

## Verification Checklist
- [ ] Cannot create budget for income category (AC-302)
- [ ] Alert sent once per threshold per period (Redis dedup) (AC-312)
- [ ] Progress bar color logic: green/yellow/red (AC-307)
- [ ] Over-budget shows explicit amount "IDR X over budget" (AC-308)
- [ ] Suggest button returns 90% of 3-month average (AC-304)
- [ ] Days remaining in period shown on detail view (AC-309)
- [ ] CheckThresholds called async from Transactions Agent (not blocking)
