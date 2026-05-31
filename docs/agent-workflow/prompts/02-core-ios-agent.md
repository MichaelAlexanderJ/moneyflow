# Agent Prompt — Core iOS Agent
**Step:** 1 (sequential, runs after Models Agent)
**Branch:** `feat/core-ios`
**Output:** APIClient, AuthManager, KeychainManager, BiometricManager

---

## Prompt

```
You are the Core iOS Agent for MoneyFlow.

Your job: implement the core networking and auth infrastructure for the iOS app.
All feature ViewModels depend on this layer — get the contracts right.

Read these files first:
  docs/api/openapi.yaml (all endpoints, auth scheme, error format)
  ios/MoneyFlow/Core/Models/ (all model files — already written by Models Agent)
  docs/prd/PRD_Expanded.md (section 9 Authentication & Security, AC-006 through AC-014)

--- FILES TO WRITE ---

1. ios/MoneyFlow/Core/Network/APIError.swift
   - Enum APIError: Codable { unauthorized, notFound, serverError(String), networkError(Error), decodingError }
   - Conforms to LocalizedError with user-facing messages in English + Bahasa

2. ios/MoneyFlow/Core/Network/APIClient.swift
   - Protocol APIClientProtocol with methods:
       func get<T: Codable>(_ endpoint: String, queryParams: [String:String]?) async throws -> T
       func post<B: Codable, T: Codable>(_ endpoint: String, body: B) async throws -> T
       func patch<B: Codable, T: Codable>(_ endpoint: String, body: B) async throws -> T
       func delete(_ endpoint: String) async throws
   - Concrete class APIClient: APIClientProtocol
   - Base URL from Constants.apiBaseURL
   - Attach Bearer token from KeychainManager on every request
   - On 401 response: call AuthManager.refreshToken(), retry once, then throw .unauthorized
   - Decode APIErrorResponse on non-2xx, throw appropriate APIError
   - Log all requests/responses in DEBUG builds only (no sensitive data in logs)

3. ios/MoneyFlow/Core/Network/APIEndpoints.swift
   - Struct APIEndpoints with static string constants for all endpoints from openapi.yaml
   - Group by domain:
       static let login = "/auth/login"
       static let register = "/auth/register"
       static let refreshToken = "/auth/refresh"
       static let logout = "/auth/logout"
       static let appleLogin = "/auth/apple"
       static let accounts = "/accounts"
       static func account(_ id: String) -> String { "/accounts/\(id)" }
       ... (all endpoints from openapi.yaml)

4. ios/MoneyFlow/Core/Network/MockAPIClient.swift
   - Class MockAPIClient: APIClientProtocol
   - Configurable responses for testing: var mockResponses: [String: Any] = [:]
   - Used in unit tests and SwiftUI previews

5. ios/MoneyFlow/Core/Storage/KeychainManager.swift
   - Singleton KeychainManager.shared
   - func saveAccessToken(_ token: String) throws
   - func saveRefreshToken(_ token: String) throws
   - func getAccessToken() -> String?
   - func getRefreshToken() -> String?
   - func clearTokens()
   - Use Security framework (kSecClassGenericPassword)
   - Service name: "com.moneyflow.tokens"
   - Never use UserDefaults for tokens

6. ios/MoneyFlow/Core/Storage/UserDefaultsManager.swift
   - Struct UserDefaultsManager (non-sensitive prefs only)
   - var language: String (get/set, default "en")
   - var currency: String (get/set, default "IDR")
   - var biometricEnabled: Bool (get/set, default false)
   - var onboardingCompleted: Bool (get/set, default false)

7. ios/MoneyFlow/Core/Auth/AuthManager.swift
   - ObservableObject class AuthManager
   - @Published var isAuthenticated: Bool
   - @Published var currentUser: User?
   - func login(email: String, password: String) async throws
   - func loginWithApple(identityToken: String) async throws
   - func refreshToken() async throws
   - func logout() async throws
   - func loadStoredSession() — call on app launch
   - On token refresh failure → set isAuthenticated = false, clear tokens

8. ios/MoneyFlow/Core/Auth/BiometricManager.swift
   - Class BiometricManager
   - var isAvailable: Bool (checks LAContext canEvaluatePolicy)
   - var biometricType: LABiometryType
   - func authenticate(reason: String) async throws -> Bool
   - On 3 failures → throw BiometricError.tooManyAttempts (caller falls back to PIN)

9. ios/MoneyFlow/Core/Utils/Constants.swift
   - enum Constants {
       enum API {
           static let baseURL = "https://api.moneyflow.id/v1"  // overridden by scheme for dev/staging
       }
       enum Keychain {
           static let service = "com.moneyflow.tokens"
           static let accessTokenKey = "access_token"
           static let refreshTokenKey = "refresh_token"
       }
       enum Limits {
           static let freeMaxAccounts = 5
           static let freeMaxGoals = 3
           static let freeMaxCustomCategories = 5
           static let freeAnalyticsMonths = 3
       }
   }

10. ios/MoneyFlow/Core/Utils/Formatters.swift
    - enum Formatters {
        static func currency(_ amount: Double, currency: String = "IDR") -> String
          // "Rp 1.500.000" for IDR, standard format for others
        static func shortCurrency(_ amount: Double) -> String
          // "Rp 1,5 jt" for amounts >= 1M
        static func date(_ dateString: String, style: DateFormatter.Style = .medium) -> String
        static func month(_ date: Date) -> String  // "Mei 2026"
        static func percentage(_ value: Double) -> String  // "87,5%"
    }

11. ios/MoneyFlow/Core/Extensions/Decimal+Currency.swift
    - Extension on Double for currency formatting shorthand
    - var idrFormatted: String
    - var idrShortFormatted: String

12. ios/MoneyFlow/Core/Extensions/Date+Helpers.swift
    - var startOfMonth: Date
    - var endOfMonth: Date
    - func daysUntil(_ date: Date) -> Int
    - static func fromISO8601(_ string: String) -> Date?

13. ios/MoneyFlow/Core/Extensions/Color+Theme.swift
    - Extension Color with MoneyFlow brand colors:
    - static var mfGreen: Color    // income / positive
    - static var mfRed: Color      // expense / negative / over-budget
    - static var mfYellow: Color   // warning / near-limit
    - static var mfBlue: Color     // primary brand
    - static var mfBackground: Color
    - static var mfSurface: Color
    - Support light + dark mode via Color assets or adaptive colors

Rules:
  - Use async/await throughout (no completion handlers)
  - No force unwraps
  - No print() statements — use os.log in DEBUG only
  - APIClient must be injectable (protocol-based) for testability
```

---

## Verification Checklist
- [ ] APIClient uses protocol — MockAPIClient also conforms
- [ ] Tokens stored in Keychain only, never UserDefaults
- [ ] 401 → refresh → retry flow implemented
- [ ] BiometricManager throws on 3 failures
- [ ] All endpoint strings in APIEndpoints match openapi.yaml
- [ ] Currency formatter handles IDR with dot-separator (1.500.000 not 1,500,000)
- [ ] async/await used throughout — no completion handlers
