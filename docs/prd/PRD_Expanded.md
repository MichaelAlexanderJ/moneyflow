# MoneyFlow — Expanded Product Requirements Document
**Founder Edition · Personal Finance Super App for Indonesia**
Version 1.0 | Last Updated: 2026-05-31

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Product Vision](#2-product-vision)
3. [Target Users](#3-target-users)
4. [MVP Scope](#4-mvp-scope)
5. [Future Scope](#5-future-scope)
6. [User Personas](#6-user-personas)
7. [User Journeys](#7-user-journeys)
8. [Functional Requirements](#8-functional-requirements)
9. [Authentication & Security](#9-authentication--security)
10. [Financial Account Integration](#10-financial-account-integration)
11. [Transaction Engine](#11-transaction-engine)
12. [Budgeting System](#12-budgeting-system)
13. [Savings Goals](#13-savings-goals)
14. [Analytics & Reporting](#14-analytics--reporting)
15. [AI Finance Assistant](#15-ai-finance-assistant)
16. [Shared Finance](#16-shared-finance)
17. [Subscription Model](#17-subscription-model)
18. [Backend Architecture](#18-backend-architecture)
19. [Database Design](#19-database-design)
20. [API Design](#20-api-design)
21. [Security Architecture](#21-security-architecture)
22. [Scalability Roadmap](#22-scalability-roadmap)
23. [Infrastructure](#23-infrastructure)
24. [Monitoring](#24-monitoring)
25. [QA Strategy](#25-qa-strategy)
26. [CI/CD](#26-cicd)
27. [Wireframe Recommendations](#27-wireframe-recommendations)
28. [Development Roadmap](#28-development-roadmap)
29. [Risks](#29-risks)
30. [Success Metrics](#30-success-metrics)

---

## 1. Executive Summary

MoneyFlow is an iOS-first personal finance platform targeting Indonesian consumers. It aggregates multiple bank accounts and e-wallets into a single dashboard, provides AI-driven insights, budgeting tools, savings goal tracking, and shared finance features for couples and families.

**Core Problem:** Indonesian consumers use 3–5 financial apps (banking, e-wallet, investment) with no unified view of their money.

**Solution:** Single app that connects all financial accounts, categorizes spending automatically, predicts cash flow, and provides actionable recommendations.

**Business Model:** Freemium subscription with premium analytics, AI features, and shared finance.

**Platform:** iOS (MVP), Android (Phase 2), Web (Phase 3).

---

## 2. Product Vision

**Vision:** Become the most trusted personal finance operating system for Indonesian consumers.

**Mission:** Empower every Indonesian to make smarter financial decisions by giving them complete visibility and control over their money.

**Key Differentiators:**
- Indonesia-specific: supports local banks (BCA, BRI, Mandiri, BNI) and e-wallets (GoPay, ShopeePay, OVO, Dana)
- AI insights in Bahasa Indonesia and English
- Halal finance mode (Islamic banking compliance)
- Offline-first architecture for low-connectivity areas
- Family/couple shared finance built-in from day one

---

## 3. Target Users

**Primary Market:** Urban Indonesian millennials and Gen Z (age 22–40), smartphone-native, managing personal finances independently.

**Secondary Market:** Married couples, young families, freelancers with variable income.

**Tertiary Market:** Micro-SMB owners tracking personal vs. business expenses.

**Geographic Focus (MVP):** Jakarta, Surabaya, Bandung, Medan — Tier 1 cities.

**Income Range:** IDR 5M–30M/month (lower-middle to upper-middle class).

---

## 6. User Personas

### Persona 1 — Rina (Professional Employee)
- Age: 28, Marketing Manager, Jakarta
- Income: IDR 15M/month (fixed)
- Pain: No idea where money goes monthly; uses BCA + GoPay + credit card separately
- Goals: Save IDR 50M for overseas trip in 12 months
- Behaviors: Checks phone 60+ times/day, online shopping 3x/week
- Needs: Automatic categorization, savings tracker, spending alerts

### Persona 2 — Budi & Sari (Young Couple)
- Ages: 31 & 29, dual income household, Surabaya
- Combined income: IDR 28M/month
- Pain: Arguments over shared expenses; unclear who pays what
- Goals: Save for house down payment in 3 years
- Needs: Shared wallet, expense splitting, joint budget view

### Persona 3 — Dimas (Freelancer)
- Age: 25, Graphic Designer, Bandung
- Income: IDR 8M–20M/month (variable)
- Pain: Lumpy income makes budgeting hard; tax season is chaos
- Goals: 6-month emergency fund, separate business vs. personal expenses
- Needs: Income forecasting, expense categorization by project, invoice tracking

---

## 4. MVP Scope

**Must Have (MVP — Phase 1):**
- [ ] User registration, login, biometric auth
- [ ] Manual account creation (cash, bank, e-wallet)
- [ ] Manual transaction entry (income/expense/transfer)
- [ ] Transaction categorization (auto + manual override)
- [ ] Monthly budget creation and tracking
- [ ] Savings goals with progress tracking
- [ ] Dashboard with net worth, spending summary, budget status
- [ ] Basic analytics: spending by category, income vs. expense
- [ ] Push notifications: budget alerts, goal milestones
- [ ] Profile and settings management

**Should Have (MVP stretch):**
- [ ] CSV/Excel transaction import
- [ ] Recurring transaction detection
- [ ] Category custom creation
- [ ] Multi-currency support (IDR primary)

---

## 5. Future Scope

**Phase 2 (months 4–6):**
- Bank account sync (BCA, Mandiri, BRI via Fintech aggregator)
- E-wallet sync (GoPay, ShopeePay, OVO, Dana)
- AI spending insights and anomaly detection
- Android app

**Phase 3 (months 7–9):**
- Shared finance (couple/family wallets)
- AI financial assistant (chat interface)
- Investment tracking (stocks, mutual funds)
- Subscription management

**Phase 4 (months 10–12):**
- Web dashboard
- Tax report export
- Credit score monitoring
- Insurance recommendations

---

## 7. User Journeys

### Journey 1 — New User Onboarding
1. Download app → splash screen → sign up with Apple ID or email
2. Face ID / Touch ID setup prompt
3. "What are your financial goals?" onboarding quiz (3 questions)
4. "Add your first account" — choose type: Bank / E-wallet / Cash
5. Manual entry OR connect via bank integration (if available)
6. Dashboard loads with empty state + guided tips
7. First transaction prompt

**Success criteria:** User adds ≥1 account and ≥1 transaction within first session.

### Journey 2 — Monthly Budget Setup
1. Tap "Budgets" tab → "Create Budget"
2. Select month (defaults to current)
3. Set overall limit OR per-category limits
4. App suggests limits based on past 3 months spending (if data exists)
5. Save → budget progress bars appear on dashboard
6. Notification sent when 80% of any budget category spent

**Success criteria:** Budget created, alert fires correctly when threshold hit.

### Journey 3 — Savings Goal Creation
1. Tap "Goals" tab → "New Goal"
2. Select goal type: Emergency Fund / Travel / House / Vehicle / Custom
3. Enter target amount, target date, goal name
4. App calculates required monthly savings
5. Link a specific account as goal account (optional)
6. Progress shown as visual tracker on Goals screen

### Journey 4 — Transaction Entry (Manual)
1. Tap FAB "+" → choose Income / Expense / Transfer
2. Enter amount → select category → add note (optional) → select date
3. Select account → save
4. Transaction appears in dashboard and transaction list
5. Budget meter updates in real-time

### Journey 5 — Viewing Analytics
1. Tap "Analytics" tab → default view: current month
2. Pie chart: spending by category
3. Bar chart: income vs. expense by week
4. Cashflow trend line: last 6 months
5. Net worth chart: all-time
6. Tap any chart element → drill down to individual transactions

---

## 8. Functional Requirements

### FR-001: User Account Management
- Users must register with email or Apple ID
- Users must verify email before accessing full features
- Users can update profile: name, avatar, currency preference, language
- Users can delete account (soft delete, 30-day recovery window)

### FR-002: Dashboard
- Show net worth (sum of all account balances)
- Show current month income, expenses, net
- Show top 3 spending categories this month
- Show active savings goals with progress
- Show budget status (% used per category)
- Refresh on pull-to-refresh; auto-refresh every 5 minutes

### FR-003: Financial Accounts
- Support account types: Bank, E-wallet, Credit Card, Cash, Investment, Loan
- Each account has: name, type, balance, currency, icon/color
- Users can archive accounts (hide from active view, preserve transactions)
- Maximum 20 accounts per free user, unlimited for premium

### FR-004: Transactions
- Required fields: amount, type (income/expense/transfer), category, date
- Optional fields: note, attachment (receipt photo), tags, location
- Support split transactions (one receipt → multiple categories)
- Support recurring transactions (daily/weekly/monthly/yearly)
- Bulk edit: category, date, account
- Search by amount, date range, category, keyword

### FR-005: Categories
- Default categories provided (see Category List)
- Users can create custom categories (premium: unlimited, free: max 5 custom)
- Categories have: name, icon, color, type (income/expense/both)
- Sub-categories supported (2 levels deep)

**Default Expense Categories:** Food & Drink, Transportation, Shopping, Entertainment, Health, Education, Bills & Utilities, Rent/Mortgage, Personal Care, Travel, Gifts, Business, Other

**Default Income Categories:** Salary, Freelance, Business Revenue, Investment Returns, Gifts Received, Other Income

### FR-006: Budgeting
- Monthly budget per category or overall monthly limit
- Visual progress bar (green → yellow at 80% → red at 100%)
- Budget rollover option: unused budget carries to next month
- Budget templates: "Strict Saver", "Balanced", "Flexible"
- Alert at 50%, 80%, 100% thresholds (configurable)
- Historical budget performance: last 6 months comparison

### FR-007: Savings Goals
- Goal fields: name, target amount, target date, linked account, icon
- Auto-calculate monthly required savings amount
- Milestone notifications: 25%, 50%, 75%, 100%
- Multiple concurrent goals (free: max 3, premium: unlimited)
- Goal completion celebration animation + summary
- Goal history (completed goals archived, not deleted)

### FR-008: Notifications
- Budget threshold alerts (50%, 80%, 100%)
- Goal milestone alerts (25%, 50%, 75%, 100%)
- Weekly spending summary (Sunday evening)
- Monthly report available notification
- Unusual spending alert (>2x category average)
- All notifications configurable per type in settings

### FR-009: Analytics
- Spending by category: current month, custom date range
- Income vs. expense: weekly bar chart, monthly comparison
- Cash flow: daily line chart
- Net worth over time: all account balances cumulative
- Savings rate: % of income saved
- Top merchants (manual entry: top payees by note field)
- All charts support: current month / last 3 months / last 6 months / last year / custom

### FR-010: Settings
- Profile management
- Security: biometric toggle, PIN change, session management
- Notifications: per-type toggle
- Display: currency, language (ID/EN), theme (light/dark/system)
- Data: export CSV, backup, delete account
- Subscription: current plan, upgrade, billing history
- About: version, terms, privacy policy, contact support

---

## 9. Authentication & Security

### User Stories
- As a new user, I want to sign up with Apple ID so I don't need to remember another password
- As a returning user, I want Face ID login so I can access my finances instantly
- As a user, I want sessions to expire after inactivity so unauthorized access is prevented

### Acceptance Criteria

**Registration:**
- AC-001: Email registration requires valid email format and password min 8 chars (1 uppercase, 1 number, 1 special char)
- AC-002: Apple Sign-In completes without additional password entry
- AC-003: Email verification link sent within 60 seconds of registration
- AC-004: Unverified accounts limited to 7 days before deletion
- AC-005: Duplicate email registration returns error with "Account already exists" message

**Biometric Auth:**
- AC-006: Face ID / Touch ID prompt appears on app open (if enabled)
- AC-007: 3 failed biometric attempts → fallback to PIN/password
- AC-008: Biometric auth can be disabled in settings; requires PIN confirmation to disable
- AC-009: Biometric re-enrollment required after device biometric change

**Session Management:**
- AC-010: JWT access token expires in 15 minutes
- AC-011: Refresh token expires in 30 days
- AC-012: App backgrounded >5 minutes requires biometric/PIN re-auth
- AC-013: Logout invalidates both access and refresh tokens server-side
- AC-014: Simultaneous sessions allowed on max 3 devices; 4th device login invalidates oldest session

**Edge Cases:**
- Device with no biometric hardware → PIN-only auth
- Offline login → allow with cached credentials for 24h
- Expired refresh token while offline → show "Session expired, please reconnect" on next online

---

## 10. Financial Account Integration

### User Stories
- As a user, I want to connect my BCA account so my transactions sync automatically
- As a user, I want to manually add a GoPay balance when integration is unavailable

### Integration Methods
1. **Manual** — user enters balance, all transactions entered manually (MVP)
2. **CSV Import** — user exports from bank app, imports to MoneyFlow
3. **Bank API** (Phase 2) — via licensed fintech aggregator (Plaid-equivalent for Indonesia)

### Supported Integrations (Phase 2+)

| Provider | Type | Method |
|---|---|---|
| BCA | Bank | Aggregator API |
| Mandiri | Bank | Aggregator API |
| BRI | Bank | Aggregator API |
| BNI | Bank | Aggregator API |
| GoPay | E-wallet | Official API |
| ShopeePay | E-wallet | Official API |
| OVO | E-wallet | Screen scraping / API |
| Dana | E-wallet | Official API |
| GrabPay | E-wallet | Official API |

### Acceptance Criteria
- AC-101: Account connection completes within 10 seconds or shows progress indicator
- AC-102: Failed connection shows specific error (wrong credentials / bank down / not supported)
- AC-103: Last sync timestamp shown on each connected account
- AC-104: Auto-sync runs every 4 hours in background
- AC-105: Manual sync available via pull-to-refresh on account detail
- AC-106: Duplicate transaction detection: same amount + same date + same merchant → flag for user confirmation
- AC-107: Connection token refresh handled silently without re-prompting user

**Edge Cases:**
- Bank maintenance window → show "Bank unavailable, last synced [time]"
- Partial sync failure → sync what succeeded, mark failed accounts
- Token expired → prompt reconnect, do not delete existing transactions

---

## 11. Transaction Engine

### User Stories
- As a user, I want transactions auto-categorized so I don't manually tag every entry
- As a user, I want to split one transaction across multiple categories
- As a user, I want to find a transaction from 3 months ago quickly

### Acceptance Criteria

**Manual Entry:**
- AC-201: Transaction saved within 1 second of submit tap
- AC-202: Amount field accepts IDR format (thousands separator) and plain numbers
- AC-203: Date defaults to today; user can pick any past date (no future dating for expenses)
- AC-204: Category auto-suggested based on note keyword (ML model, Phase 2; rule-based MVP)
- AC-205: Transfer between own accounts updates both account balances correctly
- AC-206: Negative balance allowed on accounts (overdraft scenarios)

**Split Transaction:**
- AC-207: Total of split amounts must equal original transaction amount before save
- AC-208: Each split can have different category and note
- AC-209: Split transactions appear as one entry in list but expand on tap

**Recurring Transactions:**
- AC-210: Recurring transaction creates next instance on scheduled date at midnight
- AC-211: User can edit future instances only, or all instances
- AC-212: Deleting a recurring transaction prompts: "This instance only" or "All future instances"
- AC-213: Missed recurring transactions (app inactive) generated retroactively on next app open

**Search & Filter:**
- AC-214: Search results appear within 500ms of last keystroke
- AC-215: Filter supports: date range, category (multi-select), account (multi-select), amount range, type
- AC-216: Filters are combinable (AND logic)
- AC-217: "Clear filters" resets all active filters at once

**Edge Cases:**
- Transaction in foreign currency → store original currency + IDR equivalent at entry date
- Receipt photo upload fails → transaction saves without attachment, retry available
- Very large amounts (>IDR 1B) → handle without overflow

---

## 12. Budgeting System

### User Stories
- As a user, I want to set a monthly food budget and get an alert when I'm close to the limit
- As a user, I want the app to suggest budget amounts based on my spending history

### Acceptance Criteria

**Budget Creation:**
- AC-301: Budget can be set for any expense category or as overall monthly limit
- AC-302: Cannot set budget for income categories
- AC-303: Budget amount must be > 0
- AC-304: On first budget setup, app suggests limits = 90% of same-category average from last 3 months (if data exists)
- AC-305: Budget period defaults to current month; can create for future months

**Budget Tracking:**
- AC-306: Budget progress updates in real-time when new transaction added
- AC-307: Progress bar color: green (0–79%), yellow (80–99%), red (100%+)
- AC-308: Over-budget amount shown explicitly: "IDR 150K over budget"
- AC-309: Remaining days in month shown alongside remaining budget

**Alerts:**
- AC-310: Push notification sent when spending reaches 80% of category budget
- AC-311: Push notification sent when spending reaches 100% of category budget
- AC-312: Notifications sent once per threshold per budget period (no repeat spam)
- AC-313: User can configure alert thresholds in settings (50% / 80% / 100%, any combination)

**Edge Cases:**
- No transactions in category → budget shows 0% used, no alert sent
- Budget deleted mid-month → associated transactions retain category, budget tracking removed
- Month with no budget set → transactions still categorized, no budget UI shown

---

## 13. Savings Goals

### User Stories
- As a user, I want to track progress toward my house down payment
- As a user, I want the app to tell me how much I need to save each month to hit my goal

### Acceptance Criteria

**Goal Creation:**
- AC-401: Required fields: name, target amount, target date
- AC-402: Target date must be in the future
- AC-403: App calculates and displays: required monthly savings, required weekly savings
- AC-404: Goal can be linked to specific account (optional); unlinked goals track manually
- AC-405: Goal icon selection from preset library (15+ icons)

**Progress Tracking:**
- AC-406: Progress = (current linked account balance OR manual deposits) / target amount × 100%
- AC-407: Manual "Add to goal" flow: user logs a deposit amount against goal
- AC-408: Progress bar animates on update
- AC-409: "On track" / "Behind" / "Ahead" status shown based on current date vs. required progress

**Milestones:**
- AC-410: Push notification at 25%, 50%, 75%, 100% completion
- AC-411: 100% completion triggers celebration animation + option to archive or extend goal
- AC-412: Completed goals move to "Completed" tab, not deleted

**Edge Cases:**
- Target date passed, goal not reached → show "Goal expired" state with option to extend or archive
- Target amount changed → recalculate monthly required from today forward
- Linked account deleted → goal becomes unlinked, progress preserved as last known value

---

## 14. Analytics & Reporting

### User Stories
- As a user, I want to see where my money went last month
- As a user, I want to compare this month's spending to last month

### Acceptance Criteria

**Spending by Category:**
- AC-501: Pie chart shows top 6 categories + "Other" grouping
- AC-502: Tapping pie slice highlights slice and shows: category name, total, % of total
- AC-503: Date range selector: current month / last 3 months / last 6 months / last year / custom
- AC-504: All amounts displayed in IDR with thousands separator

**Income vs. Expense:**
- AC-505: Bar chart shows income (green) vs. expense (red) side by side per week/month
- AC-506: Net value shown above chart (positive = green, negative = red)
- AC-507: Tapping a bar shows breakdown for that period

**Cash Flow:**
- AC-508: Line chart shows daily net cash flow (income - expense)
- AC-509: Negative cash flow days shown in red, positive in green
- AC-510: Hover/tap on data point shows date + amount

**Net Worth:**
- AC-511: Line chart shows total balance across all accounts over time
- AC-512: Account addition/deletion events marked on chart
- AC-513: Chart starts from user's account creation date

**Savings Rate:**
- AC-514: Savings rate = (income - expense) / income × 100% for selected period
- AC-515: Benchmark shown: "Indonesian average: 18%" (configurable from admin)

**Edge Cases:**
- No transaction data for selected period → show empty state, not broken chart
- Single transaction in period → show as point, not line
- Negative net worth → chart shows below-zero values correctly

---

## 15. AI Finance Assistant

### User Stories
- As a user, I want to ask "how much did I spend on food this month?" in plain language
- As a user, I want the app to warn me if I'm on track to overspend this month

### Features (Phase 2+)

**Natural Language Query:**
- "How much did I spend on food last week?"
- "What's my biggest expense category this year?"
- "Am I on track to meet my savings goal?"
- "Compare my spending this month vs last month"

**Proactive Insights (pushed to user):**
- "You've spent 2x your usual on food this week. Heading out a lot?"
- "At this rate, you'll overspend your monthly budget by IDR 500K"
- "You haven't added to your travel goal in 3 weeks"
- "Your income dropped 30% vs last month — consider reducing discretionary spending"

**Forecasting:**
- Project end-of-month balance based on current spending rate
- Project savings goal completion date based on current save rate
- Predict next month's bills based on recurring patterns

### Acceptance Criteria
- AC-601: AI responds within 3 seconds of query submission
- AC-602: Response language matches app language setting (Bahasa / English)
- AC-603: AI only queries user's own data — no cross-user data access
- AC-604: AI response includes source transactions when relevant (tappable to view)
- AC-605: AI declines financial advice that constitutes regulated investment advice
- AC-606: Users can rate responses (thumbs up/down) to improve model

---

## 16. Shared Finance

### User Stories
- As a couple, we want a shared wallet to track our joint household expenses
- As a household admin, I want to control what my partner can see and edit

### Acceptance Criteria

**Group Setup:**
- AC-701: User creates a "Shared Space" (couple/family), invites members via link or email
- AC-702: Invite link expires in 48 hours
- AC-703: Max 2 members for Couple plan, max 6 members for Family plan
- AC-704: Each member retains their private accounts; shared space is additive

**Roles:**
- Admin: full access — add/remove members, set budgets, view all transactions
- Member: add transactions, view shared accounts, view shared budgets

**Shared Accounts:**
- AC-705: Shared account balances visible to all members
- AC-706: Transactions added by any member visible to all (with "Added by [name]" label)
- AC-707: Admin can restrict member from deleting transactions they didn't create

**Edge Cases:**
- Member leaves group → their transactions stay in shared space, owned by admin
- Admin leaves → promote oldest member to admin
- Group deleted → shared transactions exportable as CSV before deletion, 7-day grace period

---

## 17. Subscription Model

### Pricing Tiers

| Feature | Free | Premium (IDR 49K/month) |
|---|---|---|
| Accounts | 5 max | Unlimited |
| Goals | 3 max | Unlimited |
| Custom categories | 5 max | Unlimited |
| Analytics history | 3 months | All time |
| AI insights | — | Included |
| Bank sync | — | Included |
| Shared finance | — | Included |
| CSV export | — | Included |
| Priority support | — | Included |

### Acceptance Criteria
- AC-801: Free users see upgrade prompts when hitting limits (not hard blocks — show paywall)
- AC-802: Premium subscription managed via Apple In-App Purchase
- AC-803: Subscription cancellation retains premium until end of billing period
- AC-804: Downgrade from premium → free: data preserved, access restricted to free limits
- AC-805: 7-day free trial for new premium subscribers
- AC-806: Annual plan available at IDR 399K/year (32% saving vs monthly)

---

## 18. Backend Architecture

**Language:** Go (Golang) — chosen for concurrency, low latency, strong typing
**Framework:** Chi or Fiber for HTTP routing
**Database:** PostgreSQL 15 (primary data store)
**Cache:** Redis 7 (sessions, rate limiting, computed analytics cache)
**Message Queue:** AWS SQS (async jobs: notifications, sync tasks, AI processing)
**Object Storage:** AWS S3 (receipt photos, CSV exports)
**Auth:** JWT (RS256 asymmetric signing)
**Containerization:** Docker + Docker Compose (dev), AWS ECS Fargate (prod)

**Service Decomposition (initial monolith → microservices path):**
```
MVP:        monolith Go service
Phase 2:    auth-service, account-service, transaction-service
Phase 3:    notification-service, ai-service, sync-service
Phase 4+:   analytics-service, subscription-service
```

---

## 19. Database Design

### Core Tables

```sql
-- Users
users (
  id UUID PK,
  email VARCHAR UNIQUE,
  apple_id VARCHAR UNIQUE,
  name VARCHAR,
  avatar_url VARCHAR,
  language ENUM('id', 'en'),
  currency VARCHAR(3) DEFAULT 'IDR',
  subscription_tier ENUM('free', 'premium'),
  subscription_expires_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ,
  deleted_at TIMESTAMPTZ  -- soft delete
)

-- Financial Accounts
accounts (
  id UUID PK,
  user_id UUID FK → users,
  name VARCHAR,
  type ENUM('bank', 'ewallet', 'cash', 'credit_card', 'investment', 'loan'),
  balance NUMERIC(15,2),
  currency VARCHAR(3),
  provider VARCHAR,  -- 'BCA', 'GoPay', etc.
  is_connected BOOLEAN DEFAULT false,
  last_synced_at TIMESTAMPTZ,
  is_archived BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ
)

-- Transactions
transactions (
  id UUID PK,
  user_id UUID FK → users,
  account_id UUID FK → accounts,
  category_id UUID FK → categories,
  type ENUM('income', 'expense', 'transfer'),
  amount NUMERIC(15,2),
  currency VARCHAR(3),
  note TEXT,
  date DATE,
  is_recurring BOOLEAN DEFAULT false,
  recurring_rule_id UUID FK → recurring_rules,
  parent_transaction_id UUID,  -- for split transactions
  created_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ,
  deleted_at TIMESTAMPTZ
)

-- Categories
categories (
  id UUID PK,
  user_id UUID,  -- NULL = system default
  name VARCHAR,
  type ENUM('income', 'expense', 'both'),
  icon VARCHAR,
  color VARCHAR(7),
  parent_id UUID,  -- sub-categories
  is_active BOOLEAN DEFAULT true
)

-- Budgets
budgets (
  id UUID PK,
  user_id UUID FK → users,
  category_id UUID FK → categories,
  amount NUMERIC(15,2),
  period_month INTEGER,  -- 1-12
  period_year INTEGER,
  alert_50 BOOLEAN DEFAULT false,
  alert_80 BOOLEAN DEFAULT true,
  alert_100 BOOLEAN DEFAULT true,
  rollover BOOLEAN DEFAULT false
)

-- Savings Goals
goals (
  id UUID PK,
  user_id UUID FK → users,
  linked_account_id UUID FK → accounts,
  name VARCHAR,
  icon VARCHAR,
  target_amount NUMERIC(15,2),
  current_amount NUMERIC(15,2) DEFAULT 0,
  target_date DATE,
  status ENUM('active', 'completed', 'archived', 'expired'),
  created_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ
)

-- Notifications
notifications (
  id UUID PK,
  user_id UUID FK → users,
  type VARCHAR,  -- 'budget_alert', 'goal_milestone', 'weekly_summary', etc.
  title VARCHAR,
  body TEXT,
  payload JSONB,
  read_at TIMESTAMPTZ,
  sent_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ
)
```

---

## 20. API Design

**Base URL:** `https://api.moneyflow.id/v1`
**Auth:** Bearer JWT in Authorization header
**Format:** JSON request/response
**Versioning:** URL-based (/v1, /v2)

### Core Endpoints

```
POST   /auth/register
POST   /auth/login
POST   /auth/refresh
DELETE /auth/logout
POST   /auth/apple

GET    /accounts
POST   /accounts
GET    /accounts/:id
PATCH  /accounts/:id
DELETE /accounts/:id

GET    /transactions
POST   /transactions
GET    /transactions/:id
PATCH  /transactions/:id
DELETE /transactions/:id
POST   /transactions/import

GET    /categories
POST   /categories
PATCH  /categories/:id
DELETE /categories/:id

GET    /budgets
POST   /budgets
PATCH  /budgets/:id
DELETE /budgets/:id

GET    /goals
POST   /goals
GET    /goals/:id
PATCH  /goals/:id
DELETE /goals/:id
POST   /goals/:id/deposit

GET    /analytics/spending
GET    /analytics/income-expense
GET    /analytics/cashflow
GET    /analytics/net-worth
GET    /analytics/savings-rate

GET    /notifications
PATCH  /notifications/:id/read
PATCH  /notifications/read-all

GET    /user/profile
PATCH  /user/profile
DELETE /user/account

GET    /subscription
POST   /subscription/upgrade
POST   /subscription/cancel
```

### Error Response Format
```json
{
  "error": {
    "code": "BUDGET_NOT_FOUND",
    "message": "Budget with ID xxx not found",
    "details": {}
  }
}
```

### Pagination
```
GET /transactions?page=1&limit=20&sort=date&order=desc
```
Response includes:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 450,
    "total_pages": 23
  }
}
```

---

## 21. Security Architecture

**Compliance:** OJK (Indonesian Financial Services Authority) data protection requirements
**Standards:** OWASP Mobile Top 10, OWASP API Security Top 10

**Encryption:**
- Data in transit: TLS 1.3 minimum
- Data at rest: AES-256 (database encryption, S3 server-side encryption)
- Sensitive fields: hashed passwords (bcrypt cost 12), tokenized bank credentials

**API Security:**
- Rate limiting: 100 req/min per user, 10 req/min on auth endpoints
- JWT RS256 asymmetric signing (private key in AWS Secrets Manager)
- CORS: whitelist MoneyFlow iOS app bundle ID only
- Input validation on all endpoints (no SQL injection, XSS possible)
- Request signing for bank integration callbacks

**Mobile Security:**
- Certificate pinning (iOS Network Security Config)
- Jailbreak detection (soft warning, not hard block)
- Keychain storage for tokens (never UserDefaults)
- No sensitive data in logs or crash reports
- Screenshot prevention on sensitive screens (balance, transactions)

**Audit:**
- All auth events logged: login, logout, failed attempts, token refresh
- All financial mutations logged with user ID, timestamp, IP, device
- Log retention: 12 months
- Annual penetration test requirement

---

## 25. QA Strategy

### Test Levels

**Unit Tests:**
- Coverage target: 80% for business logic (transaction calculations, budget tracking, goal progress)
- Go: `testing` package + testify
- iOS: XCTest

**Integration Tests:**
- API endpoint tests against real PostgreSQL (test container)
- Auth flow: register → verify → login → refresh → logout
- Transaction CRUD with budget side-effects
- Goal deposit flow

**API Tests:**
- Postman/Newman collection for all endpoints
- Negative tests: invalid input, missing auth, rate limit exceeded
- Contract testing: iOS expected response shape vs. API actual response

**Mobile Tests (iOS):**
- UI tests: XCUITest for critical flows (onboarding, add transaction, view analytics)
- Snapshot tests: visual regression on key screens
- Network mock tests: offline mode, slow network, timeout handling

**UAT:**
- 3 real users from each persona (Rina, Budi/Sari, Dimas)
- UAT script covering all FR items
- Session recorded for UX feedback

**Regression:**
- Full regression suite before each production release
- Automated smoke test runs on every PR merge to main
- Critical path: login → add account → add transaction → view dashboard → view budget

**Performance Tests:**
- API response time target: p95 < 500ms under 100 concurrent users
- Dashboard load time: < 2s on iPhone 12 on 4G
- Transaction list render: 1000 transactions load in < 1s

**Security Tests:**
- OWASP ZAP scan on API (automated in CI)
- Manual pen test on auth flows before launch
- Dependency vulnerability scan (Snyk or similar)

---

## 28. Development Roadmap

### Phase 1 — MVP (Months 1–3)
**Goal:** Working iOS app with core features, no bank sync

| Week | Deliverable |
|---|---|
| 1–2 | Backend: Auth, User, Account APIs |
| 3–4 | Backend: Transaction, Category APIs |
| 5–6 | Backend: Budget, Goal, Notification APIs |
| 7–8 | iOS: Onboarding, Auth, Dashboard |
| 9–10 | iOS: Transactions, Categories, Budgets |
| 11 | iOS: Goals, Analytics, Settings |
| 12 | QA, bug fix, TestFlight beta |

### Phase 2 — Bank Sync + AI (Months 4–6)
- Fintech aggregator integration
- Auto-categorization ML model
- AI insights engine
- Android app kickoff

### Phase 3 — Shared Finance + AI Chat (Months 7–9)
- Couple/family wallet
- AI chat assistant
- Investment tracking

### Phase 4 — Scale + Compliance (Months 10–12)
- Web dashboard
- OJK compliance audit
- Tax export feature
- Performance hardening for 100K users

---

## 29. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Bank API access denied | High | High | Start with CSV import MVP; parallel aggregator negotiations |
| OJK licensing required for bank data | High | High | Legal review before Phase 2; consider partnership model |
| User trust — sharing bank credentials | High | High | Use OAuth/aggregator; never store credentials directly |
| Apple IAP policy changes | Low | Medium | Monitor Apple developer news; have web payment fallback |
| Competitor (Finansialku, Spendee) feature parity | Medium | Medium | Focus on Indonesia-specific features as differentiator |
| Go developer hiring | Medium | Low | Document architecture thoroughly; consider NodeJS fallback |
| App Store rejection | Low | High | Pre-submission review against Apple guidelines; no gray areas |

---

## 30. Success Metrics

### North Star Metric
**Weekly Active Users who add ≥1 transaction per week**

### Key Metrics by Phase

**Phase 1 (MVP):**
- 500 beta users in month 1
- 60% D7 retention
- 3+ transactions per user per week average
- < 1% crash rate

**Phase 2 (Growth):**
- 5,000 MAU
- 25% premium conversion of bank-sync users
- p95 API latency < 500ms

**Phase 3 (Scale):**
- 25,000 MAU
- NPS > 50
- Churn < 5%/month for premium users

**Phase 4 (Monetization):**
- 100,000 MAU
- MRR IDR 500M
- CAC < 3-month LTV

---

*End of Document. Acceptance criteria IDs (AC-xxx) map to test cases in QA test plan.*
