# Product Requirements Document (PRD)
## Personal Finance Management System (PFMS)

| Field | Detail |
|---|---|
| Document version | 1.0 |
| Status | Draft for review |
| Date | 16 December 2026 |
| Product type | Mobile and web application |

---

## 1. Overview

### 1.1 Problem Statement
Many individuals and small business owners struggle to manage their income and expenses. They often spend more than they earn because they do not keep proper financial records or follow a budget. Without visibility into where money goes, they cannot plan, save, or react early when spending gets out of control.

### 1.2 Product Vision
A simple, fast, and trustworthy app that makes it effortless to record money coming in and going out, plan a budget, and get timely guidance so users spend within their means and build savings.

### 1.3 Goals
1. Make recording a transaction take under 15 seconds.
2. Give users a clear picture of income, spending, and balance at any time.
3. Help users stay within budget through proactive alerts.
4. Help users save toward specific goals.

### 1.4 Non-Goals (Out of Scope for v1)
- Direct bank account linking or automatic transaction import
- Investment tracking and trading
- Loan origination or payments processing
- Multi-user accounting, payroll, invoicing, or tax filing for businesses
- Multi-currency conversion with live exchange rates

---

## 2. Target Users

| Persona | Description | Key Needs |
|---|---|---|
| **Individual earner** | Salaried employee, student, or freelancer with irregular or regular income | Track daily spending, stick to a monthly budget, save for goals |
| **Small business owner** | Shop owner, trader, or service provider who mixes personal and business money | Separate and track business income and expenses, see monthly profit/loss trend |
| **Household manager** | Person managing family expenses | Categorise household spending, control recurring costs |

### Example User Stories
- As a user, I want to log an expense quickly so that I do not forget it.
- As a user, I want to set a monthly budget per category so that I know my spending limits.
- As a user, I want an alert when I am close to or over budget so that I can adjust.
- As a user, I want weekly and monthly reports so that I understand my habits.
- As a user, I want to set a savings goal and track progress so that I stay motivated.
- As a small business owner, I want to tag transactions as business or personal so that my records stay clean.

---

## 3. Features and Functional Requirements

Priority key: **P0** = must have for launch, **P1** = should have, **P2** = nice to have.

### 3.1 Account and Onboarding (P0)
| ID | Requirement |
|---|---|
| FR-1.1 | Users can register and log in with email and password. |
| FR-1.2 | Users can reset a forgotten password via email. |
| FR-1.3 | Users choose a default currency and the first day of their budget month during onboarding. |
| FR-1.4 | Users can optionally enable app lock (PIN or biometrics) on mobile. |
| FR-1.5 | Users can delete their account and all associated data. |

### 3.2 Income and Expense Recording (P0)
| ID | Requirement |
|---|---|
| FR-2.1 | Users can add a transaction with: type (income or expense), amount, date, category, optional note, and optional payment method. |
| FR-2.2 | Users can edit and delete transactions. |
| FR-2.3 | Users can view transactions as a list, filtered by date range, category, type, or search text. |
| FR-2.4 | The dashboard shows current balance, total income, and total expenses for the selected period. |
| FR-2.5 | Users can create recurring transactions (daily, weekly, monthly), such as salary or rent (P1). |
| FR-2.6 | The app works offline on mobile and syncs when connectivity returns (P1). |
| FR-2.7 | Users can attach a receipt photo to a transaction (P2). |

### 3.3 Categories (P0)
| ID | Requirement |
|---|---|
| FR-3.1 | The app provides default categories, for example Food, Transport, Rent, Utilities, Airtime/Data, Health, Education, Entertainment, Savings, Salary, Business Sales, and Other. |
| FR-3.2 | Users can create, rename, recolour, archive, and delete custom categories. |
| FR-3.3 | Deleting a category that has transactions requires reassigning them to another category. |
| FR-3.4 | Users can tag a transaction as Personal or Business (P1). |

### 3.4 Budgets (P0)
| ID | Requirement |
|---|---|
| FR-4.1 | Users can create a monthly budget with an overall limit and optional per-category limits. |
| FR-4.2 | Budget screens show amount spent, amount remaining, and percentage used, with a progress bar. |
| FR-4.3 | Budgets can be copied forward to the next month automatically (P1). |
| FR-4.4 | Unspent budget can optionally roll over to the next month (P2). |

### 3.5 Alerts and Notifications (P0)
| ID | Requirement |
|---|---|
| FR-5.1 | Users receive a notification when spending reaches a configurable threshold of a budget (default 80%). |
| FR-5.2 | Users receive a notification when spending exceeds a budget (100%). |
| FR-5.3 | Alerts are delivered as push notifications on mobile and in-app notifications on web; email is optional (P1). |
| FR-5.4 | Users can enable or disable each alert type and set thresholds. |
| FR-5.5 | The app does not send duplicate alerts for the same threshold in the same budget period. |
| FR-5.6 | Optional reminders to log daily transactions (P1). |

### 3.6 Reports (P0)
| ID | Requirement |
|---|---|
| FR-6.1 | Weekly report: total income, total expenses, net savings, top categories, comparison with the previous week. |
| FR-6.2 | Monthly report: the same metrics plus budget performance per category and trend versus previous months. |
| FR-6.3 | Reports include charts (category breakdown pie/donut, spending over time line/bar). |
| FR-6.4 | Reports are viewable in-app and delivered automatically as a summary notification or email (P1). |
| FR-6.5 | Users can export reports and transactions as CSV or PDF (P1). |

### 3.7 Savings Goals (P0)
| ID | Requirement |
|---|---|
| FR-7.1 | Users can create a goal with name, target amount, and optional target date. |
| FR-7.2 | Users can add or withdraw contributions to a goal. |
| FR-7.3 | The goal screen shows progress percentage, amount remaining, and a suggested monthly contribution based on the target date. |
| FR-7.4 | Users are notified when a goal is reached or when they fall behind schedule (P1). |
| FR-7.5 | Users can have multiple active goals. |

### 3.8 Settings (P1)
- Currency and number format, budget month start day
- Notification preferences
- Theme (light/dark)
- Data export and account deletion

---

## 4. User Flows (Summary)

1. **Onboarding:** Sign up, choose currency, pick starting categories, optionally set first budget, land on dashboard.
2. **Add transaction:** Tap "+", choose type, enter amount, select category, save. The dashboard and budget progress update immediately.
3. **Budget alert:** Transaction saved, budget usage recalculated, threshold crossed, notification sent, user taps notification and opens the budget detail screen.
4. **Review reports:** Open Reports, choose Weekly or Monthly, view summary and charts, optionally export.
5. **Savings goal:** Create goal, add contributions, view progress and projected completion.

---

## 5. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Performance | Screens load in under 2 seconds on a typical 4G connection; adding a transaction confirms in under 1 second perceived. |
| Availability | 99.5% monthly uptime target for backend services. |
| Security | Encrypted data in transit (TLS) and at rest; passwords hashed with a strong algorithm; protection against common web vulnerabilities. |
| Privacy | Collect only necessary data; users can export and delete their data; comply with applicable data protection law (for example NDPR/NDPA in Nigeria, GDPR where relevant). |
| Usability | Core actions reachable in 3 taps or fewer; accessible contrast and font scaling; support for low-end Android devices. |
| Reliability | No data loss on sync; offline entries are queued and conflict-resolved. |
| Scalability | Support 100,000 registered users at launch design with horizontal scaling path. |
| Localisation | English at launch; architecture ready for additional languages; configurable currency symbol. |
| Compatibility | Android 8+, iOS 15+, and the latest two versions of major browsers. |

---

## 6. Success Metrics

| Metric | Target (first 6 months) |
|---|---|
| Onboarding completion rate | 70% or higher |
| Day-30 retention | 30% or higher |
| Weekly active users who log 3 or more transactions per week | 40% of active users |
| Users who create at least one budget | 60% of registered users |
| Users who create a savings goal | 35% of registered users |
| Share of budget periods in which users stay within budget | Improvement of 15% relative to the first month |
| Crash-free sessions | 99% or higher |
| App store rating | 4.2 or higher |

---

## 7. Release Plan

| Phase | Scope | Indicative Timeline |
|---|---|---|
| **MVP (v1.0)** | Auth, transactions, categories, monthly budgets, budget alerts, weekly/monthly reports, savings goals (all P0) | 12 to 14 weeks |
| **v1.1** | Recurring transactions, offline mode, export (CSV/PDF), email reports, Personal/Business tags | 6 to 8 weeks after MVP |
| **v1.2** | Receipt attachments, budget rollover, insights and tips, additional languages | Following release |

---

## 8. Assumptions, Risks and Dependencies

### Assumptions
- Users are willing to log transactions manually.
- Users have intermittent connectivity, so offline support matters.

### Risks and Mitigations
| Risk | Impact | Mitigation |
|---|---|---|
| Users stop logging after a few days (manual-entry fatigue) | High | Quick-add UI, reminders, recurring entries, streaks and progress feedback |
| Security or privacy breach of financial data | High | Encryption, security reviews, minimal data collection, penetration testing before launch |
| Notification delivery unreliable on some devices | Medium | In-app alert center as fallback; email option |
| Scope creep into banking/accounting features | Medium | Strict non-goals list; roadmap review each release |

### Dependencies
- Push notification services (FCM and APNs)
- Email delivery provider
- App store accounts and review processes
- Supabase (database, authentication, serverless functions, storage, and realtime)

---

## 9. Open Questions
1. Should v1 include a free tier and a paid tier, and which features would be premium?
2. Is mobile-first (with web as a secondary client) the preferred launch strategy?
3. Should business owners get a dedicated mode, or are tags sufficient for v1?
4. Which currencies and languages must be supported at launch?
5. Is future bank or mobile-money integration planned, and should the data model anticipate it?

---

## 10. Acceptance Criteria Summary (MVP)
- A new user can sign up, record an income and an expense, and see the updated balance within one session.
- A user can set a monthly budget and receives an alert at the configured threshold and again when exceeded.
- Weekly and monthly reports display correct totals and category breakdowns for the selected period.
- A user can create a savings goal, contribute to it, and see accurate progress.
- All data is private to the user account and encrypted in transit.
