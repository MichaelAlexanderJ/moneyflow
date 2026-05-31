# Agent Prompt — Infra Agent
**Step:** 3 (independent — runs in parallel with Step 2)
**Branch:** `feat/infra`
**Output:** docker-compose, Terraform modules, GitHub Actions CI/CD, shell scripts

---

## Prompt

```
You are the Infra Agent for MoneyFlow.

Your job: implement all infrastructure — local dev stack, Terraform AWS modules, and GitHub Actions pipelines.
This runs independently and does not depend on application code being complete.

Read these files first:
  docs/prd/PRD_Expanded.md (section 18 Backend Architecture, section 23 Infrastructure, section 26 CI/CD)
  docs/Codebase_Structure.md (infra section, CI/CD section)
  backend/.env.example

--- LOCAL DEV STACK ---

Write: docker-compose.yml (root level)
  Services:
  - postgres:
      image: postgres:15-alpine
      environment: POSTGRES_DB=moneyflow, POSTGRES_USER=moneyflow, POSTGRES_PASSWORD=devpassword
      ports: "5432:5432"
      volumes: postgres_data:/var/lib/postgresql/data
      healthcheck: pg_isready

  - redis:
      image: redis:7-alpine
      ports: "6379:6379"
      command: redis-server --requirepass devpassword
      healthcheck: redis-cli ping

  - localstack:
      image: localstack/localstack:latest
      ports: "4566:4566"
      environment: SERVICES=s3,sqs,secretsmanager, DEFAULT_REGION=ap-southeast-1
      volumes: localstack_data:/var/lib/localstack

  volumes: postgres_data, redis_data, localstack_data

Write: backend/.env.example
  # Database
  DATABASE_URL=postgres://moneyflow:devpassword@localhost:5432/moneyflow
  DATABASE_MAX_CONNS=25
  DATABASE_MIN_CONNS=5

  # Redis
  REDIS_URL=redis://:devpassword@localhost:6379/0

  # JWT (RS256)
  JWT_PRIVATE_KEY_PATH=./keys/private.pem
  JWT_PUBLIC_KEY_PATH=./keys/public.pem
  JWT_ACCESS_TOKEN_TTL_MINUTES=15
  JWT_REFRESH_TOKEN_TTL_DAYS=30

  # Server
  PORT=8080
  ENV=development
  LOG_LEVEL=debug

  # AWS (use localstack for local dev)
  AWS_REGION=ap-southeast-1
  AWS_ENDPOINT=http://localhost:4566  # remove in production
  AWS_ACCESS_KEY_ID=test
  AWS_SECRET_ACCESS_KEY=test
  AWS_S3_BUCKET=moneyflow-uploads
  AWS_SQS_NOTIFICATION_QUEUE_URL=http://localhost:4566/000000000000/moneyflow-notifications

  # Apple
  APPLE_TEAM_ID=
  APPLE_CLIENT_ID=id.moneyflow.app
  APPLE_KEY_ID=
  APPLE_KEY_PATH=./keys/apns.p8

  # APNS
  APNS_BUNDLE_ID=id.moneyflow.app
  APNS_PRODUCTION=false

  # Rate Limiting
  RATE_LIMIT_AUTH_PER_MIN=10
  RATE_LIMIT_API_PER_MIN=100

--- SHELL SCRIPTS ---

Write: infra/scripts/migrate.sh
  #!/bin/bash
  # Runs all pending SQL migrations in order
  DATABASE_URL=${DATABASE_URL:-"postgres://moneyflow:devpassword@localhost:5432/moneyflow"}
  MIGRATIONS_DIR="$(dirname "$0")/../../backend/migrations"
  for f in $(ls "$MIGRATIONS_DIR"/*.sql | sort); do
      echo "Running: $f"
      psql "$DATABASE_URL" -f "$f"
  done
  echo "Migrations complete."

Write: infra/scripts/seed.sh
  #!/bin/bash
  # Seeds default data (categories already in migration 009, this handles dev data)
  DATABASE_URL=${DATABASE_URL:-"postgres://moneyflow:devpassword@localhost:5432/moneyflow"}
  echo "Seed complete (default categories seeded via migration 009)"

Write: infra/scripts/rollback.sh
  #!/bin/bash
  # Rolls back last N migrations (manual for now)
  echo "Manual rollback: connect to DB and reverse the last migration manually."
  echo "Automatic rollback not implemented — use point-in-time recovery in production."

Write: infra/scripts/gen-keys.sh
  #!/bin/bash
  # Generate RS256 key pair for JWT
  mkdir -p backend/keys
  openssl genrsa -out backend/keys/private.pem 2048
  openssl rsa -in backend/keys/private.pem -pubout -out backend/keys/public.pem
  echo "Keys generated at backend/keys/"

--- TERRAFORM ---

Write: infra/terraform/variables.tf
  variable "env" { default = "staging" }
  variable "region" { default = "ap-southeast-1" }
  variable "app_name" { default = "moneyflow" }
  variable "db_instance_class" { default = "db.t3.micro" }
  variable "redis_node_type" { default = "cache.t3.micro" }
  variable "ecs_cpu" { default = 512 }
  variable "ecs_memory" { default = 1024 }

Write: infra/terraform/main.tf
  Call all modules:
  module "networking" { source = "./modules/networking", env, region, app_name }
  module "rds" { source = "./modules/rds", vpc_id, subnet_ids, env, app_name, db_instance_class }
  module "elasticache" { source = "./modules/elasticache", vpc_id, subnet_ids, env, app_name }
  module "s3" { source = "./modules/s3", env, app_name }
  module "sqs" { source = "./modules/sqs", env, app_name }
  module "secrets" { source = "./modules/secrets", env, app_name }
  module "ecs" { source = "./modules/ecs", vpc_id, subnet_ids, env, app_name, 
                  db_url, redis_url, ecr_image, ecs_cpu, ecs_memory }

Write: infra/terraform/modules/networking/main.tf
  - VPC: 10.0.0.0/16
  - Public subnets: 10.0.1.0/24, 10.0.2.0/24 (2 AZs)
  - Private subnets: 10.0.11.0/24, 10.0.12.0/24 (for RDS + Redis)
  - Internet Gateway
  - NAT Gateway (1 for staging, 1 per AZ for prod)
  - Route tables
  - Security groups: alb-sg (443 in), ecs-sg (from alb-sg), rds-sg (from ecs-sg), redis-sg (from ecs-sg)

Write: infra/terraform/modules/rds/main.tf
  - aws_db_instance: PostgreSQL 15, Multi-AZ for prod, single for staging
  - aws_db_subnet_group
  - Outputs: db_endpoint, db_port

Write: infra/terraform/modules/elasticache/main.tf
  - aws_elasticache_cluster: Redis 7, single node for staging
  - aws_elasticache_subnet_group
  - Output: redis_endpoint

Write: infra/terraform/modules/s3/main.tf
  - aws_s3_bucket: moneyflow-uploads-{env}
  - Server-side encryption: AES256
  - Block all public access
  - Lifecycle rule: delete objects after 365 days
  - CORS: allow PUT from app domain

Write: infra/terraform/modules/sqs/main.tf
  - aws_sqs_queue: moneyflow-notifications-{env}
  - aws_sqs_queue: moneyflow-notifications-{env}-dlq (dead letter, maxReceiveCount=3)
  - Redrive policy pointing to DLQ

Write: infra/terraform/modules/secrets/main.tf
  - aws_secretsmanager_secret for: jwt-private-key, db-password, apns-key
  - Placeholder values (actual values set manually or via CI)

Write: infra/terraform/modules/ecs/main.tf
  - aws_ecr_repository: moneyflow-api
  - aws_ecs_cluster
  - aws_ecs_task_definition: Fargate, container from ECR image, env vars from Secrets Manager
  - aws_ecs_service: desired_count=1 (staging), rolling deploy
  - aws_lb: Application Load Balancer (HTTPS)
  - aws_lb_target_group
  - aws_lb_listener: 443 → target group (cert from ACM)

Write: infra/terraform/environments/staging/terraform.tfvars
  env = "staging"
  db_instance_class = "db.t3.micro"
  redis_node_type = "cache.t3.micro"
  ecs_cpu = 512
  ecs_memory = 1024

Write: infra/terraform/environments/production/terraform.tfvars
  env = "production"
  db_instance_class = "db.t3.medium"
  redis_node_type = "cache.t3.small"
  ecs_cpu = 1024
  ecs_memory = 2048

--- GITHUB ACTIONS ---

Write: .github/workflows/backend-ci.yml
  name: Backend CI
  on: [pull_request] (paths: backend/**)
  jobs:
    lint:
      runs-on: ubuntu-latest
      steps: checkout, setup-go@v5, golangci-lint-action
    test:
      runs-on: ubuntu-latest
      services:
        postgres: {image: postgres:15, env, ports}
        redis: {image: redis:7, ports}
      steps: checkout, setup-go@v5, go test ./... -race -count=1
    build:
      steps: checkout, setup-go@v5, go build ./cmd/api/...

Write: .github/workflows/backend-deploy.yml
  name: Backend Deploy
  on: push to main
  jobs:
    deploy:
      steps:
        - checkout
        - configure-aws-credentials (OIDC, no stored keys)
        - docker build + push to ECR
        - run db migrations (ECS run-task with migrate command)
        - update ECS service (force new deployment)
        - wait for service stability

Write: .github/workflows/ios-ci.yml
  name: iOS CI
  on: [pull_request] (paths: ios/**)
  jobs:
    lint: swiftlint
    test: xcodebuild test -scheme MoneyFlow -destination 'platform=iOS Simulator,name=iPhone 16'

Write: .github/workflows/ios-testflight.yml
  name: iOS TestFlight
  on: push tags matching v*.*.*
  jobs:
    deploy: fastlane beta (build + upload)

Write: .github/workflows/security-scan.yml
  name: Security Scan
  on: schedule (weekly, Monday 09:00 UTC)
  jobs:
    snyk: snyk test (backend Go deps)
    zap: OWASP ZAP baseline scan against staging API URL

Write: .github/workflows/db-migrate.yml
  name: DB Migrate
  on: workflow_call (called by backend-deploy after image push)
  jobs:
    migrate: run ECS task with migration command
```

---

## Verification Checklist
- [ ] docker-compose starts cleanly: `docker-compose up -d` + `docker-compose ps` all healthy
- [ ] migrate.sh runs all 9 migrations in order
- [ ] gen-keys.sh creates valid RSA key pair
- [ ] Terraform plan runs without errors on staging tfvars
- [ ] ECR + ECS modules present
- [ ] SQS DLQ configured (prevent message loss)
- [ ] S3 bucket has public access blocked
- [ ] GitHub Actions use OIDC for AWS (no stored access keys in secrets)
- [ ] backend-ci.yml uses real PostgreSQL service container (not mocked)
