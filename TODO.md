# MoneyFlow — TODO / Development Checklist

## Phase 1 — MVP (Target: Month 3)

### Backend

#### Setup
- [ ] Initialize Go module (`go mod init github.com/moneyflow/backend`)
- [ ] Set up Docker Compose (PostgreSQL 15, Redis 7)
- [ ] Configure structured logger (slog/zap)
- [ ] Set up config loader from `.env`
- [ ] Set up DB connection pool (`pgx/v5`)
- [ ] Set up Redis client
- [ ] Set up HTTP router (Chi)
- [ ] Add global middleware: CORS, rate limiter, request ID, logger
- [ ] Generate RS256 key pair for JWT
- [ ] Write migration runner

#### Migrations
- [ ] `001` — users table
- [ ] `002` — accounts table
- [ ] `003` — categories table
- [ ] `004` — transactions table
- [ ] `005` — budgets table
- [ ] `006` — goals table
- [ ] `007` — notifications table
- [ ] `008` — subscriptions table
- [ ] `009` — seed default categories

#### Auth Service
- [ ] POST `/auth/register` — email + password
- [ ] POST `/auth/login` — return access + refresh tokens
- [ ] POST `/auth/refresh` — rotate tokens
- [ ] DELETE `/auth/logout` — invalidate refresh token
- [ ] POST `/auth/apple` — Apple Sign-In validation
- [ ] Email verification flow (send link, verify endpoint)
- [ ] Auth middleware (JWT RS256 validation)
- [ ] Rate limit: 10 req/min on auth endpoints

#### User Service
- [ ] GET `/user/profile`
- [ ] PATCH `/user/profile` (name, avatar, language, currency)
- [ ] DELETE `/user/account` (soft delete, 30-day recovery)

#### Account Service
- [ ] GET `/accounts`
- [ ] POST `/accounts`
- [ ] GET `/accounts/:id`
- [ ] PATCH `/accounts/:id`
- [ ] DELETE `/accounts/:id` (soft delete / archive)
- [ ] Balance recalculation on transaction add/edit/delete

#### Transaction Service
- [ ] GET `/transactions` (paginated, filterable)
- [ ] POST `/transactions`
- [ ] GET `/transactions/:id`
- [ ] PATCH `/transactions/:id`
- [ ] DELETE `/transactions/:id` (soft delete)
- [ ] POST `/transactions/import` (CSV)
- [ ] Transfer type: debit source + credit destination atomically
- [ ] Split transaction support
- [ ] Recurring rule engine (daily/weekly/monthly/yearly)
- [ ] Keyword-based auto-categorization (rule engine)
- [ ] Duplicate detection (same amount + date + note)

#### Category Service
- [ ] GET `/categories` (system + user's custom)
- [ ] POST `/categories` (custom, free: max 5)
- [ ] PATCH `/categories/:id`
- [ ] DELETE `/categories/:id`

#### Budget Service
- [ ] GET `/budgets`
- [ ] POST `/budgets`
- [ ] PATCH `/budgets/:id`
- [ ] DELETE `/budgets/:id`
- [ ] Threshold check on transaction create/update (50%, 80%, 100%)
- [ ] Trigger notification job on threshold breach

#### Goal Service
- [ ] GET `/goals`
- [ ] POST `/goals`
- [ ] GET `/goals/:id`
- [ ] PATCH `/goals/:id`
- [ ] DELETE `/goals/:id`
- [ ] POST `/goals/:id/deposit`
- [ ] Milestone check (25%, 50%, 75%, 100%)
- [ ] Status transitions: active → completed → archived / expired

#### Analytics Service
- [ ] GET `/analytics/spending` (by category, date range)
- [ ] GET `/analytics/income-expense` (weekly/monthly)
- [ ] GET `/analytics/cashflow` (daily)
- [ ] GET `/analytics/net-worth` (all-time)
- [ ] GET `/analytics/savings-rate`

#### Notification Service
- [ ] GET `/notifications`
- [ ] PATCH `/notifications/:id/read`
- [ ] PATCH `/notifications/read-all`
- [ ] APNS integration (iOS push)
- [ ] Background worker: process notification queue from SQS
- [ ] Weekly spending summary job (cron: Sunday 19:00 WIB)

#### Subscription Service
- [ ] GET `/subscription`
- [ ] POST `/subscription/upgrade`
- [ ] POST `/subscription/cancel`
- [ ] Apple IAP receipt validation
- [ ] Feature gate middleware (check tier before serving premium endpoints)

---

### iOS App

#### Setup
- [ ] Create Xcode project (SwiftUI, iOS 16+)
- [ ] Set up folder structure per `/ios/MoneyFlow/`
- [ ] Configure SwiftLint
- [ ] Set up Fastlane for TestFlight
- [ ] Configure certificate pinning
- [ ] Set up environment configs (dev/staging/prod base URLs)

#### Core Layer
- [ ] `APIClient` — URLSession wrapper, base request builder
- [ ] `RequestInterceptor` — attach JWT, handle 401 → refresh
- [ ] `KeychainManager` — store/read/delete tokens
- [ ] `AuthManager` — auth state observable object
- [ ] `BiometricManager` — Face ID / Touch ID
- [ ] All `Core/Models/` structs (Codable)
- [ ] IDR currency formatter (`Decimal+Currency`)
- [ ] Date helpers (`Date+Helpers`)
- [ ] Color + theme tokens (`Color+Theme`)

#### Auth Feature
- [ ] `LoginView` — email/password form + Apple Sign-In button
- [ ] `RegisterView` — registration form
- [ ] `BiometricPromptView` — Face ID gate on app open
- [ ] `LoginViewModel` — API call, token storage, error handling
- [ ] `RegisterViewModel`
- [ ] App-level auth state routing (login vs. main tab bar)

#### Dashboard Feature
- [ ] `DashboardView` — tab entry, pull-to-refresh
- [ ] `NetWorthCardView`
- [ ] `BudgetSummaryCardView`
- [ ] `GoalProgressCardView`
- [ ] `DashboardViewModel` — fetch all dashboard data concurrently

#### Transactions Feature
- [ ] `TransactionListView` — paginated list, search bar
- [ ] `TransactionDetailView`
- [ ] `AddTransactionView` — amount, type, category, date, note, account
- [ ] `SplitTransactionView`
- [ ] `TransactionFilterView` — date range, category, account, amount
- [ ] `ImportCSVView` — file picker, column mapping, preview, import
- [ ] `TransactionListViewModel`
- [ ] `AddTransactionViewModel`

#### Accounts Feature
- [ ] `AccountListView`
- [ ] `AccountDetailView` — balance, recent transactions
- [ ] `AddAccountView` — type, name, opening balance
- [ ] `AccountViewModel`

#### Budgets Feature
- [ ] `BudgetListView` — monthly overview, progress bars
- [ ] `BudgetDetailView` — category breakdown, transaction list
- [ ] `CreateBudgetView` — category picker, amount, month
- [ ] `BudgetProgressBarView` — reusable component (green/yellow/red)
- [ ] `BudgetViewModel`

#### Goals Feature
- [ ] `GoalListView`
- [ ] `GoalDetailView` — progress, deposits history, on-track status
- [ ] `CreateGoalView` — name, icon, target amount, target date
- [ ] `GoalDepositView` — log a deposit
- [ ] `GoalCompletionView` — celebration animation (Lottie)
- [ ] `GoalViewModel`

#### Analytics Feature
- [ ] `AnalyticsView` — tab entry, date range selector
- [ ] `SpendingPieChartView` (Swift Charts)
- [ ] `IncomeExpenseBarChartView` (Swift Charts)
- [ ] `CashFlowLineChartView` (Swift Charts)
- [ ] `NetWorthChartView` (Swift Charts)
- [ ] `DateRangeSelectorView` — preset chips + custom picker
- [ ] `AnalyticsViewModel`

#### Notifications Feature
- [ ] `NotificationListView` — unread badge, mark read
- [ ] `NotificationViewModel`
- [ ] Push notification registration on onboarding

#### Settings Feature
- [ ] `SettingsView` — grouped table
- [ ] `ProfileView`
- [ ] `SecuritySettingsView` — biometric toggle, PIN change
- [ ] `NotificationSettingsView` — per-type toggles
- [ ] `SubscriptionView` — current plan, upgrade CTA
- [ ] `DataManagementView` — CSV export, delete account
- [ ] `SettingsViewModel`

#### Tests
- [ ] `AuthManagerTests` — token storage, refresh logic
- [ ] `BudgetViewModelTests` — threshold calculations
- [ ] `GoalViewModelTests` — progress, on-track status
- [ ] `OnboardingUITests` — full onboarding flow
- [ ] `AddTransactionUITests` — happy path
- [ ] `DashboardUITests` — load state, pull-to-refresh

---

### Infrastructure

#### Local Dev
- [ ] `docker-compose.yml` — postgres, redis, localstack (S3, SQS)
- [ ] `backend/.env.example` — all required env vars
- [ ] `scripts/migrate.sh`
- [ ] `scripts/seed.sh`
- [ ] `scripts/rollback.sh`

#### Terraform (Staging first)
- [ ] VPC + subnets + security groups
- [ ] ECS Fargate cluster + task definition + service
- [ ] RDS PostgreSQL (t3.micro for staging)
- [ ] ElastiCache Redis (cache.t3.micro for staging)
- [ ] S3 bucket (receipts + exports)
- [ ] SQS queue (notification jobs)
- [ ] Secrets Manager (JWT keys, DB credentials)
- [ ] Application Load Balancer + target group

#### CI/CD
- [ ] `backend-ci.yml` — lint + test + build on PR
- [ ] `backend-deploy.yml` — build image → ECR → ECS deploy on main merge
- [ ] `ios-ci.yml` — swiftlint + xcodebuild test on PR
- [ ] `ios-testflight.yml` — archive + upload on release tag
- [ ] `security-scan.yml` — OWASP ZAP + Snyk weekly
- [ ] `db-migrate.yml` — run migrations before ECS deploy

---

## Phase 2 — Bank Sync + AI (Month 4–6)

- [ ] Fintech aggregator integration (research: Ayoconnect, Brick, Finantier)
- [ ] BCA sync via aggregator
- [ ] GoPay sync
- [ ] ShopeePay sync
- [ ] ML-based auto-categorization model
- [ ] AI insights engine (proactive push)
- [ ] Android app kickoff
- [ ] `ConnectBankView` — OAuth handoff
- [ ] Background sync worker (every 4h)
- [ ] Duplicate detection for synced transactions
- [ ] `CoreDataStack` — offline cache for synced data

---

## Phase 3 — Shared Finance + AI Chat (Month 7–9)

- [ ] Shared Space backend (group, members, roles)
- [ ] Shared Space iOS UI
- [ ] AI chat assistant (LLM integration)
- [ ] `AIAssistantView` + `AIAssistantViewModel`
- [ ] Investment account type + tracking
- [ ] Subscription management screen (billing history)

---

## Phase 4 — Scale + Compliance (Month 10–12)

- [ ] Web dashboard (React / Next.js)
- [ ] OJK compliance audit
- [ ] Tax export (CSV format per Indonesian UMKM requirements)
- [ ] Performance hardening for 100K MAU
- [ ] Credit score monitoring integration
- [ ] Migrate ECS → EKS if needed

---

## QA Checklist (pre-launch per phase)

- [ ] All AC items from PRD verified
- [ ] API negative tests passing (invalid input, missing auth, rate limit)
- [ ] Biometric auth tested on real device (not simulator)
- [ ] Offline mode tested (airplane mode)
- [ ] CSV import tested with BCA, Mandiri export formats
- [ ] Push notifications tested (budget alert, goal milestone, weekly summary)
- [ ] Split transaction amounts validation
- [ ] Recurring transaction generation verified
- [ ] Subscription feature gating verified (free vs. premium limits)
- [ ] Performance: dashboard load < 2s on iPhone 12 on 4G
- [ ] Performance: transaction list 1000 items < 1s render
- [ ] Security: no tokens in logs or crash reports
- [ ] Security: Keychain used (not UserDefaults) for tokens
- [ ] OWASP ZAP scan clean
- [ ] TestFlight beta: 10+ users for 1 week before App Store submit
