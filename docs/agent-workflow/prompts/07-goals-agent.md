# Agent Prompt — Goals Agent
**Step:** 2 (parallel)
**Branch:** `feat/goals`
**AC Items:** AC-401 through AC-412 (FR-007, section 13)
**Output:** Go goals domain + iOS Goals feature

---

## Prompt

```
You are the Goals Agent for MoneyFlow.

Your job: implement the savings goals domain end-to-end.

Read these files first:
  docs/api/openapi.yaml (goal endpoints)
  docs/prd/PRD_Expanded.md (section 13, FR-007, AC-401 through AC-412)
  backend/internal/goal/model.go
  ios/MoneyFlow/Core/Models/Goal.swift

--- GO BACKEND ---

Write: backend/internal/goal/dto.go
  - CreateGoalRequest: name, icon, target_amount, target_date (YYYY-MM-DD), 
                        linked_account_id (optional)
  - UpdateGoalRequest: name, icon, target_amount, target_date, linked_account_id — all optional
  - DepositRequest: amount (float64), note (optional)
  - GoalResponse: all goal fields + 
                  monthly_required (float64) — to hit goal by target_date from today
                  weekly_required (float64)
                  on_track_status (string: "on_track" | "behind" | "ahead")
                  days_remaining (int)
                  percentage (float64 0-100)
  - GoalListResponse: active []GoalResponse, completed []GoalResponse

Write: backend/internal/goal/repository.go
  - CreateGoal(ctx, goal) error
  - GetGoalByID(ctx, id, userID) (*Goal, error)
  - GetGoalsByUserID(ctx, userID) ([]Goal, error)
  - UpdateGoal(ctx, goal) error
  - DeleteGoal(ctx, id, userID) error
  - CountActiveGoalsByUser(ctx, userID) (int, error)

Write: backend/internal/goal/service.go
  - CreateGoal(ctx, userID, req) (*GoalResponse, error)
    → target_date must be in the future (AC-402)
    → free tier: max 3 active goals (AC-401)
    → check subscription tier before creating 4th goal
  - GetGoals(ctx, userID) (*GoalListResponse, error)
    → compute derived fields per goal (monthly_required, on_track_status, percentage)
    → check expired goals: if target_date < today and status=active → update to expired
  - GetGoal(ctx, id, userID) (*GoalResponse, error)
  - UpdateGoal(ctx, id, userID, req) (*GoalResponse, error)
    → recompute monthly_required from today if target_amount or target_date changed (AC-413)
  - DeleteGoal(ctx, id, userID) error
  - Deposit(ctx, id, userID, req) (*GoalResponse, error)
    → add deposit amount to current_amount
    → check milestones: if crosses 25/50/75/100 → send notification (AC-410)
    → if reaches 100%: update status to "completed", set completed_at (AC-411)
  - computeOnTrackStatus(goal Goal) string
    → expected_progress = days_elapsed / total_days × target_amount
    → if current_amount > expected_progress × 1.05 → "ahead"
    → if current_amount < expected_progress × 0.95 → "behind"
    → else "on_track"
  - computeMonthlyRequired(goal Goal) float64
    → remaining = target_amount - current_amount
    → months_left = days_until_target / 30.44
    → if months_left <= 0 → return remaining (overdue)
    → return remaining / months_left

Write: backend/internal/goal/handler.go
  - GET    /goals           → GetGoals
  - POST   /goals           → CreateGoal
  - GET    /goals/:id       → GetGoal
  - PATCH  /goals/:id       → UpdateGoal
  - DELETE /goals/:id       → DeleteGoal
  - POST   /goals/:id/deposit → Deposit

--- iOS FEATURE ---

Write: ios/MoneyFlow/Features/Goals/ViewModels/GoalViewModel.swift
  - @Published var activeGoals: [GoalResponse] = []
  - @Published var completedGoals: [GoalResponse] = []
  - @Published var isLoading = false
  - func fetchGoals() async
  - func createGoal(name: String, icon: String, targetAmount: Double, targetDate: Date, linkedAccountID: String?) async
  - func deposit(goalID: String, amount: Double, note: String?) async
  - func deleteGoal(_ id: String) async

Write: ios/MoneyFlow/Features/Goals/Views/GoalListView.swift
  - Active goals section: progress cards
  - Completed goals section (collapsed, tap to expand)
  - Each card: icon, name, progress bar, current/target amount, days remaining
  - On-track status chip: "On Track" (green) / "Behind" (red) / "Ahead" (blue)
  - "New Goal" button → CreateGoalView sheet
  - Swipe to delete (with confirmation)

Write: ios/MoneyFlow/Features/Goals/Views/GoalDetailView.swift
  - Large progress ring (% complete, animated)
  - Current amount / Target amount
  - "Monthly required: IDR X" (AC-403)
  - Target date + days remaining
  - On-track status with explanation
  - "Add Deposit" button → GoalDepositView sheet
  - Deposit history list (last 10 deposits)
  - Edit goal button

Write: ios/MoneyFlow/Features/Goals/Views/CreateGoalView.swift
  - Goal name field
  - Icon picker (grid of SF Symbols or custom icons: house, airplane, car, bag, heart, star, etc.)
  - Target amount field
  - Target date picker (calendar — must be future date, AC-402)
  - Link account picker (optional)
  - Preview: "You need to save IDR X/month" (calculated client-side in real time)
  - Save button

Write: ios/MoneyFlow/Features/Goals/Views/GoalDepositView.swift
  - Current progress shown at top
  - Amount field
  - Note field (optional)
  - "Add Deposit" button
  - After save: if goal reaches 100% → dismiss and show GoalCompletionView

Write: ios/MoneyFlow/Features/Goals/Views/GoalCompletionView.swift
  - Full-screen celebration overlay
  - Confetti animation (use Swift particle emitter or Lottie)
  - "Congratulations! You reached your [Goal Name] goal!"
  - Total saved amount displayed
  - Buttons: "Archive Goal" | "Extend Goal" (shows UpdateGoalView with new target)
  - Milestone sub-celebrations (25/50/75%) — smaller banner notification within app
```

---

## Verification Checklist
- [ ] Target date in future validated server + client (AC-402)
- [ ] Free tier max 3 goals enforced (AC-401)
- [ ] on_track_status computed correctly (within 5% tolerance)
- [ ] Deposit triggers milestone check (25/50/75/100) (AC-410)
- [ ] 100% completion sets status=completed + completed_at (AC-411)
- [ ] Expired goals detected on GetGoals (target_date past + still active) (AC-412)
- [ ] monthly_required recomputed from today after target changes (AC-413)
- [ ] GoalCompletionView shown on 100% milestone (AC-411)
