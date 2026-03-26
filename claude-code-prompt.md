# Build Prompt: CommitFit — Exercise Commitment Device Web App

## Overview

Build a fully functional web application called **CommitFit** (working name — use this throughout). CommitFit is an exercise commitment device: users deposit money, set exercise goals, and earn their money back proportionally based on how much of their goal they achieve. The app's **primary mission is to get people to exercise more**, and every design and UX decision should serve that goal.

The app should be fully usable in a local browser environment when you're done, with the sole exception of real payment processing (use placeholder/mock payment flows for now). Authentication, Strava integration, goal tracking, and the full user dashboard must all work without further modification.

---

## Tech Stack

- **Frontend**: React (Vite), Tailwind CSS
- **Backend**: Node.js with Express
- **Database**: SQLite (via better-sqlite3 or similar — keep it simple and local)
- **Auth**: Google OAuth 2.0 ("Sign in with Google") AND traditional email/password registration. Use Passport.js or a similar library. Sessions should persist via cookies or JWTs.
- **Strava Integration**: Full OAuth2 integration with the Strava API (must work out of the box once the user provides Strava API credentials in a `.env` file)
- **MapMyRun Integration**: Stub this out with a clear integration interface. MapMyRun's API access is more restricted, so build the data model and UI to support it, but the actual OAuth flow can be a placeholder that displays "MapMyRun integration coming soon." The important thing is that the architecture supports adding it later without restructuring.

---

## Environment Variables

The app should read from a `.env` file. Include a `.env.example` with clearly labeled placeholders:

```
# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Strava OAuth
STRAVA_CLIENT_ID=your_strava_client_id
STRAVA_CLIENT_SECRET=your_strava_client_secret

# Session
SESSION_SECRET=any_random_string_here

# App
APP_URL=http://localhost:3000
```

Include clear instructions in a README for how to set up Google OAuth credentials (Google Cloud Console) and Strava API credentials (Strava developer settings), including what redirect URIs to configure.

---

## Core Features

### 1. User Registration & Authentication

- **Google OAuth**: "Sign in with Google" button on the landing/login page.
- **Email/Password**: Traditional signup form (email, password, confirm password). Hash passwords with bcrypt.
- After first login, prompt the user to complete their profile (display name, timezone).
- Protect all app routes behind authentication middleware.

### 2. Goal Setup (Commitment Creation)

After logging in, users create a **commitment**. The commitment setup flow should walk them through these choices:

#### a. Goal Metric
The user chooses ONE of:
- **Minutes per week** (e.g., "I will exercise at least 150 minutes this week")
- **Minutes per day** (e.g., "I will exercise at least 30 minutes per day")
- **Days per week** (e.g., "I will exercise at least 4 days this week")

For "days per week," a day counts as exercised if the user logs at least 1 activity of any duration on that day.

#### b. Goal Amount
A numeric input for the target (e.g., 150 minutes, 30 minutes, 4 days).

#### c. Commitment Amount (Money)
How much money the user wants to commit per period. For now, since payments aren't real, just store this as a dollar amount. The UI should show a text input with a dollar sign. Include a note in the UI: "Payment processing coming soon — for now, this tracks your commitment."

#### d. Commitment Period
How long each commitment cycle lasts:
- **Weekly** (default, resets every Monday)
- **Monthly** (resets on the 1st of each month)

#### e. Auto-Escalation (Optional)
A toggle: "Automatically increase my goal over time?"
If enabled, the user sets:
- **Increment amount**: How much to increase the goal by (e.g., +5 minutes, +1 day)
- **Increment frequency**: How often (every week, every 2 weeks, every month)

The escalation happens automatically at the start of the relevant period. The user can **opt out** of the next scheduled increase from their dashboard at any time (a simple "Skip next increase" button). If they skip, the goal stays flat for that period and the next auto-increase is scheduled for the following increment period. They can also turn off auto-escalation entirely.

Display the escalation schedule clearly: "Your goal will increase from 150 min/week to 155 min/week starting next Monday. [Skip this increase] [Turn off auto-escalation]"

### 3. Payback Structure

This is the core incentive mechanism. Implement it exactly as follows:

- **Minimum threshold**: 33% of goal. Below this, the user gets $0 back.
- **Between 33% and 100%**: Linear payback. The user gets back a percentage of their committed money equal to the percentage of their goal they achieved. Specifically: `payback = commitment * (attainment_pct)` where `attainment_pct` is capped at 1.0.
  - Example: Goal is 150 minutes. User does 90 minutes (60%). They get back 60% of their committed money.
  - Example: Goal is 150 minutes. User does 40 minutes (26.7%). Below the 33% threshold. They get $0.
- **At or above 100%**: The user gets 100% of their money back. No bonus — the max payback is exactly what they committed.

Display the payback structure clearly in the goal setup flow and on the dashboard. Include a small visual (a simple chart or progress bar) showing: "You've done X of Y. If the period ended now, you'd get back $Z of your $W commitment."

### 4. Activity Tracking

Activities can come from three sources:

#### a. Strava Integration (Primary)
- Full Strava OAuth2 flow. After authenticating, the app should:
  - Fetch the user's recent activities on login / dashboard load.
  - Register a **Strava webhook** (subscription) to receive new activities in real time. If webhook setup is too complex for local dev, fall back to polling: fetch new activities every time the user visits their dashboard, and also provide a "Sync now" button.
  - Store activities in the local database: activity ID (from Strava), type, duration (moving_time), date, distance, name.
  - De-duplicate activities by Strava activity ID.
- Display connected status on the dashboard: "Connected to Strava ✓" with a disconnect option.

#### b. MapMyRun (Stubbed)
- Show a "Connect MapMyRun" button on the integrations page.
- When clicked, display a message: "MapMyRun integration is coming soon. For now, you can log activities manually or connect Strava."
- Build the database schema and activity ingestion pipeline so that adding MapMyRun later is just a matter of implementing the OAuth flow and API calls — no schema changes needed.

#### c. Manual Entry
- Users can manually log an activity: date, duration (minutes), type (dropdown: running, cycling, swimming, walking, gym/weights, yoga, other), optional notes.
- Manual entries are clearly labeled as manual in the activity feed.

### 5. Dashboard

The main dashboard is the heart of the app. It should show:

#### a. Current Period Summary
- **Progress toward goal**: A prominent, visually clear progress indicator (progress bar, ring chart, or similar). Show: "X of Y minutes this week" or "X of Y days this week."
- **Projected payback**: "If the period ended now, you'd get back $Z of $W" — update this in real time as activities are logged.
- **Days remaining in period**.
- **Payback structure reminder**: A small visual showing the 33% threshold and the linear payback curve. Highlight where the user currently sits on it.

#### b. Activity Feed
- A chronological list of activities in the current period (and a way to view past periods).
- Each activity shows: source (Strava icon, manual icon), type, duration, date.
- Activities from Strava should show the activity name from Strava.

#### c. Auto-Escalation Status
- If enabled: "Your goal will increase to [X] on [date]. [Skip next increase] [Turn off]"
- If disabled: "Auto-escalation is off. [Turn on]"

#### d. Commitment History
- A table or card view of past commitment periods: goal, attainment, payback earned, payback forfeited.
- Simple summary stats: total periods completed, success rate (% of periods at 100%), total money "earned back," total forfeited.

#### e. Integrations Panel
- Show connected services (Strava: connected/disconnected, MapMyRun: coming soon).
- "Sync now" button for Strava.

### 6. Notifications / Encouragement (Simple)

Don't build a full notification system, but do include:
- On the dashboard, if the user is behind pace (e.g., it's Wednesday and they're below 43% of their weekly goal), show an encouraging but honest message: "You're a bit behind pace this week. You have [X] days left to hit your goal."
- If the user is on pace or ahead, show positive reinforcement: "You're on track! Keep it up."
- If the user is below the 33% threshold with limited time remaining, be direct: "You're currently below the 33% minimum threshold. Any exercise you do now will count if you can get above [X] minutes."

---

## UI/UX Design Direction

This app needs to feel **motivating, clean, and trustworthy** — not gamified or gimmicky. Think of the aesthetic of a well-designed fintech app (like Wealthfront or Betterment) crossed with a fitness tracker (like Strava's clean activity feed). 

Specific guidance:
- Use a color palette grounded in deep teals/greens (evoking health, money, and growth) with clean whites and a warm accent color (amber or gold) for positive reinforcement moments (hitting goals, progress milestones).
- Typography should be clean and modern but not generic. Use a distinctive sans-serif for headings and a highly legible body font.
- The progress indicators should be the visual centerpiece of the dashboard. Make the current-period progress bar/ring prominent and satisfying to watch fill up.
- The payback projection ("you'd get back $X") should be visually prominent and update dynamically.
- Use subtle, tasteful animations — progress bar fills, number transitions when payback amounts update, gentle transitions between states.
- Mobile-responsive. The primary use case may be someone checking the app on their phone after a workout.

---

## Database Schema (Guidance)

At minimum, you'll need these tables:

- **users**: id, email, password_hash (nullable for Google OAuth users), google_id (nullable), display_name, timezone, created_at
- **commitments**: id, user_id, goal_metric (enum: minutes_per_week, minutes_per_day, days_per_week), goal_amount, commitment_dollars, period_type (weekly/monthly), auto_escalation_enabled, escalation_increment, escalation_frequency, current_goal_amount (tracks escalated value), is_active, created_at
- **commitment_periods**: id, commitment_id, start_date, end_date, goal_amount (snapshot of goal for this period), attainment_value, attainment_pct, payback_amount, status (active/completed/failed)
- **activities**: id, user_id, source (strava/mapmyrun/manual), external_id (nullable, for dedup), activity_type, duration_minutes, activity_date, name, distance, notes, created_at
- **connected_services**: id, user_id, service_name (strava/mapmyrun), access_token, refresh_token, token_expires_at, athlete_id, connected_at

---

## Key Technical Requirements

1. **Strava must work end-to-end.** After setting up Strava API credentials in `.env` and running the app, a user should be able to click "Connect Strava," complete the OAuth flow, and see their recent activities appear in the app. This is non-negotiable.

2. **Activity-to-goal calculation must be correct.** When activities are synced or logged, the app must correctly calculate progress toward the current period's goal, correctly compute the payback amount, and correctly handle the 33% threshold.

3. **Auto-escalation must work automatically.** When a new commitment period starts and auto-escalation is enabled, the goal amount should increase by the configured increment. The user should see the new goal reflected on their dashboard without doing anything. Implement this via a check that runs when the dashboard loads or when a new period is detected.

4. **Period transitions must be handled.** When a commitment period ends (e.g., Monday rolls around for a weekly commitment), the app should finalize the previous period's results (calculate final attainment and payback), create a new period with the (possibly escalated) goal, and show the results of the prior period in the history.

5. **The app must run with a single command** (or at most `npm install` followed by `npm run dev` or similar). Include clear setup instructions in the README.

---

## README

Write a comprehensive README.md that includes:
- Project description (1-2 paragraphs explaining what CommitFit is)
- Prerequisites (Node.js version, etc.)
- Setup instructions (step-by-step):
  - How to get Google OAuth credentials (with links to Google Cloud Console, what redirect URI to set)
  - How to get Strava API credentials (with links to Strava developer portal, what redirect URI and webhook URL to set)
  - How to configure the `.env` file
  - How to install dependencies and start the app
- A brief explanation of the payback structure

---

## What NOT to Build

- **Real payment processing.** No Stripe, no PayPal. Just track dollar amounts in the database. The UI should make it clear that payment processing is coming later.
- **Social features.** No friends, no leaderboards, no group challenges (for now).
- **Push notifications or email.** Dashboard-only messaging for now.
- **Admin panel.** Not needed yet.
