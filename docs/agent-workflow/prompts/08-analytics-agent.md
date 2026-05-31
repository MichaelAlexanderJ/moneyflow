# Agent Prompt — Analytics Agent
**Step:** 2 (parallel)
**Branch:** `feat/analytics`
**AC Items:** AC-501 through AC-515 (FR-009, section 14)
**Output:** Go analytics domain + iOS Analytics feature

---

## Prompt

```
You are the Analytics Agent for MoneyFlow.

Your job: implement the analytics and reporting domain end-to-end.

Read these files first:
  docs/api/openapi.yaml (analytics endpoints)
  docs/prd/PRD_Expanded.md (section 14, FR-009, AC-501 through AC-515)
  backend/internal/analytics/model.go (if exists — analytics has no DB table, queries transactions)
  backend/pkg/database/database.go
  ios/MoneyFlow/Core/Models/ (Transaction, Account, Category)

--- GO BACKEND ---

Write: backend/internal/analytics/dto.go
  DateRange struct: from (string YYYY-MM-DD), to (string YYYY-MM-DD), preset (enum: current_month/last_3_months/last_6_months/last_year/custom)

  SpendingByCategoryResponse:
    items: []{category_id, category_name, category_icon, category_color, total, percentage}
    total_expense: float64
    period: DateRange

  IncomeExpenseResponse:
    periods: []{label (string), income, expense, net}
    granularity: "week" | "month"
    total_income, total_expense, total_net: float64

  CashFlowResponse:
    points: []{date (YYYY-MM-DD), income, expense, net, cumulative_net}
    period: DateRange

  NetWorthResponse:
    points: []{date (YYYY-MM-DD), total_balance}
    current_net_worth: float64

  SavingsRateResponse:
    rate: float64 (percentage)
    income: float64
    expense: float64
    net: float64
    period: DateRange

Write: backend/internal/analytics/repository.go
  All methods run SQL against transactions table (no separate analytics table).
  Cache results in Redis for 10 minutes (key: "analytics:{userID}:{type}:{hash_of_params}").

  - GetSpendingByCategory(ctx, userID, from, to time.Time) ([]CategorySpend, error)
    SQL: SELECT category_id, SUM(amount) FROM transactions 
         WHERE user_id=? AND type='expense' AND date BETWEEN ? AND ?
         GROUP BY category_id ORDER BY SUM(amount) DESC

  - GetIncomeExpenseByPeriod(ctx, userID, from, to time.Time, granularity string) ([]PeriodSummary, error)
    SQL: GROUP BY DATE_TRUNC(granularity, date)

  - GetDailyCashFlow(ctx, userID, from, to time.Time) ([]DailyFlow, error)
    SQL: daily income and expense, then compute cumulative_net in Go

  - GetNetWorthOverTime(ctx, userID) ([]NetWorthPoint, error)
    Strategy: sample monthly snapshots from transaction history
    For each month: sum all account balances as of end of that month

  - GetSavingsRate(ctx, userID, from, to time.Time) (*SavingsRateSummary, error)
    SQL: SUM income and SUM expense in period, compute rate = (income-expense)/income × 100

Write: backend/internal/analytics/service.go
  - GetSpendingByCategory(ctx, userID, req) (*SpendingByCategoryResponse, error)
    → resolve DateRange preset to from/to dates
    → group top 6 categories, rest into "Other" (AC-501)
    → compute percentage per category
  - GetIncomeExpense(ctx, userID, req) (*IncomeExpenseResponse, error)
  - GetCashFlow(ctx, userID, req) (*CashFlowResponse, error)
  - GetNetWorth(ctx, userID) (*NetWorthResponse, error)
  - GetSavingsRate(ctx, userID, req) (*SavingsRateResponse, error)

Write: backend/internal/analytics/handler.go
  - GET /analytics/spending?preset=current_month&from=&to=
  - GET /analytics/income-expense?preset=last_3_months&granularity=week
  - GET /analytics/cashflow?preset=current_month
  - GET /analytics/net-worth
  - GET /analytics/savings-rate?preset=current_month

--- iOS FEATURE ---

Write: ios/MoneyFlow/Features/Analytics/ViewModels/AnalyticsViewModel.swift
  - @Published var selectedPreset: DatePreset = .currentMonth
  - @Published var customFrom: Date?
  - @Published var customTo: Date?
  - @Published var spendingData: SpendingByCategoryResponse?
  - @Published var incomeExpenseData: IncomeExpenseResponse?
  - @Published var cashFlowData: CashFlowResponse?
  - @Published var netWorthData: NetWorthResponse?
  - @Published var savingsRateData: SavingsRateResponse?
  - @Published var isLoading = false
  - func fetchAll() async  — parallel fetch all 5 endpoints
  - func changePreset(_ preset: DatePreset) async

Write: ios/MoneyFlow/Features/Analytics/Views/DateRangeSelectorView.swift
  Reusable preset chip bar:
  - Chips: "This Month" / "Last 3M" / "Last 6M" / "Last Year" / "Custom"
  - "Custom" shows date range picker sheet
  - Binding to selected preset

Write: ios/MoneyFlow/Features/Analytics/Views/AnalyticsView.swift
  - Tab entry view
  - DateRangeSelectorView at top
  - Vertical scroll with:
    1. Spending by Category card
    2. Income vs Expense card
    3. Cash Flow card
    4. Net Worth card
    5. Savings Rate card
  - Each card has "See Detail" button (future: drill-down)
  - Loading skeleton while fetching

Write: ios/MoneyFlow/Features/Analytics/Views/SpendingPieChartView.swift
  Using Swift Charts (iOS 16+):
  - SectorMark pie chart (top 6 + Other)
  - Legend below chart: color dot + category name + amount + percentage
  - Tap pie sector → highlight + show tooltip (AC-502)
  - Empty state if no data (AC-514 equivalent)
  - Total expense shown in center

Write: ios/MoneyFlow/Features/Analytics/Views/IncomeExpenseBarChartView.swift
  Using Swift Charts:
  - BarMark grouped: income (green) + expense (red) per period
  - X-axis: week labels or month labels
  - Net value shown above chart (AC-506)
  - Tap bar → show period breakdown tooltip (AC-507)

Write: ios/MoneyFlow/Features/Analytics/Views/CashFlowLineChartView.swift
  Using Swift Charts:
  - LineMark daily net cash flow
  - AreaMark background (green above zero, red below)
  - Zero baseline rule mark
  - Tap data point → show date + amount (AC-510)

Write: ios/MoneyFlow/Features/Analytics/Views/NetWorthChartView.swift
  Using Swift Charts:
  - LineMark total net worth over time
  - AreaMark below line
  - Gradient fill
  - Current net worth shown prominent above chart (AC-511)
  - Start from account creation date (AC-513)

Rules:
  - Use Swift Charts framework (iOS 16+) — not third-party chart libraries
  - All amounts IDR formatted
  - Empty state: show descriptive empty view, never broken/empty chart (AC-514 equivalent)
  - Savings rate benchmark: "Indonesian average: 18%" shown as reference line (AC-515)
```

---

## Verification Checklist
- [ ] Pie chart groups top 6 + Other (AC-501)
- [ ] Tap interaction works on pie + bar + line charts (AC-502, AC-507, AC-510)
- [ ] Analytics cache 10min in Redis (prevent repeated heavy queries)
- [ ] Empty state handled in all chart views (AC-514 equivalent)
- [ ] Net worth chart starts from user creation date (AC-513)
- [ ] Savings rate shows benchmark reference (AC-515)
- [ ] All 5 analytics endpoints fetched in parallel on iOS
- [ ] Swift Charts used (not third-party lib)
