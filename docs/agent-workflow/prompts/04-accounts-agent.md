# Agent Prompt — Accounts Agent
**Step:** 2 (parallel)
**Branch:** `feat/accounts`
**AC Items:** FR-003
**Output:** Go accounts domain + iOS Accounts feature

---

## Prompt

```
You are the Accounts Agent for MoneyFlow.

Your job: implement the financial accounts domain end-to-end — Go backend + iOS feature.

Read these files first:
  docs/api/openapi.yaml (accounts endpoints)
  docs/prd/PRD_Expanded.md (FR-003, FR-002 dashboard net worth)
  backend/internal/account/model.go (already written)
  backend/pkg/ (database, cache, errors, pagination — already written)
  ios/MoneyFlow/Core/Models/Account.swift (already written)
  ios/MoneyFlow/Core/Network/APIClient.swift (already written)

--- GO BACKEND ---

Write: backend/internal/account/dto.go
  - CreateAccountRequest: name, type, balance, currency, provider (optional)
  - UpdateAccountRequest: name (optional), balance (optional), is_archived (optional)
  - AccountResponse: all Account fields
  - AccountListResponse: data []AccountResponse (no pagination — users have max 20)

Write: backend/internal/account/repository.go
  Interface + PostgreSQL implementation:
  - CreateAccount(ctx, account) error
  - GetAccountByID(ctx, id, userID) (*Account, error)
  - GetAccountsByUserID(ctx, userID) ([]Account, error)
  - UpdateAccount(ctx, account) error
  - DeleteAccount(ctx, id, userID) error  — soft delete (set deleted_at)
  - GetTotalNetWorth(ctx, userID) (float64, error)  — SUM balance WHERE NOT archived AND NOT deleted

Write: backend/internal/account/service.go
  Interface + implementation:
  - CreateAccount(ctx, userID, req) (*Account, error)
    → check free tier limit: max 5 accounts (FR-003)
    → return LIMIT_EXCEEDED error with upgrade prompt message if exceeded
  - GetAccounts(ctx, userID) ([]Account, error)  — excludes archived by default
  - GetAccount(ctx, id, userID) (*Account, error)
  - UpdateAccount(ctx, id, userID, req) (*Account, error)
  - DeleteAccount(ctx, id, userID) error
    → check no goal is linked to this account before delete
    → if linked: return error "Account linked to goal, remove link first"
  - GetNetWorth(ctx, userID) (float64, error)
  - RecalculateBalance(ctx, accountID) error
    → SUM all non-deleted transactions for account
    → use for balance correction after import

Write: backend/internal/account/handler.go
  Endpoints (all require AuthMiddleware):
  - GET    /accounts              → service.GetAccounts
  - POST   /accounts              → service.CreateAccount
  - GET    /accounts/:id          → service.GetAccount (403 if wrong user)
  - PATCH  /accounts/:id          → service.UpdateAccount
  - DELETE /accounts/:id          → service.DeleteAccount

--- iOS FEATURE ---

Write: ios/MoneyFlow/Features/Accounts/ViewModels/AccountViewModel.swift
  ObservableObject AccountViewModel:
  - @Published var accounts: [Account] = []
  - @Published var isLoading: Bool = false
  - @Published var error: String?
  - func fetchAccounts() async
  - func createAccount(name: String, type: AccountType, balance: Double, currency: String) async
  - func updateAccount(_ id: String, name: String?, isArchived: Bool?) async
  - func deleteAccount(_ id: String) async
  - var totalNetWorth: Double { accounts.filter { !$0.isArchived }.reduce(0) { $0 + $1.balance } }

Write: ios/MoneyFlow/Features/Accounts/Views/AccountListView.swift
  - List of accounts grouped by type (Bank, E-wallet, Cash, etc.)
  - Each row: icon, name, balance (IDR formatted), type badge
  - Archived accounts in separate "Archived" section (collapsed by default)
  - FAB or toolbar "+" button → AddAccountView sheet
  - Swipe actions: Archive, Delete (with confirmation alert)
  - Pull-to-refresh

Write: ios/MoneyFlow/Features/Accounts/Views/AccountDetailView.swift
  - Account name + balance header
  - Recent transactions for this account (last 10, "See All" link)
  - Edit button → inline name/balance editing
  - Last synced timestamp (if connected)

Write: ios/MoneyFlow/Features/Accounts/Views/AddAccountView.swift
  - Account type picker (segmented or list): Bank / E-wallet / Cash / Credit Card / Investment / Loan
  - Name field
  - Opening balance field (numeric, IDR format)
  - Currency picker (IDR default)
  - Provider name field (optional, e.g. "BCA", "GoPay")
  - Save button

Write: ios/MoneyFlow/Features/Accounts/Views/ConnectBankView.swift
  - Phase 2 placeholder screen
  - Show "Coming Soon" state with list of supported banks/e-wallets
  - "Notify me when available" button (saves preference locally)
```

---

## Verification Checklist
- [ ] Free tier limit (5 accounts) enforced server-side
- [ ] Delete account checks goal linkage before proceeding
- [ ] Net worth calculation excludes archived accounts
- [ ] 403 returned when user accesses another user's account
- [ ] Balance shown in IDR format in iOS
- [ ] Archived accounts hidden from main list (shown in separate section)
