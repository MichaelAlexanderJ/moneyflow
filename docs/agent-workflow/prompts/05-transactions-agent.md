# Agent Prompt — Transactions Agent
**Step:** 2 (parallel)
**Branch:** `feat/transactions`
**AC Items:** AC-201 through AC-217 (FR-004)
**Output:** Go transactions domain + iOS Transactions feature

---

## Prompt

```
You are the Transactions Agent for MoneyFlow.

Your job: implement the transaction domain end-to-end — Go backend + iOS feature.
This is the most complex domain. Read all AC items carefully before writing.

Read these files first:
  docs/api/openapi.yaml (transaction endpoints)
  docs/prd/PRD_Expanded.md (section 11, FR-004, AC-201 through AC-217)
  backend/internal/transaction/model.go
  backend/internal/account/service.go (you call RecalculateBalance after mutations)
  backend/internal/budget/service.go — NOTE: budget threshold check called after transaction create/update
  ios/MoneyFlow/Core/Models/Transaction.swift
  ios/MoneyFlow/Core/Network/APIClient.swift

--- GO BACKEND ---

Write: backend/internal/transaction/dto.go
  - CreateTransactionRequest: type, amount, currency, category_id, account_id, date, note (optional),
                               is_recurring (bool), recurring_frequency (optional), 
                               splits (optional []SplitItem)
  - SplitItem: amount, category_id, note
  - UpdateTransactionRequest: all optional fields
  - TransactionResponse: full transaction + category name + account name (denormalized for display)
  - TransactionListResponse: paginated (PaginationMeta + []TransactionResponse)
  - ImportRequest: account_id, rows []ImportRow
  - ImportRow: date, amount, type, note, category_hint

Write: backend/internal/transaction/repository.go
  - CreateTransaction(ctx, tx) error
  - CreateTransactions(ctx, []tx) error  — batch insert for import
  - GetTransactionByID(ctx, id, userID) (*Transaction, error)
  - GetTransactions(ctx, filter TransactionFilter) ([]Transaction, int, error)
    Filter: user_id, account_ids, category_ids, type, date_from, date_to, amount_min, amount_max, 
            search_keyword, page, limit, sort_by, sort_order
  - UpdateTransaction(ctx, tx) error
  - SoftDeleteTransaction(ctx, id, userID) error
  - GetByRecurringRuleID(ctx, ruleID) ([]Transaction, error)
  - CheckDuplicate(ctx, userID, amount, date, note) (bool, error)

Write: backend/internal/transaction/service.go
  - CreateTransaction(ctx, userID, req) (*Transaction, error)
    → validate: amount > 0, category exists and belongs to user or is system
    → validate: account belongs to user
    → if transfer: require to_account_id, create debit + credit pair atomically
    → if splits provided: validate sum of splits == amount (AC-207)
    → save to DB
    → update account balance (call account.RecalculateBalance)
    → check budget thresholds (call budget.CheckThresholds) — async, don't block response
    → check for duplicate (AC-206): same amount+date+note → return warning (not error)
    → if is_recurring: create recurring_rule record
    → response within 1s (AC-201)
  - GetTransactions(ctx, userID, filter) ([]Transaction, PaginationMeta, error)
    → search results within 500ms (AC-214)
  - GetTransaction(ctx, id, userID) (*Transaction, error)
  - UpdateTransaction(ctx, id, userID, req) (*Transaction, error)
    → recalculate account balance after update
    → re-check budget thresholds
  - DeleteTransaction(ctx, id, userID) error
    → soft delete, recalculate account balance
  - ImportTransactions(ctx, userID, req) (imported int, duplicates int, errors []string, error)
    → parse each row, attempt duplicate detection per row
    → batch insert non-duplicates
    → return summary

Write: backend/internal/transaction/categorizer/rule_engine.go
  Rules-based auto-categorizer (MVP — no ML):
  func Categorize(note string) string  — returns category name
  Rules (case-insensitive keyword match):
    "grab", "gojek", "maxim" → Transportation
    "indomaret", "alfamart", "superindo" → Shopping  
    "kfc", "mcdonald", "gofood", "shopeefood", "grabfood" → Food & Drink
    "pln", "indihome", "telkomsel", "xl", "axis" → Bills & Utilities
    "tokopedia", "shopee", "lazada", "bukalapak" → Shopping
    "netflix", "spotify", "youtube" → Entertainment
    "apotek", "kimia farma", "halodoc" → Health
    default → Other

Write: backend/internal/transaction/importer/csv.go
  func ParseCSV(r io.Reader, accountProvider string) ([]ImportRow, error)
  - Support BCA CSV format: date, description, debit, credit, balance
  - Support Mandiri CSV format
  - Return normalized ImportRow slice

Write: backend/internal/transaction/handler.go
  - GET    /transactions          → GetTransactions (filter via query params)
  - POST   /transactions          → CreateTransaction
  - GET    /transactions/:id      → GetTransaction
  - PATCH  /transactions/:id      → UpdateTransaction
  - DELETE /transactions/:id      → DeleteTransaction
  - POST   /transactions/import   → ImportTransactions (multipart form: file + account_id)

--- iOS FEATURE ---

Write: ios/MoneyFlow/Features/Transactions/ViewModels/TransactionListViewModel.swift
  - @Published var transactions: [Transaction] = []
  - @Published var isLoading = false
  - @Published var hasMore = true
  - var filter: TransactionFilter (date range, categories, accounts, type, amount range)
  - func fetchTransactions(reset: Bool = false) async  — pagination
  - func loadMore() async
  - func deleteTransaction(_ id: String) async
  - func applyFilter(_ filter: TransactionFilter)

Write: ios/MoneyFlow/Features/Transactions/ViewModels/AddTransactionViewModel.swift
  - @Published var type: TransactionType = .expense
  - @Published var amount: String = ""
  - @Published var selectedCategory: Category?
  - @Published var selectedAccount: Account?
  - @Published var date: Date = Date()
  - @Published var note: String = ""
  - @Published var isRecurring: Bool = false
  - @Published var splits: [SplitItem] = []
  - @Published var duplicateWarning: String?
  - var totalSplitAmount: Double
  - var splitsBalanced: Bool
  - func save() async throws
  - func suggestCategory() — calls rule engine equivalent on client side

Write: ios/MoneyFlow/Features/Transactions/Views/TransactionListView.swift
  - Grouped by date (today, yesterday, then by date)
  - Each row: category icon, description, account, amount (red=expense, green=income)
  - Search bar (AC-214: results within 500ms — debounce 300ms)
  - Filter button → TransactionFilterView sheet
  - FAB "+" → AddTransactionView sheet
  - Infinite scroll pagination
  - Swipe to delete (with confirmation)

Write: ios/MoneyFlow/Features/Transactions/Views/AddTransactionView.swift
  - Type toggle: Income / Expense / Transfer
  - Amount field: large numeric input, auto-formats IDR as user types
  - Category picker: grid of category icons
  - Account picker (dropdown)
  - Date picker
  - Note field
  - "Add Split" toggle: reveals SplitTransactionView inline
  - Recurring toggle: reveals frequency picker (daily/weekly/monthly/yearly)
  - Save button (disabled until amount > 0 and category + account selected)
  - Category auto-suggestion from note field

Write: ios/MoneyFlow/Features/Transactions/Views/SplitTransactionView.swift
  - List of split rows: amount + category picker per row
  - Running total vs. original amount
  - "Remaining" indicator (AC-207: must equal zero to enable save)
  - Add/remove split rows

Write: ios/MoneyFlow/Features/Transactions/Views/TransactionFilterView.swift
  - Date range: preset chips (This month / Last month / Last 3 months / Custom)
  - Category multi-select
  - Account multi-select
  - Type: Income / Expense / Transfer / All
  - Amount range: min/max fields
  - "Apply" button, "Clear All" button

Write: ios/MoneyFlow/Features/Transactions/Views/ImportCSVView.swift
  - File picker (DocumentPickerView for CSV files)
  - Account selector (which account to import into)
  - Preview: first 5 rows in table
  - Column mapping if auto-detect fails
  - Import button → progress indicator
  - Result: "Imported X, skipped Y duplicates"
```

---

## Verification Checklist
- [ ] Split transaction total validation enforced server + client (AC-207)
- [ ] Transfer creates debit + credit atomically (single DB transaction)
- [ ] Duplicate detection returns warning not hard error (AC-206)
- [ ] Pagination works correctly (page/limit/total_pages)
- [ ] Search debounced 300ms in iOS (AC-214)
- [ ] Budget threshold check called async after transaction save
- [ ] Account balance recalculated after every create/update/delete
- [ ] CSV import handles BCA and Mandiri formats
- [ ] Amount formatted as IDR with dot separator
