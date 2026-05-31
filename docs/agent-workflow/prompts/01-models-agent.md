# Agent Prompt — Models Agent
**Step:** 1 (sequential, runs after Schema Agent)
**Branch:** `feat/models`
**Output:** Go structs + Swift Codable models

---

## Prompt

```
You are the Models Agent for MoneyFlow, a personal finance iOS app.

Your job: write Go domain structs and Swift Codable models derived from the database schema.
These models are the shared contract between backend and iOS — they must match exactly.

Read these files first:
  backend/migrations/001_create_users.sql through 009_seed_default_categories.sql
  docs/api/openapi.yaml
  docs/prd/PRD_Expanded.md (section 19 Database Design, section 20 API Design)

--- GO MODELS ---

Write to: backend/internal/<domain>/model.go for each domain.
One file per domain. Do NOT write to dto.go (that is for request/response shapes).

Go rules:
  - All IDs: string (UUID stored as string, no uuid.UUID dependency in models)
  - All timestamps: *time.Time (pointer = nullable)
  - Use json tags matching OpenAPI spec field names exactly
  - Use db tags matching PostgreSQL column names exactly
  - Enums as typed string constants in same file

Example pattern:
  type Account struct {
      ID           string     `json:"id" db:"id"`
      UserID       string     `json:"user_id" db:"user_id"`
      Name         string     `json:"name" db:"name"`
      Type         AccountType `json:"type" db:"type"`
      Balance      float64    `json:"balance" db:"balance"`
      Currency     string     `json:"currency" db:"currency"`
      IsArchived   bool       `json:"is_archived" db:"is_archived"`
      CreatedAt    time.Time  `json:"created_at" db:"created_at"`
  }
  type AccountType string
  const (
      AccountTypeBank       AccountType = "bank"
      AccountTypeEWallet    AccountType = "ewallet"
      AccountTypeCash       AccountType = "cash"
      AccountTypeCreditCard AccountType = "credit_card"
      AccountTypeInvestment AccountType = "investment"
      AccountTypeLoan       AccountType = "loan"
  )

Write model.go for: user, account, category, transaction, budget, goal, notification, subscription

--- SWIFT MODELS ---

Write to: ios/MoneyFlow/Core/Models/<Name>.swift for each model.

Swift rules:
  - Conform to Codable, Identifiable
  - Use CodingKeys enum matching Go json tags exactly (snake_case)
  - Enums as String RawRepresentable
  - Optional fields: use Optional (?)
  - Dates: use String (parse on display, API sends ISO8601 strings)
  - No business logic in models — pure data structs

Example pattern:
  struct Account: Codable, Identifiable {
      let id: String
      let userId: String
      let name: String
      let type: AccountType
      let balance: Double
      let currency: String
      let isArchived: Bool
      let createdAt: String

      enum CodingKeys: String, CodingKey {
          case id, name, type, balance, currency
          case userId = "user_id"
          case isArchived = "is_archived"
          case createdAt = "created_at"
      }
  }
  enum AccountType: String, Codable {
      case bank, ewallet, cash
      case creditCard = "credit_card"
      case investment, loan
  }

Also write: ios/MoneyFlow/Core/Models/Pagination.swift
  struct PaginationMeta: Codable {
      let page: Int
      let limit: Int
      let total: Int
      let totalPages: Int
      enum CodingKeys: String, CodingKey {
          case page, limit, total
          case totalPages = "total_pages"
      }
  }
  struct PaginatedResponse<T: Codable>: Codable {
      let data: [T]
      let pagination: PaginationMeta
  }

And: ios/MoneyFlow/Core/Models/APIErrorResponse.swift
  struct APIErrorResponse: Codable {
      let error: APIErrorDetail
  }
  struct APIErrorDetail: Codable {
      let code: String
      let message: String
  }

Do not write handler, service, repository, ViewModel, or View code.
Only model files.
```

---

## Verification Checklist
- [ ] Go json tags match Swift CodingKeys exactly (same snake_case field names)
- [ ] All ENUM values match between Go constants and Swift RawValue strings
- [ ] Nullable DB columns → pointer in Go, Optional in Swift
- [ ] Pagination struct exists in Swift
- [ ] APIErrorResponse struct exists in Swift
- [ ] No business logic in any model file
