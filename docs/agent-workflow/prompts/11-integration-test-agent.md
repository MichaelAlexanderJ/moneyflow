# Agent Prompt — Integration Test Agent
**Step:** 4 (runs after all domain agents complete)
**Branch:** `feat/integration-tests`
**Output:** Go integration tests, iOS UI tests, Postman collection

---

## Prompt

```
You are the Integration Test Agent for MoneyFlow.

Your job: write cross-domain integration tests that verify the full system works end-to-end.
All domain agents have completed. You are testing the integrated system, not individual units.

Read these files first:
  docs/prd/PRD_Expanded.md (all AC items — your tests must cover all AC-xxx IDs)
  docs/api/openapi.yaml (authoritative API contract)
  backend/internal/ (all domain code — read before writing tests)
  backend/tests/fixtures/ (write helpers here)

--- GO INTEGRATION TESTS ---

Tests run against real PostgreSQL + Redis (test containers or docker-compose).
Each test file: set up clean DB state, run scenario, assert DB state + HTTP response.

Write: backend/tests/fixtures/helpers.go
  - func SetupTestDB(t) *pgxpool.Pool   — fresh schema per test
  - func SetupTestServer(t, db, redis) *httptest.Server
  - func CreateTestUser(t, db) (User, string accessToken, string refreshToken)
  - func CreateTestAccount(t, db, userID) Account
  - func CreateTestCategory(t, db, userID string, catType string) Category
  - func MakeAuthRequest(t, server, method, path, body, token) *http.Response

Write: backend/tests/integration/auth_test.go
  TestRegister_Success                  AC-001
  TestRegister_DuplicateEmail           AC-005
  TestRegister_WeakPassword             AC-001
  TestLogin_Success                     AC-010, AC-011
  TestLogin_WrongPassword               — 401 returned
  TestRefreshToken_Success              — new token pair issued
  TestRefreshToken_Expired              — 401 returned
  TestLogout_InvalidatesToken           AC-013
  TestAppleLogin_NewUser                AC-002
  TestAppleLogin_ExistingUser           AC-002

Write: backend/tests/integration/transaction_test.go
  TestCreateTransaction_Expense_UpdatesBudget
    → create budget for Food category
    → create expense transaction in Food
    → assert budget spent amount updated
    → assert notification job queued if threshold crossed
    AC-201, AC-306

  TestCreateTransaction_Transfer_BothBalancesUpdated
    → create 2 accounts
    → create transfer transaction
    → assert source account balance decreased
    → assert destination account balance increased
    AC-205

  TestCreateTransaction_Split_ValidatesTotal
    → attempt split where splits sum != amount
    → assert 400 error returned
    AC-207

  TestCreateTransaction_Duplicate_Warning
    → create transaction
    → create identical transaction (same amount, date, note)
    → assert warning field in response (not error)
    AC-206

  TestGetTransactions_Filter_DateRange
    → create transactions across different dates
    → filter by date range
    → assert only matching transactions returned
    AC-216

  TestImportCSV_BCA_Format
    → upload BCA-format CSV
    → assert correct number of transactions created
    → assert correct amounts and types parsed

Write: backend/tests/integration/budget_test.go
  TestBudgetAlert_80Percent
    → create budget: IDR 1,000,000 for Food
    → create expense: IDR 800,000 for Food
    → assert notification job queued with type "budget_alert_80"
    → create another expense: IDR 100,000
    → assert 80% alert NOT sent again (dedup)
    AC-310, AC-312

  TestBudgetAlert_100Percent
    → continue from above: now at IDR 900K
    → create expense IDR 200K (total: IDR 1,100K = 110%)
    → assert 100% alert sent
    → assert over-budget amount = 100,000
    AC-311, AC-308

  TestBudget_SuggestAmount
    → create 3 months of food transactions averaging IDR 1,000,000
    → call suggest endpoint for Food category
    → assert response = IDR 900,000 (90% of average)
    AC-304

  TestBudget_IncomeCategoryRejected
    → attempt to create budget for Salary category
    → assert 400 error with INVALID_CATEGORY_TYPE code
    AC-302

Write: backend/tests/integration/goal_test.go
  TestGoal_DepositMilestone
    → create goal: IDR 10,000,000 target
    → deposit IDR 2,500,000 (25% milestone)
    → assert notification job queued with type "goal_milestone_25"
    → deposit IDR 2,500,000 (50% milestone)
    → assert notification job queued with type "goal_milestone_50"
    AC-410

  TestGoal_Completion
    → create goal: IDR 1,000,000
    → deposit IDR 1,000,000
    → assert goal status = "completed"
    → assert completed_at set
    → assert notification queued "goal_milestone_100"
    AC-411

  TestGoal_FreeTierLimit
    → create 3 active goals (free user)
    → attempt to create 4th goal
    → assert 403 LIMIT_EXCEEDED error
    AC-401

  TestGoal_ExpiredDetection
    → create goal with target_date = yesterday
    → call GetGoals
    → assert goal status updated to "expired"
    AC-412

Write: backend/tests/integration/analytics_test.go
  TestSpendingByCategory_Top6Plus0ther
    → create transactions in 8 different categories
    → call /analytics/spending
    → assert response has exactly 7 items (top 6 + Other)
    AC-501

  TestSavingsRate_Calculation
    → create income transactions summing IDR 10,000,000
    → create expense transactions summing IDR 7,000,000
    → call /analytics/savings-rate
    → assert rate = 30.0
    AC-514

--- iOS UI TESTS (XCUITest) ---

Write: ios/MoneyFlowTests/UI/OnboardingUITests.swift
  testCompleteOnboarding:
    → launch app
    → tap "Create Account"
    → fill name, email, password
    → tap "Create Account" button
    → assert dashboard visible
    → assert "Add your first account" prompt visible

Write: ios/MoneyFlowTests/UI/AddTransactionUITests.swift
  testAddExpenseTransaction:
    → login (use test credentials)
    → tap FAB "+"
    → select "Expense"
    → enter amount "150000"
    → select category "Food & Drink"
    → tap "Save"
    → assert transaction appears in list
    → assert dashboard balance updated

  testAddTransferTransaction:
    → setup 2 accounts
    → tap FAB "+"
    → select "Transfer"
    → select source account, destination account
    → enter amount "500000"
    → tap "Save"
    → assert both account balances updated

Write: ios/MoneyFlowTests/UI/DashboardUITests.swift
  testDashboardShowsNetWorth:
    → login with seeded account data
    → assert net worth label visible and not zero
    → assert budget progress bars visible
    → assert goals section visible

  testPullToRefresh:
    → on dashboard, pull down
    → assert loading indicator appears
    → assert data refreshes

--- POSTMAN COLLECTION ---

Write: docs/api/postman/MoneyFlow.postman_collection.json
  Postman collection with:
  - Environment variables: baseUrl, accessToken, refreshToken, userId
  - Folder: Auth (register, login, refresh, logout, apple)
  - Folder: Accounts (CRUD)
  - Folder: Transactions (CRUD, import, filter)
  - Folder: Budgets (CRUD, suggest)
  - Folder: Goals (CRUD, deposit)
  - Folder: Analytics (all 5 endpoints)
  - Folder: Notifications (list, read, device token)
  - Pre-request script on login: save accessToken to environment
  - Test scripts: assert status codes, response shapes match openapi.yaml
  Format: valid Postman Collection v2.1 JSON
```

---

## AC Coverage Matrix (required before done)

Produce a table at end of output:
| AC-ID | Test File | Test Name | Status |
Each AC from PRD must have a corresponding test or explicit "NOT_TESTABLE: reason".

## Verification Checklist
- [ ] All AC-001 through AC-515 covered or explicitly marked NOT_TESTABLE
- [ ] Integration tests use real PostgreSQL (not mocks)
- [ ] Each test cleans up after itself (no test pollution)
- [ ] Budget alert dedup tested (Redis key checked)
- [ ] Postman collection is valid JSON (parseable)
- [ ] iOS UI tests use test credentials (not production)
- [ ] Transfer atomicity tested (both balances or neither)
