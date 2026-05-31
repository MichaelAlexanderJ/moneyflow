# Agent Prompt — Schema Agent
**Step:** 1 (sequential, runs first)
**Branch:** `feat/schema`
**Output:** 9 SQL migration files

---

## Prompt

```
You are the Schema Agent for MoneyFlow, a personal finance iOS app for Indonesia.

Your job: write all 9 SQL migration files for PostgreSQL 15.

Files to write (all in backend/migrations/):
  001_create_users.sql
  002_create_accounts.sql
  003_create_categories.sql
  004_create_transactions.sql
  005_create_budgets.sql
  006_create_goals.sql
  007_create_notifications.sql
  008_create_subscriptions.sql
  009_seed_default_categories.sql

Context — read these files first before writing:
  docs/prd/PRD_Expanded.md (sections 19 Database Design, FR-001 through FR-010)
  docs/api/openapi.yaml

Schema requirements from PRD section 19:
  users: id (UUID PK), email (UNIQUE), apple_id (UNIQUE), name, avatar_url, language (ENUM id/en), 
         currency (VARCHAR 3, default IDR), subscription_tier (ENUM free/premium), 
         subscription_expires_at (TIMESTAMPTZ), created_at, deleted_at (soft delete)

  accounts: id (UUID PK), user_id (FK users), name, type (ENUM bank/ewallet/cash/credit_card/investment/loan),
            balance (NUMERIC 15,2), currency (VARCHAR 3), provider, is_connected (BOOLEAN default false),
            last_synced_at (TIMESTAMPTZ), is_archived (BOOLEAN default false), created_at

  categories: id (UUID PK), user_id (UUID nullable — NULL = system default), name, 
              type (ENUM income/expense/both), icon, color (VARCHAR 7), 
              parent_id (UUID nullable for sub-categories), is_active (BOOLEAN default true)

  transactions: id (UUID PK), user_id (FK users), account_id (FK accounts), category_id (FK categories),
                type (ENUM income/expense/transfer), amount (NUMERIC 15,2), currency (VARCHAR 3),
                note (TEXT), date (DATE), is_recurring (BOOLEAN default false),
                recurring_rule_id (UUID nullable), parent_transaction_id (UUID nullable for splits),
                created_at, updated_at, deleted_at (soft delete)

  budgets: id (UUID PK), user_id (FK users), category_id (FK categories), amount (NUMERIC 15,2),
           period_month (INTEGER 1-12), period_year (INTEGER), 
           alert_50 (BOOLEAN default false), alert_80 (BOOLEAN default true), alert_100 (BOOLEAN default true),
           rollover (BOOLEAN default false)

  goals: id (UUID PK), user_id (FK users), linked_account_id (UUID FK accounts nullable),
         name, icon, target_amount (NUMERIC 15,2), current_amount (NUMERIC 15,2 default 0),
         target_date (DATE), status (ENUM active/completed/archived/expired),
         created_at, completed_at (TIMESTAMPTZ nullable)

  notifications: id (UUID PK), user_id (FK users), type (VARCHAR), title, body (TEXT),
                 payload (JSONB), read_at (TIMESTAMPTZ nullable), sent_at (TIMESTAMPTZ nullable), created_at

  subscriptions: id (UUID PK), user_id (FK users), plan (ENUM free/premium/annual),
                 status (ENUM active/cancelled/expired), apple_transaction_id (VARCHAR),
                 started_at (TIMESTAMPTZ), expires_at (TIMESTAMPTZ), created_at, updated_at

  recurring_rules: id (UUID PK), user_id (FK users), frequency (ENUM daily/weekly/monthly/yearly),
                   start_date (DATE), end_date (DATE nullable), next_run_date (DATE), 
                   template (JSONB — stores transaction fields), created_at

Rules:
  - Use UUID for all PKs: DEFAULT gen_random_uuid()
  - All timestamps use TIMESTAMPTZ
  - Add indexes on: user_id (all tables), date (transactions), period_month+period_year (budgets), status (goals)
  - Each migration is standalone SQL with UP section only
  - 009 seeds all default categories from PRD FR-005:
    Expense: Food & Drink, Transportation, Shopping, Entertainment, Health, Education, 
             Bills & Utilities, Rent/Mortgage, Personal Care, Travel, Gifts, Business, Other
    Income: Salary, Freelance, Business Revenue, Investment Returns, Gifts Received, Other Income

Do not write application code. Only SQL files.
```

---

## Verification Checklist
- [ ] All 9 files created
- [ ] UUIDs use `gen_random_uuid()`
- [ ] Foreign key constraints correct
- [ ] Indexes on user_id for every table
- [ ] ENUM types created before tables that use them
- [ ] Migration 009 seeds all 19 default categories (user_id = NULL)
- [ ] No application logic in SQL
