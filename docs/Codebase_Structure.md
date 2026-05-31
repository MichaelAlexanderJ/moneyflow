# MoneyFlow — Codebase Structure
**iOS-first Personal Finance App | Go Backend | AWS Infrastructure**

---

## Repository Layout

Monorepo using a single GitHub repository.

```
moneyflow/
├── backend/                    # Go API server
├── ios/                        # SwiftUI iOS app
├── infra/                      # Terraform + AWS configs
├── docs/                       # Architecture docs, API specs, PRD
├── scripts/                    # Dev tooling, seed scripts
├── .github/                    # CI/CD workflows
└── docker-compose.yml          # Local dev stack
```

---

## Backend Structure (`/backend`)

Go monolith (MVP) → microservices (Phase 2+)

```
backend/
├── cmd/
│   ├── api/
│   │   └── main.go             # HTTP server entrypoint
│   └── worker/
│       └── main.go             # Background job processor (SQS consumer)
│
├── internal/                   # Private app code (not importable externally)
│   ├── auth/
│   │   ├── handler.go          # HTTP handlers: register, login, refresh, logout
│   │   ├── service.go          # Business logic: JWT issue/validate, biometric token
│   │   ├── repository.go       # DB queries: user lookup, session storage
│   │   ├── middleware.go       # Auth middleware: JWT validation, rate limit
│   │   └── dto.go              # Request/response structs
│   │
│   ├── user/
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── repository.go
│   │   └── dto.go
│   │
│   ├── account/
│   │   ├── handler.go          # CRUD + sync trigger
│   │   ├── service.go          # Balance calculation, archival logic
│   │   ├── repository.go
│   │   ├── sync/
│   │   │   ├── aggregator.go   # Fintech aggregator client (Phase 2)
│   │   │   └── provider/
│   │   │       ├── bca.go
│   │   │       ├── gopay.go
│   │   │       └── shopeepay.go
│   │   └── dto.go
│   │
│   ├── transaction/
│   │   ├── handler.go
│   │   ├── service.go          # Split tx, recurring, duplicate detection
│   │   ├── repository.go
│   │   ├── importer/
│   │   │   ├── csv.go          # CSV import parser
│   │   │   └── normalizer.go   # Map bank CSV columns → transaction model
│   │   ├── categorizer/
│   │   │   ├── rule_engine.go  # MVP: keyword rules
│   │   │   └── ml_client.go    # Phase 2: ML categorization API call
│   │   └── dto.go
│   │
│   ├── category/
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── repository.go
│   │   ├── seeds.go            # Default category definitions
│   │   └── dto.go
│   │
│   ├── budget/
│   │   ├── handler.go
│   │   ├── service.go          # Spending calculation, threshold detection
│   │   ├── repository.go
│   │   └── dto.go
│   │
│   ├── goal/
│   │   ├── handler.go
│   │   ├── service.go          # Progress calc, milestone detection, status transitions
│   │   ├── repository.go
│   │   └── dto.go
│   │
│   ├── analytics/
│   │   ├── handler.go
│   │   ├── service.go          # Aggregation queries, chart data preparation
│   │   ├── repository.go       # Complex SQL: GROUP BY, date bucketing
│   │   └── dto.go
│   │
│   ├── notification/
│   │   ├── handler.go
│   │   ├── service.go          # Send, mark read, preferences
│   │   ├── repository.go
│   │   ├── push/
│   │   │   ├── apns.go         # Apple Push Notification service
│   │   │   └── fcm.go          # Firebase (Android, Phase 2)
│   │   └── dto.go
│   │
│   ├── subscription/
│   │   ├── handler.go
│   │   ├── service.go          # Plan management, feature gating
│   │   ├── repository.go
│   │   ├── iap/
│   │   │   └── apple.go        # Apple In-App Purchase receipt validation
│   │   └── dto.go
│   │
│   └── shared/
│       ├── handler.go          # Shared wallet endpoints (Phase 3)
│       ├── service.go
│       ├── repository.go
│       └── dto.go
│
├── pkg/                        # Shared, importable utilities
│   ├── database/
│   │   ├── postgres.go         # Connection pool setup, health check
│   │   └── migration.go        # Migration runner
│   ├── cache/
│   │   └── redis.go            # Redis client wrapper
│   ├── queue/
│   │   └── sqs.go              # AWS SQS producer/consumer
│   ├── storage/
│   │   └── s3.go               # AWS S3 upload/download
│   ├── jwt/
│   │   └── jwt.go              # RS256 sign/verify helpers
│   ├── pagination/
│   │   └── pagination.go       # Page/limit/sort parsing
│   ├── validator/
│   │   └── validator.go        # Request validation wrapper
│   ├── errors/
│   │   └── errors.go           # Typed app errors, HTTP mapping
│   ├── logger/
│   │   └── logger.go           # Structured JSON logger (slog or zap)
│   └── config/
│       └── config.go           # Env-based config loading
│
├── migrations/                 # SQL migration files
│   ├── 001_create_users.sql
│   ├── 002_create_accounts.sql
│   ├── 003_create_categories.sql
│   ├── 004_create_transactions.sql
│   ├── 005_create_budgets.sql
│   ├── 006_create_goals.sql
│   ├── 007_create_notifications.sql
│   ├── 008_create_subscriptions.sql
│   └── 009_seed_default_categories.sql
│
├── tests/
│   ├── integration/            # API integration tests (real DB)
│   │   ├── auth_test.go
│   │   ├── transaction_test.go
│   │   └── budget_test.go
│   └── fixtures/               # Test data helpers
│
├── Dockerfile
├── .env.example
└── go.mod
```

### Key Dependencies
```
github.com/go-chi/chi/v5       # HTTP router
github.com/jackc/pgx/v5        # PostgreSQL driver
github.com/redis/go-redis/v9   # Redis client
github.com/golang-jwt/jwt/v5   # JWT
github.com/aws/aws-sdk-go-v2   # AWS SDK (SQS, S3, Secrets Manager)
github.com/stretchr/testify     # Test assertions
golang.org/x/crypto             # bcrypt
github.com/go-playground/validator/v10  # Input validation
```

---

## iOS Structure (`/ios`)

Swift 5.9+, SwiftUI, iOS 16+ minimum

```
ios/
├── MoneyFlow.xcodeproj
├── MoneyFlow/
│   ├── App/
│   │   ├── MoneyFlowApp.swift          # @main entry point
│   │   ├── AppDelegate.swift           # Push notification setup
│   │   └── AppEnvironment.swift        # DI container / environment object
│   │
│   ├── Features/
│   │   ├── Auth/
│   │   │   ├── Views/
│   │   │   │   ├── LoginView.swift
│   │   │   │   ├── RegisterView.swift
│   │   │   │   └── BiometricPromptView.swift
│   │   │   ├── ViewModels/
│   │   │   │   ├── LoginViewModel.swift
│   │   │   │   └── RegisterViewModel.swift
│   │   │   └── Models/
│   │   │       └── AuthToken.swift
│   │   │
│   │   ├── Dashboard/
│   │   │   ├── Views/
│   │   │   │   ├── DashboardView.swift         # Main tab screen
│   │   │   │   ├── NetWorthCardView.swift
│   │   │   │   ├── BudgetSummaryCardView.swift
│   │   │   │   └── GoalProgressCardView.swift
│   │   │   └── ViewModels/
│   │   │       └── DashboardViewModel.swift
│   │   │
│   │   ├── Transactions/
│   │   │   ├── Views/
│   │   │   │   ├── TransactionListView.swift
│   │   │   │   ├── TransactionDetailView.swift
│   │   │   │   ├── AddTransactionView.swift
│   │   │   │   ├── SplitTransactionView.swift
│   │   │   │   ├── TransactionFilterView.swift
│   │   │   │   └── ImportCSVView.swift
│   │   │   └── ViewModels/
│   │   │       ├── TransactionListViewModel.swift
│   │   │       └── AddTransactionViewModel.swift
│   │   │
│   │   ├── Accounts/
│   │   │   ├── Views/
│   │   │   │   ├── AccountListView.swift
│   │   │   │   ├── AccountDetailView.swift
│   │   │   │   ├── AddAccountView.swift
│   │   │   │   └── ConnectBankView.swift      # Phase 2
│   │   │   └── ViewModels/
│   │   │       └── AccountViewModel.swift
│   │   │
│   │   ├── Budgets/
│   │   │   ├── Views/
│   │   │   │   ├── BudgetListView.swift
│   │   │   │   ├── BudgetDetailView.swift
│   │   │   │   ├── CreateBudgetView.swift
│   │   │   │   └── BudgetProgressBarView.swift
│   │   │   └── ViewModels/
│   │   │       └── BudgetViewModel.swift
│   │   │
│   │   ├── Goals/
│   │   │   ├── Views/
│   │   │   │   ├── GoalListView.swift
│   │   │   │   ├── GoalDetailView.swift
│   │   │   │   ├── CreateGoalView.swift
│   │   │   │   ├── GoalDepositView.swift
│   │   │   │   └── GoalCompletionView.swift   # Celebration animation
│   │   │   └── ViewModels/
│   │   │       └── GoalViewModel.swift
│   │   │
│   │   ├── Analytics/
│   │   │   ├── Views/
│   │   │   │   ├── AnalyticsView.swift         # Tab entry
│   │   │   │   ├── SpendingPieChartView.swift
│   │   │   │   ├── IncomeExpenseBarChartView.swift
│   │   │   │   ├── CashFlowLineChartView.swift
│   │   │   │   ├── NetWorthChartView.swift
│   │   │   │   └── DateRangeSelectorView.swift
│   │   │   └── ViewModels/
│   │   │       └── AnalyticsViewModel.swift
│   │   │
│   │   ├── AIAssistant/                       # Phase 2
│   │   │   ├── Views/
│   │   │   │   ├── AIAssistantView.swift
│   │   │   │   └── InsightCardView.swift
│   │   │   └── ViewModels/
│   │   │       └── AIAssistantViewModel.swift
│   │   │
│   │   ├── SharedFinance/                     # Phase 3
│   │   │   ├── Views/
│   │   │   │   ├── SharedSpaceView.swift
│   │   │   │   ├── CreateSharedSpaceView.swift
│   │   │   │   └── MemberManagementView.swift
│   │   │   └── ViewModels/
│   │   │       └── SharedFinanceViewModel.swift
│   │   │
│   │   ├── Notifications/
│   │   │   ├── Views/
│   │   │   │   └── NotificationListView.swift
│   │   │   └── ViewModels/
│   │   │       └── NotificationViewModel.swift
│   │   │
│   │   └── Settings/
│   │       ├── Views/
│   │       │   ├── SettingsView.swift
│   │       │   ├── ProfileView.swift
│   │       │   ├── SecuritySettingsView.swift
│   │       │   ├── NotificationSettingsView.swift
│   │       │   ├── SubscriptionView.swift
│   │       │   └── DataManagementView.swift
│   │       └── ViewModels/
│   │           └── SettingsViewModel.swift
│   │
│   ├── Core/
│   │   ├── Network/
│   │   │   ├── APIClient.swift             # URLSession wrapper, base request builder
│   │   │   ├── APIEndpoints.swift          # All endpoint definitions
│   │   │   ├── APIError.swift              # Typed network errors
│   │   │   ├── RequestInterceptor.swift    # JWT attach + refresh on 401
│   │   │   └── MockAPIClient.swift         # For testing
│   │   │
│   │   ├── Storage/
│   │   │   ├── KeychainManager.swift       # Token storage
│   │   │   ├── UserDefaultsManager.swift   # Non-sensitive prefs
│   │   │   └── CoreDataStack.swift         # Offline cache (Phase 2)
│   │   │
│   │   ├── Auth/
│   │   │   ├── AuthManager.swift           # Auth state, token lifecycle
│   │   │   └── BiometricManager.swift      # Face ID / Touch ID
│   │   │
│   │   ├── Push/
│   │   │   └── PushNotificationManager.swift
│   │   │
│   │   ├── Models/                         # Codable API response models
│   │   │   ├── User.swift
│   │   │   ├── Account.swift
│   │   │   ├── Transaction.swift
│   │   │   ├── Category.swift
│   │   │   ├── Budget.swift
│   │   │   ├── Goal.swift
│   │   │   ├── Notification.swift
│   │   │   └── Pagination.swift
│   │   │
│   │   ├── Extensions/
│   │   │   ├── Decimal+Currency.swift      # IDR formatting
│   │   │   ├── Date+Helpers.swift
│   │   │   └── Color+Theme.swift
│   │   │
│   │   └── Utils/
│   │       ├── Constants.swift
│   │       └── Formatters.swift
│   │
│   └── Resources/
│       ├── Assets.xcassets                 # Colors, icons, images
│       ├── Localizable.strings             # EN strings
│       ├── Localizable-id.strings          # Bahasa Indonesia strings
│       └── Info.plist
│
└── MoneyFlowTests/
    ├── Unit/
    │   ├── AuthManagerTests.swift
    │   ├── BudgetViewModelTests.swift
    │   └── GoalViewModelTests.swift
    └── UI/
        ├── OnboardingUITests.swift
        ├── AddTransactionUITests.swift
        └── DashboardUITests.swift
```

---

## Infrastructure (`/infra`)

```
infra/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── modules/
│   │   ├── networking/         # VPC, subnets, security groups
│   │   │   ├── main.tf
│   │   │   └── variables.tf
│   │   ├── ecs/                # ECS Fargate cluster + task definitions
│   │   │   ├── main.tf
│   │   │   └── variables.tf
│   │   ├── rds/                # PostgreSQL RDS instance
│   │   │   ├── main.tf
│   │   │   └── variables.tf
│   │   ├── elasticache/        # Redis cluster
│   │   │   └── main.tf
│   │   ├── s3/                 # Buckets for receipts + exports
│   │   │   └── main.tf
│   │   ├── sqs/                # Job queues
│   │   │   └── main.tf
│   │   └── secrets/            # Secrets Manager config
│   │       └── main.tf
│   └── environments/
│       ├── staging/
│       │   └── terraform.tfvars
│       └── production/
│           └── terraform.tfvars
│
└── scripts/
    ├── migrate.sh              # Run DB migrations
    ├── seed.sh                 # Seed default categories
    └── rollback.sh             # Migration rollback
```

---

## CI/CD (`.github/workflows/`)

```
.github/
└── workflows/
    ├── backend-ci.yml          # Go: lint, test, build on PR
    ├── backend-deploy.yml      # Deploy to ECS on merge to main
    ├── ios-ci.yml              # Swift: lint, test, archive on PR
    ├── ios-testflight.yml      # Upload to TestFlight on release tag
    ├── security-scan.yml       # OWASP ZAP + Snyk on schedule
    └── db-migrate.yml          # Run migrations on deploy
```

### Backend CI Pipeline Steps
```
PR opened → 
  1. golangci-lint
  2. go test ./... (with test DB via docker-compose)
  3. go build (verify compiles)
  4. docker build (verify image builds)
  
Merge to main →
  5. docker build + push to ECR
  6. db-migrate on staging
  7. deploy to ECS staging
  8. smoke test staging
  9. (manual gate) deploy to production
```

### iOS CI Pipeline Steps
```
PR opened →
  1. swiftlint
  2. xcodebuild test (unit + UI on simulator)
  3. xcodebuild archive (verify release build)

Release tag (vX.X.X) →
  4. xcodebuild archive
  5. upload to TestFlight via Fastlane
```

---

## Local Development Setup

### Prerequisites
- Go 1.22+
- Docker + Docker Compose
- Xcode 15+
- `brew install golangci-lint swiftlint fastlane`

### Start local stack
```bash
# Backend + DB + Redis
docker-compose up -d

# Run migrations
./scripts/migrate.sh

# Seed default data
./scripts/seed.sh

# Start API server
cd backend && go run cmd/api/main.go
```

### Environment Variables (`backend/.env.example`)
```
# Database
DATABASE_URL=postgres://moneyflow:password@localhost:5432/moneyflow

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_PRIVATE_KEY_PATH=./keys/private.pem
JWT_PUBLIC_KEY_PATH=./keys/public.pem

# AWS (local: use LocalStack or minio)
AWS_REGION=ap-southeast-1
AWS_S3_BUCKET=moneyflow-uploads
AWS_SQS_QUEUE_URL=...

# Apple
APPLE_TEAM_ID=...
APPLE_CLIENT_ID=...

# APNS
APNS_KEY_ID=...
APNS_KEY_PATH=./keys/apns.p8
```

---

## Docs (`/docs`)

```
docs/
├── architecture/
│   ├── system-design.md        # High-level architecture diagram + description
│   ├── data-flow.md            # Transaction data flow, sync flow
│   └── decisions/              # Architecture Decision Records (ADRs)
│       ├── ADR-001-go-backend.md
│       ├── ADR-002-monorepo.md
│       └── ADR-003-jwt-rs256.md
├── api/
│   ├── openapi.yaml            # OpenAPI 3.0 spec (source of truth)
│   └── postman/
│       └── MoneyFlow.postman_collection.json
└── prd/
    ├── PRD_Expanded.md         # This document
    └── MoneyFlow_Original.docx
```

---

## Naming Conventions

| Context | Convention | Example |
|---|---|---|
| Go packages | lowercase, single word | `transaction`, `auth` |
| Go files | snake_case | `transaction_service.go` |
| Go types/interfaces | PascalCase | `TransactionService`, `Repository` |
| Swift files | PascalCase | `AddTransactionView.swift` |
| Swift types | PascalCase | `TransactionViewModel` |
| DB tables | snake_case, plural | `transactions`, `savings_goals` |
| DB columns | snake_case | `created_at`, `user_id` |
| API endpoints | kebab-case | `/savings-goals`, `/budget-alerts` |
| Env vars | SCREAMING_SNAKE | `DATABASE_URL`, `JWT_PRIVATE_KEY_PATH` |
| Git branches | kebab-case with prefix | `feat/add-goal`, `fix/budget-alert`, `chore/update-deps` |

---

## Feature Flag Strategy (MVP → Phase 2+ gating)

Flags stored in Redis, manageable from admin panel:

```
flags:bank_sync_enabled = false          # Phase 2
flags:ai_assistant_enabled = false       # Phase 2
flags:shared_finance_enabled = false     # Phase 3
flags:android_app_enabled = false        # Phase 2
```

Backend checks flag on feature endpoints, returns `403 Feature not available` if disabled.
iOS checks flag from `/config` endpoint on app launch, hides UI elements accordingly.
