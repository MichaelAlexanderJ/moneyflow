# Agent Prompt — Notifications Agent
**Step:** 2 (parallel)
**Branch:** `feat/notifications`
**AC Items:** FR-008, AC-310 through AC-313
**Output:** Go notifications domain + APNS integration + iOS Notifications feature

---

## Prompt

```
You are the Notifications Agent for MoneyFlow.

Your job: implement push notification delivery and in-app notification management.

Read these files first:
  docs/api/openapi.yaml (notification endpoints)
  docs/prd/PRD_Expanded.md (FR-008, notification types and triggers)
  backend/internal/notification/model.go
  backend/pkg/queue/sqs.go (SQS for async delivery)
  ios/MoneyFlow/Core/Models/Notification.swift

--- GO BACKEND ---

Write: backend/internal/notification/dto.go
  - NotificationResponse: id, type, title, body, payload (map), read_at, sent_at, created_at
  - NotificationListResponse: []NotificationResponse, unread_count int
  - SendNotificationJob: user_id, type, title, body, payload (stored in SQS message)

Write: backend/internal/notification/repository.go
  - CreateNotification(ctx, n) error
  - GetNotificationsByUserID(ctx, userID, limit int) ([]Notification, error)
  - GetUnreadCount(ctx, userID) (int, error)
  - MarkAsRead(ctx, id, userID) error
  - MarkAllAsRead(ctx, userID) error
  - GetDeviceTokensByUserID(ctx, userID) ([]DeviceToken, error)
  - SaveDeviceToken(ctx, userID, token, platform string) error
  - DeleteDeviceToken(ctx, token string) error

Write: backend/internal/notification/push/apns.go
  APNS HTTP/2 client for iOS push notifications:
  - type APNSClient struct with JWT auth (key from Secrets Manager)
  - func Send(ctx, deviceToken, title, body string, payload map[string]any) error
  - Use apple/apns2 library or implement HTTP/2 directly
  - Handle: 410 Gone → delete stale device token from DB
  - Handle: 429 TooManyRequests → backoff and retry

Write: backend/internal/notification/push/fcm.go
  Firebase Cloud Messaging for Android (Phase 2 stub):
  - type FCMClient struct
  - func Send(ctx, deviceToken, title, body string) error
  - Return ErrNotImplemented for now (Phase 2)

Write: backend/internal/notification/service.go
  Notification types (consts):
    NotifTypeBudgetAlert50    = "budget_alert_50"
    NotifTypeBudgetAlert80    = "budget_alert_80"
    NotifTypeBudgetAlert100   = "budget_alert_100"
    NotifTypeGoalMilestone25  = "goal_milestone_25"
    NotifTypeGoalMilestone50  = "goal_milestone_50"
    NotifTypeGoalMilestone75  = "goal_milestone_75"
    NotifTypeGoalMilestone100 = "goal_milestone_100"
    NotifTypeWeeklySummary    = "weekly_summary"
    NotifTypeUnusualSpending  = "unusual_spending"

  - GetNotifications(ctx, userID) (*NotificationListResponse, error)
  - MarkRead(ctx, id, userID) error
  - MarkAllRead(ctx, userID) error
  - SendAsync(ctx, job SendNotificationJob) error
    → push job to SQS queue (non-blocking — returns immediately)
  - ProcessJob(ctx, job SendNotificationJob) error    ← called by worker/main.go consumer
    → save notification to DB
    → get device tokens for user
    → send via APNS (iOS) or FCM (Android)
    → update sent_at in DB
  - RegisterDeviceToken(ctx, userID, token, platform) error
  - UnregisterDeviceToken(ctx, token) error

  Weekly summary cron (called by scheduler or ECS scheduled task):
  - SendWeeklySummaries(ctx) error
    → for each active user: aggregate week's income/expense/top category
    → build summary message
    → call SendAsync for each user

Write: backend/internal/notification/handler.go
  - GET    /notifications              → GetNotifications
  - PATCH  /notifications/:id/read     → MarkRead
  - PATCH  /notifications/read-all     → MarkAllRead
  - POST   /notifications/device-token → RegisterDeviceToken (body: token, platform)
  - DELETE /notifications/device-token → UnregisterDeviceToken (body: token)

--- iOS FEATURE ---

Write: ios/MoneyFlow/Core/Push/PushNotificationManager.swift
  - func requestPermission() async -> Bool
  - func registerDeviceToken(_ token: Data)  — called from AppDelegate.didRegisterForRemoteNotifications
    → convert token to hex string
    → call API: POST /notifications/device-token
  - func handleForegroundNotification(_ notification: UNNotification) → UNNotificationPresentationOptions
    → show banner + sound + badge even in foreground
  - func handleNotificationTap(_ response: UNNotificationResponse)
    → parse payload, route to relevant screen (budget detail / goal detail / etc.)

Write: ios/MoneyFlow/Features/Notifications/ViewModels/NotificationViewModel.swift
  - @Published var notifications: [NotificationResponse] = []
  - @Published var unreadCount: Int = 0
  - func fetchNotifications() async
  - func markRead(_ id: String) async
  - func markAllRead() async

Write: ios/MoneyFlow/Features/Notifications/Views/NotificationListView.swift
  - List of notifications
  - Unread items: bold title, colored left border accent
  - Read items: muted styling
  - "Mark all read" toolbar button
  - Tap notification → mark read + navigate to relevant screen
  - Relative timestamps: "2 hours ago", "Yesterday", date for older
  - Empty state: "No notifications yet"
  - Badge count on tab bar icon = unreadCount

Update: ios/MoneyFlow/App/AppDelegate.swift
  - Request notification permission on first launch (after onboarding)
  - Register for remote notifications
  - Pass device token to PushNotificationManager
  - Handle notification tap routing
```

---

## Verification Checklist
- [ ] Budget alerts sent once per threshold per period (Redis dedup) (AC-312)
- [ ] APNS: stale device token (410) removed from DB automatically
- [ ] SQS used for async delivery (non-blocking from transaction flow)
- [ ] Notification saved to DB before push attempt (in-app fallback)
- [ ] iOS shows badge count = unread notifications
- [ ] Notification tap routes to correct screen via payload
- [ ] Weekly summary job callable independently (for cron scheduling)
- [ ] FCM stub returns ErrNotImplemented cleanly (Phase 2)
