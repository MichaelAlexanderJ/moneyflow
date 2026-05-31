# Agent Prompt — Auth Agent
**Step:** 2 (parallel)
**Branch:** `feat/auth`
**AC Items:** AC-001 through AC-014
**Output:** Go auth domain + iOS Auth feature

---

## Prompt

```
You are the Auth Agent for MoneyFlow.

Your job: implement the authentication domain end-to-end — Go backend + iOS feature.

Read these files first:
  docs/api/openapi.yaml (auth endpoints: POST /auth/register, /auth/login, /auth/refresh, DELETE /auth/logout, POST /auth/apple)
  docs/prd/PRD_Expanded.md (section 9 Authentication & Security, AC-001 through AC-014)
  backend/internal/auth/model.go (already written by Models Agent)
  backend/pkg/jwt/jwt.go (already written — use this for token operations)
  backend/pkg/database/database.go (already written — use this for DB pool)
  ios/MoneyFlow/Core/Auth/AuthManager.swift (already written — your Views wire to this)
  ios/MoneyFlow/Core/Models/User.swift (already written)

--- GO BACKEND ---

Write: backend/internal/auth/dto.go
  Request/response structs for each endpoint:
  - RegisterRequest: email, password, name
  - LoginRequest: email, password
  - AppleLoginRequest: identity_token, name (optional)
  - RefreshRequest: refresh_token
  - AuthResponse: access_token, refresh_token, expires_in, user (User model)

Write: backend/internal/auth/repository.go
  Interface AuthRepository + PostgreSQL implementation:
  - CreateUser(ctx, user) error
  - GetUserByEmail(ctx, email) (*User, error)
  - GetUserByAppleID(ctx, appleID) (*User, error)
  - GetUserByID(ctx, id) (*User, error)
  - SaveRefreshToken(ctx, userID, token, expiresAt) error
  - DeleteRefreshToken(ctx, token) error
  - GetRefreshToken(ctx, token) (*RefreshTokenRecord, error)
  - DeleteAllUserTokens(ctx, userID) error

Write: backend/internal/auth/service.go
  Interface AuthService + implementation:
  - Register(ctx, req RegisterRequest) (*AuthResponse, error)
    → validate email format, password strength (min 8 chars, 1 upper, 1 number, 1 special)
    → check duplicate email → return CONFLICT error if exists (AC-005)
    → hash password bcrypt cost 12
    → create user, issue tokens
  - Login(ctx, req LoginRequest) (*AuthResponse, error)
    → find user by email, compare bcrypt hash
    → issue access token (15min expiry) + refresh token (30 days expiry) (AC-010, AC-011)
  - AppleLogin(ctx, req AppleLoginRequest) (*AuthResponse, error)
    → validate Apple identity token (verify issuer, audience, expiry)
    → upsert user (create if new, login if existing) (AC-002)
  - RefreshToken(ctx, token string) (*AuthResponse, error)
    → validate refresh token exists in DB and not expired
    → rotate: delete old token, issue new pair
  - Logout(ctx, token string) error
    → delete refresh token from DB (AC-013)
  - ValidateAccessToken(ctx, tokenString string) (*Claims, error)
    → verify JWT RS256 signature, expiry

Write: backend/internal/auth/handler.go
  HTTP handlers for all 5 endpoints:
  - Rate limit auth endpoints: 10 req/min per IP (use Redis, pkg/cache)
  - POST /auth/register → service.Register → 201 Created
  - POST /auth/login → service.Login → 200 OK
  - POST /auth/apple → service.AppleLogin → 200 OK
  - POST /auth/refresh → service.RefreshToken → 200 OK
  - DELETE /auth/logout (requires auth middleware) → service.Logout → 204 No Content
  - All errors use standard error response format: {"error": {"code": "...", "message": "..."}}

Write: backend/internal/auth/middleware.go
  func AuthMiddleware(authService AuthService) func(http.Handler) http.Handler
  - Extract Bearer token from Authorization header
  - Validate via service.ValidateAccessToken
  - Inject userID into request context
  - Return 401 with UNAUTHORIZED error if invalid/missing

--- iOS FEATURE ---

Write: ios/MoneyFlow/Features/Auth/Views/LoginView.swift
  - Email + password text fields
  - "Sign In" button → calls AuthViewModel.login()
  - "Sign in with Apple" button → calls AuthViewModel.loginWithApple()
  - Link to RegisterView
  - Error alert on failure
  - Loading state (disable form while in flight)

Write: ios/MoneyFlow/Features/Auth/Views/RegisterView.swift
  - Name, email, password, confirm password fields
  - Client-side validation before submit:
    → email format
    → password min 8 chars, 1 uppercase, 1 number, 1 special char (AC-001)
    → passwords match
  - "Create Account" button → calls AuthViewModel.register()
  - Error alert on failure

Write: ios/MoneyFlow/Features/Auth/Views/BiometricPromptView.swift
  - Shown on app foreground after 5min background (AC-012)
  - Face ID / Touch ID prompt with app logo
  - "Use Passcode" fallback button
  - 3 failed attempts → show password field (AC-007)

Write: ios/MoneyFlow/Features/Auth/ViewModels/AuthViewModel.swift
  ObservableObject AuthViewModel:
  - @Published var isLoading: Bool
  - @Published var errorMessage: String?
  - Dependencies: AuthManager (injected)
  - func login(email: String, password: String) async
  - func loginWithApple() async  — uses ASAuthorizationAppleIDProvider
  - func register(name: String, email: String, password: String) async

Write: ios/MoneyFlow/Features/Auth/Models/AuthToken.swift
  struct AuthToken: Codable {
      let accessToken: String
      let refreshToken: String
      let expiresIn: Int
      let user: User
      enum CodingKeys: String, CodingKey {
          case accessToken = "access_token"
          case refreshToken = "refresh_token"
          case expiresIn = "expires_in"
          case user
      }
  }

Rules:
  - Apple Sign-In: use AuthenticationServices framework
  - Never log tokens or passwords
  - Password field uses .textContentType(.password) and .isSecure(true)
  - Session expiry (AC-012): app backgrounded >5min → show BiometricPromptView on foreground
  - Max 3 devices rule (AC-014) enforced server-side only, iOS shows "Session ended on another device" alert
```

---

## AC Coverage Map
| AC | Where Implemented |
|---|---|
| AC-001 | RegisterView client validation + service.Register server validation |
| AC-002 | service.AppleLogin Apple token validation |
| AC-003 | service.Register → send verification email (SQS job) |
| AC-004 | Cron job (infra) — not in this agent's scope |
| AC-005 | service.Register returns CONFLICT on duplicate email |
| AC-006 | BiometricManager.authenticate() called on app open |
| AC-007 | BiometricPromptView: 3 fails → PIN fallback |
| AC-008 | SecuritySettingsView (Settings Agent scope) |
| AC-009 | iOS system handles biometric re-enrollment detection |
| AC-010 | service.Login: access token 15min expiry |
| AC-011 | service.Login: refresh token 30 days expiry |
| AC-012 | AppDelegate/SceneDelegate: background timer → BiometricPromptView |
| AC-013 | service.Logout deletes refresh token from DB |
| AC-014 | service.Login: delete oldest session if >3 active |

## Verification Checklist
- [ ] Rate limiting on auth endpoints uses Redis
- [ ] bcrypt cost = 12 (not less)
- [ ] JWT uses RS256 (not HS256)
- [ ] Refresh token stored in DB (not just JWT)
- [ ] Apple identity token validated (not just decoded)
- [ ] iOS never stores token in UserDefaults
- [ ] BiometricPromptView shown after 5min background
- [ ] Register validates password strength client + server side
