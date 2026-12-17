# Technical Requirements Document (TRD)
## Personal Finance Management System (PFMS), built on Supabase

| Field | Detail |
|---|---|
| Document version | 1.1 (Supabase edition) |
| Status | Draft for review |
| Date | 16 December 2026 |
| Related document | PRD_Personal_Finance_Management_System.md |

---

## 1. Purpose and Scope
This document describes the technical design for implementing the PFMS defined in the PRD using **Supabase** as the backend platform: database, authentication, auto-generated APIs, serverless functions, scheduled jobs, storage, and realtime. The goal is to ship the MVP with very little custom backend code while keeping financial data secure and isolated per user.

---

## 2. Architecture Overview

### 2.1 Style
A **backend-as-a-service architecture**. Clients talk directly to Supabase using the official client library. Security is enforced in the database through **Row Level Security (RLS)**, and business logic lives in Postgres functions, triggers, and Edge Functions rather than in a separate API server.

```
 ┌────────────────────┐        ┌────────────────────┐
 │  Mobile App        │        │  Web App           │
 │  (React Native)    │        │  (Next.js / React) │
 └─────────┬──────────┘        └─────────┬──────────┘
           │   supabase-js (HTTPS / WebSocket)        │
           └─────────────────┬─────────────────────────┘
                             ▼
 ┌──────────────────────────────────────────────────────────┐
 │                        SUPABASE                          │
 │                                                          │
 │  Auth (GoTrue)      Data API (PostgREST)    Realtime     │
 │  JWT + sessions     tables, views, RPC      notifications│
 │                                                          │
 │  ┌────────────────────────────────────────────────────┐  │
 │  │ PostgreSQL                                         │  │
 │  │  • Tables + Row Level Security (auth.uid())        │  │
 │  │  • Triggers: budget checks, updated_at             │  │
 │  │  • Functions (RPC): reports, budget status         │  │
 │  │  • pg_cron: recurring txns, weekly/monthly jobs    │  │
 │  │  • pg_net: calls Edge Functions                    │  │
 │  └────────────────────────────────────────────────────┘  │
 │                                                          │
 │  Edge Functions (Deno/TypeScript)     Storage            │
 │  send-push, send-email, export,       receipts, exports  │
 │  delete-account                       (RLS-protected)    │
 └───────────────┬──────────────────────────────────────────┘
                 ▼
      FCM / APNs        Email provider (Resend, SendGrid, SES, etc.)
```

### 2.2 Technology Stack

| Layer | Choice | Reason |
|---|---|---|
| Mobile | React Native with Expo (TypeScript) | One codebase for Android and iOS |
| Web | Next.js (TypeScript) with `@supabase/ssr` | Fast development, secure cookie-based sessions |
| Database | Supabase Postgres | Relational integrity, SQL aggregation for reports |
| Auth | Supabase Auth (email/password, optional magic link and social login later) | Built-in sessions, password reset, JWT |
| API | Supabase Data API (PostgREST) plus Postgres RPC functions | No hand-written CRUD endpoints |
| Serverless logic | Supabase Edge Functions (Deno, TypeScript) | Push, email, exports, privileged operations |
| Scheduling | `pg_cron` with `pg_net` | Recurring transactions and scheduled reports |
| Realtime | Supabase Realtime (Postgres changes) | Live in-app alerts and multi-device refresh |
| File storage | Supabase Storage | Receipt images and generated exports |
| Local mobile storage | SQLite (WatermelonDB, or PowerSync which has a Supabase integration) | Offline-first support in v1.1 |
| Push | Firebase Cloud Messaging and APNs via Expo Notifications | Standard delivery |
| Charts | Victory Native / Recharts | Dashboard and reports |
| Tooling | Supabase CLI, GitHub Actions | Migrations, local dev, CI/CD |
| Monitoring | Supabase dashboard logs and advisors, Sentry for clients | Errors, performance, security checks |

---

## 3. Functional-to-Technical Mapping

| Feature | Supabase approach |
|---|---|
| Sign up, login, reset password | Supabase Auth; a trigger creates the `profiles` row on user creation |
| Record income/expenses | `insert` into `transactions` via the client library; RLS limits rows to the owner |
| Categories | `categories` table; system defaults have `user_id` null and are readable by all |
| Budgets | `budgets` and `budget_items` tables; `budget_status(period)` RPC function returns live usage |
| Alerts | After-write trigger on `transactions` evaluates thresholds and inserts a `notifications` row; Realtime delivers in-app; an Edge Function sends push/email |
| Weekly/monthly reports | `report_summary(from, to)` RPC (SQL aggregation); `pg_cron` generates scheduled summaries |
| Savings goals | `goals` and `goal_contributions` tables; progress via a view |
| Receipts (v1.2) | Storage bucket `receipts` with per-user folder policies |
| Export | `export-data` Edge Function writes CSV/PDF to a private bucket and returns a signed URL |
| Offline mode (v1.1) | Local SQLite, outbox queue, upserts using client-generated UUIDs |
| Account deletion | `delete-account` Edge Function using the service role to remove the auth user, which cascades to all data |

---

## 4. Data Model (Postgres)

All tables live in the `public` schema, use UUID primary keys, and have RLS enabled. Money uses `numeric(14,2)`.

### 4.1 Schema (abridged DDL)

```sql
-- Profile linked to Supabase Auth
create table public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  full_name text,
  currency char(3) not null default 'NGN',
  month_start_day smallint not null default 1 check (month_start_day between 1 and 28),
  timezone text not null default 'UTC',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create type txn_type as enum ('income', 'expense');
create type txn_scope as enum ('personal', 'business');

create table public.categories (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references public.profiles(id) on delete cascade, -- null = system default
  name text not null,
  type txn_type not null,
  color text,
  icon text,
  is_archived boolean not null default false,
  created_at timestamptz not null default now()
);

create table public.transactions (
  id uuid primary key default gen_random_uuid(),   -- client may supply for offline sync
  user_id uuid not null default auth.uid() references public.profiles(id) on delete cascade,
  category_id uuid not null references public.categories(id),
  type txn_type not null,
  amount numeric(14,2) not null check (amount > 0),
  occurred_on date not null,
  note text,
  payment_method text,
  scope txn_scope not null default 'personal',
  recurring_rule_id uuid,
  receipt_path text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz
);
create index on public.transactions (user_id, occurred_on desc);
create index on public.transactions (user_id, category_id, occurred_on);

create table public.budgets (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references public.profiles(id) on delete cascade,
  period_start date not null,
  period_end date not null,
  total_limit numeric(14,2) not null check (total_limit >= 0),
  alert_threshold_pct smallint not null default 80 check (alert_threshold_pct between 1 and 100),
  unique (user_id, period_start)
);

create table public.budget_items (
  id uuid primary key default gen_random_uuid(),
  budget_id uuid not null references public.budgets(id) on delete cascade,
  category_id uuid not null references public.categories(id),
  limit_amount numeric(14,2) not null check (limit_amount >= 0),
  unique (budget_id, category_id)
);

create table public.goals (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references public.profiles(id) on delete cascade,
  name text not null,
  target_amount numeric(14,2) not null check (target_amount > 0),
  target_date date,
  status text not null default 'active' check (status in ('active','completed','archived')),
  created_at timestamptz not null default now()
);

create table public.goal_contributions (
  id uuid primary key default gen_random_uuid(),
  goal_id uuid not null references public.goals(id) on delete cascade,
  user_id uuid not null default auth.uid() references public.profiles(id) on delete cascade,
  amount numeric(14,2) not null,            -- negative = withdrawal
  contributed_on date not null default current_date
);

create table public.recurring_rules (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references public.profiles(id) on delete cascade,
  template jsonb not null,                  -- transaction template
  frequency text not null check (frequency in ('daily','weekly','monthly')),
  next_run_on date not null,
  is_active boolean not null default true
);

create table public.notifications (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references public.profiles(id) on delete cascade,
  type text not null,                       -- budget_threshold, budget_exceeded, goal, report
  payload jsonb not null default '{}',
  dedupe_key text unique,                   -- prevents duplicate alerts
  read_at timestamptz,
  sent_at timestamptz,
  created_at timestamptz not null default now()
);

create table public.notification_preferences (
  user_id uuid primary key references public.profiles(id) on delete cascade,
  budget_alerts boolean not null default true,
  report_summaries boolean not null default true,
  daily_reminder boolean not null default false,
  email_enabled boolean not null default false
);

create table public.device_tokens (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references public.profiles(id) on delete cascade,
  platform text not null check (platform in ('ios','android','web')),
  token text not null unique,
  last_seen_at timestamptz not null default now()
);
```

### 4.2 Row Level Security
RLS is the primary security boundary, so it must be enabled on every table in `public` before launch.

```sql
alter table public.transactions enable row level security;

create policy "own transactions: select" on public.transactions
  for select to authenticated using (user_id = (select auth.uid()));
create policy "own transactions: insert" on public.transactions
  for insert to authenticated with check (user_id = (select auth.uid()));
create policy "own transactions: update" on public.transactions
  for update to authenticated
  using (user_id = (select auth.uid())) with check (user_id = (select auth.uid()));
create policy "own transactions: delete" on public.transactions
  for delete to authenticated using (user_id = (select auth.uid()));

-- Categories: system defaults readable by all, custom ones only by the owner
alter table public.categories enable row level security;
create policy "read system or own categories" on public.categories
  for select to authenticated using (user_id is null or user_id = (select auth.uid()));
create policy "manage own categories" on public.categories
  for all to authenticated
  using (user_id = (select auth.uid())) with check (user_id = (select auth.uid()));
```

The same owner-only pattern applies to `budgets`, `goals`, `goal_contributions`, `recurring_rules`, `notifications`, `notification_preferences`, and `device_tokens`. Tables without a direct `user_id` (`budget_items`) use a policy that checks ownership through the parent `budgets` row. Wrapping `auth.uid()` in `(select ...)` lets Postgres cache it per query, which improves performance.

### 4.3 Provisioning a New User

```sql
create function public.handle_new_user() returns trigger
language plpgsql security definer set search_path = '' as $$
begin
  insert into public.profiles (id, full_name)
  values (new.id, new.raw_user_meta_data->>'full_name');
  insert into public.notification_preferences (user_id) values (new.id);
  return new;
end $$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();
```

---

## 5. API Design

There is no hand-written REST layer. Clients use `supabase-js`, which calls PostgREST under the hood.

### 5.1 Data API (table access)

| Area | Client call (examples) |
|---|---|
| Auth | `supabase.auth.signUp()`, `signInWithPassword()`, `resetPasswordForEmail()`, `signOut()` |
| Categories | `from('categories').select()`, `.insert()`, `.update()`, `.delete()` |
| Transactions | `from('transactions').select('*, categories(name,color)').gte('occurred_on', from).lte('occurred_on', to).order('occurred_on', {ascending:false}).range(0, 49)` |
| Create transaction | `from('transactions').insert({ id, type, amount, category_id, occurred_on, note })` |
| Goals | `from('goals')`, `from('goal_contributions').insert(...)` |
| Notifications | `from('notifications').select().order('created_at', {ascending:false})` |
| Devices | `from('device_tokens').upsert({ platform, token })` |

### 5.2 RPC Functions (business logic in SQL)

| Function | Purpose |
|---|---|
| `budget_status(p_period_start date)` | Returns per category: limit, spent, remaining, percent used |
| `report_summary(p_from date, p_to date)` | Totals for income, expenses, net, top categories, and comparison with the previous period |
| `spending_by_day(p_from date, p_to date)` | Series for trend charts |
| `goal_progress()` | Contributed total, percent complete, suggested monthly contribution |

Example:

```sql
create function public.budget_status(p_period_start date)
returns table (category_id uuid, limit_amount numeric, spent numeric, remaining numeric, percent_used numeric)
language sql stable security invoker set search_path = '' as $$
  select bi.category_id,
         bi.limit_amount,
         coalesce(sum(t.amount), 0) as spent,
         bi.limit_amount - coalesce(sum(t.amount), 0) as remaining,
         round(100 * coalesce(sum(t.amount), 0) / nullif(bi.limit_amount, 0), 2) as percent_used
  from public.budgets b
  join public.budget_items bi on bi.budget_id = b.id
  left join public.transactions t
    on t.category_id = bi.category_id
   and t.user_id = b.user_id
   and t.type = 'expense'
   and t.deleted_at is null
   and t.occurred_on between b.period_start and b.period_end
  where b.user_id = (select auth.uid()) and b.period_start = p_period_start
  group by bi.category_id, bi.limit_amount;
$$;
```

`security invoker` keeps RLS in force. Called from the client with `supabase.rpc('budget_status', { p_period_start: '2026-12-01' })`.

### 5.3 Conventions
- Amounts are sent and handled as decimals; clients use a decimal library (for example `decimal.js`) and avoid floating-point arithmetic. PostgREST returns `numeric` as JSON numbers, so amounts must stay within safe precision, or the RPC can cast to text.
- Create operations use client-generated UUIDs, which makes retries and offline sync idempotent.
- Pagination uses `range()` or keyset filters on `(occurred_on, id)` for long lists.
- Types are generated with `supabase gen types typescript` and shared across web and mobile.

---

## 6. Key Technical Designs

### 6.1 Budget Alert Pipeline
1. A transaction is inserted, updated, or deleted.
2. An `AFTER` trigger calls `check_budget_alerts(user_id, category_id, occurred_on)`.
3. The function computes spending against the matching `budget_items` row and the overall `total_limit`.
4. If usage crosses the user's threshold or 100%, it inserts into `notifications` with a `dedupe_key` such as `budget:{budget_id}:{category_id}:{80|100}`, using `on conflict (dedupe_key) do nothing`.
5. A **Database Webhook** (or `pg_net` call) on `notifications` insert invokes the `send-push` Edge Function, which reads the user's device tokens and preferences, then sends via FCM/APNs and optionally email, and sets `sent_at`.
6. The client also subscribes to Realtime changes on `notifications`, so the in-app alert center updates instantly.
7. If an edit or deletion drops spending back under a threshold, the matching `dedupe_key` row is removed so the alert can fire again.

```sql
create trigger trg_transactions_budget_check
after insert or update or delete on public.transactions
for each row execute function public.on_transaction_changed();
```

### 6.2 Reports
- On-demand reports call `report_summary` and `spending_by_day` RPCs; the supporting indexes keep them fast.
- A `pg_cron` job runs **hourly**, selects users for whom it is currently the scheduled local time (for example Monday 08:00 in their `profiles.timezone`), and triggers the `send-report` Edge Function through `pg_net`. Running hourly handles time zones because `pg_cron` itself runs in UTC.
- For closed periods, an optional `report_snapshots` table stores computed summaries; edits to past transactions invalidate the relevant snapshot.

### 6.3 Recurring Transactions
A daily `pg_cron` job runs a SQL function that finds `recurring_rules` with `next_run_on <= current_date`, inserts the transactions, and advances `next_run_on`. A unique constraint on `(recurring_rule_id, occurred_on)` makes the job idempotent.

### 6.4 Offline Sync (v1.1)
- The mobile app writes to local SQLite first and records changes in an outbox queue.
- When online, it upserts queued rows into Supabase using client-generated UUIDs, then pulls changes with `updated_at > last_sync` (a moddatetime-style trigger keeps `updated_at` current; deletes are soft deletes via `deleted_at`).
- Conflict policy: last-write-wins by `updated_at`.
- Option: adopt PowerSync, which provides a managed sync layer for Supabase, if hand-rolled sync proves too costly.

### 6.5 Edge Functions

| Function | Trigger | Responsibility |
|---|---|---|
| `send-push` | Database webhook on `notifications` insert | Deliver push and optional email, mark `sent_at` |
| `send-report` | `pg_cron` via `pg_net` | Build and send weekly or monthly summaries |
| `export-data` | Client request (authenticated) | Generate CSV/PDF, store in private bucket, return signed URL |
| `delete-account` | Client request (authenticated) | Use service role to delete the auth user; foreign keys cascade to all user data and a Storage cleanup removes files |

Functions that act on behalf of the user verify the user's JWT. Functions that need elevated access use the service role key, which is stored as an Edge Function secret and never shipped to a client.

### 6.6 Storage
- Buckets: `receipts` (private) and `exports` (private).
- Files are stored under `{user_id}/...`; Storage RLS policies allow access only when the first folder segment equals `auth.uid()`.
- Downloads use short-lived signed URLs.

---

## 7. Security Requirements

| Area | Requirement |
|---|---|
| Data isolation | RLS enabled on every `public` table with owner-only policies; automated tests confirm one user cannot read or write another user's rows |
| Keys | Only the public `anon` (publishable) key is used in apps; the `service_role` key lives only in Edge Function secrets and CI secrets, never in client code |
| Auth settings | Email confirmation enabled; strong password policy and leaked-password protection where available; short JWT expiry with refresh; rate limits on auth endpoints configured in the dashboard |
| Optional hardening | MFA (TOTP) for users who want it; app PIN/biometric lock on mobile |
| Functions | `security invoker` by default; `security definer` only when required, with `set search_path = ''` |
| Transport and storage | TLS in transit and encryption at rest provided by Supabase; private Storage buckets only |
| Input validation | Check constraints in the database; validation schemas (for example Zod) on the client and in Edge Functions |
| Web | Cookie-based sessions through `@supabase/ssr`, CSP headers, CORS restricted to known origins for Edge Functions |
| Privacy | Data export and deletion supported; deletion cascades from the auth user; align with applicable law (for example NDPA in Nigeria, GDPR where relevant); choose the Supabase project region with data residency and latency in mind |
| Auditing | Review Supabase auth logs; the dashboard's security and performance advisors are run before each release |
| Testing | pgTAP or SQL tests for RLS; dependency scanning; penetration test before public launch |

---

## 8. Non-Functional Requirements

| Area | Target |
|---|---|
| Latency | p95 under 300 ms for standard reads and writes; reports p95 under 1 s |
| Availability | 99.5% monthly target for the MVP, relying on Supabase's managed infrastructure |
| Capacity | Design for 100,000 users and 10 million transactions using the indexes above; upgrade compute size and add a read replica or snapshots if reports slow down |
| Backups | Daily backups included on paid plans; enable Point-in-Time Recovery (a paid add-on) before launch to meet an RPO of 15 minutes or better |
| Mobile performance | Cold start under 3 s on mid-range Android; keep payloads small for low-bandwidth users |
| Accessibility | WCAG 2.1 AA for web; screen reader labels and dynamic text on mobile |
| Observability | Supabase logs, query performance reports, Sentry in clients and Edge Function error logging, and alerts on error rate and function failures |
| Localisation | i18n framework from day one; locale-aware currency and date formatting |

Note: plan limits, included features, and pricing change over time, so confirm current details on Supabase's pricing page before committing to a plan. A Free project is suitable for development, but production should run on a paid plan, since Free projects can be paused after inactivity and have tighter limits.

---

## 9. Environments and Deployment

### 9.1 Environments
- **Local:** `supabase start` (Docker) for the full stack on a developer machine.
- **Staging:** separate Supabase project (or preview branch) with test data.
- **Production:** dedicated Supabase project with PITR enabled.

### 9.2 Migrations and Releases
- All schema changes are SQL migration files in `supabase/migrations`, created with the Supabase CLI and reviewed in pull requests. No manual changes in the production dashboard.
- Seed data (default categories) lives in `supabase/seed.sql`.
- Edge Functions are deployed with `supabase functions deploy`.

### 9.3 CI/CD (GitHub Actions)
1. Lint, type-check, and unit-test on every pull request.
2. Start a local Supabase instance, apply migrations, and run RLS and integration tests.
3. On merge to main, apply migrations and deploy functions to Staging.
4. Manual approval, then deploy to Production.
5. Web app hosted on a platform such as Vercel; mobile builds distributed through EAS Build, TestFlight, and Google Play internal tracks.

---

## 10. Testing Strategy

| Level | Scope | Tools (examples) |
|---|---|---|
| Database | RLS policies, triggers, budget and report functions | pgTAP, SQL test scripts |
| Unit | Client logic, decimal maths, goal projections | Jest |
| Integration | Client against local Supabase (auth, CRUD, alert pipeline) | Jest, Supabase CLI |
| Edge Functions | Push, email, export, delete-account | Deno test |
| End-to-end | Core flows on web and mobile | Playwright, Detox or Maestro |
| Performance | Reports and listing queries at 1M+ rows | k6, `EXPLAIN ANALYZE` |
| Security | RLS bypass attempts, dependency scans, penetration test | OWASP ZAP, Snyk |

Target: all P0 acceptance criteria covered by automated tests, and every table covered by at least one cross-user access test.

---

## 11. Project Structure (Suggested)

```
pfms/
├── apps/
│   ├── web/                  # Next.js app
│   └── mobile/               # Expo / React Native app
├── packages/
│   ├── shared/               # types (generated), validation, money utils
│   └── ui/                   # shared components
├── supabase/
│   ├── config.toml
│   ├── migrations/           # versioned SQL
│   ├── seed.sql              # default categories
│   ├── tests/                # pgTAP tests
│   └── functions/
│       ├── send-push/
│       ├── send-report/
│       ├── export-data/
│       └── delete-account/
├── .github/workflows/
└── docs/                     # PRD, TRD
```

---

## 12. Delivery Plan

| Sprint (2 weeks) | Deliverables |
|---|---|
| 1 | Repo, Supabase projects, CLI migrations, auth, profiles, RLS baseline, CI |
| 2 | Categories and transactions (schema, RLS, UI), dashboard |
| 3 | Budgets, `budget_status` RPC, budget screens |
| 4 | Alert trigger, notifications table, Realtime, push via Edge Function |
| 5 | Reports RPCs, charts, scheduled weekly/monthly summaries with `pg_cron` |
| 6 | Savings goals, settings, account deletion, basic export |
| 7 | Hardening: RLS audit, advisors, performance tuning, accessibility |
| 8 | Beta release, monitoring, feedback, launch preparation |

---

## 13. Risks and Technical Mitigations

| Risk | Mitigation |
|---|---|
| Misconfigured or missing RLS exposes data | RLS on by default in migrations, cross-user tests in CI, run Supabase security advisor before every release |
| Service role key leaked | Keep it only in server-side secrets; rotate if exposed; never bundle into apps |
| Duplicate or missed alerts | Unique `dedupe_key`, retry logic in Edge Function, `sent_at` tracking |
| Complex logic spread across SQL and functions becomes hard to maintain | Everything in versioned migrations, tests for each function, clear ownership of what lives in SQL versus Edge Functions |
| Reports slow as data grows | Indexes, snapshots for closed periods, larger compute, or read replica |
| Offline sync conflicts | Client UUIDs, soft deletes, last-write-wins rule, sync tests; consider PowerSync |
| Vendor lock-in | Standard Postgres and SQL migrations keep data portable; Supabase can also be self-hosted if needed |
| Free-tier limits or project pausing | Use a paid plan for production and monitor usage |

---

## 14. Open Technical Questions
1. Which Supabase region best balances latency and data residency for the target users?
2. Hand-built offline sync, or PowerSync, for v1.1?
3. Which email provider will the Edge Functions use (Resend, SendGrid, SES)?
4. Will web be fully featured at launch, or a lightweight companion to mobile?
5. Will future bank or mobile-money integration be needed (which would add Edge Functions for webhooks and a provider-sync table)?
6. Retention period for deleted accounts and backups?

---

## 15. Glossary
- **RLS (Row Level Security):** Postgres feature that restricts which rows a user can read or modify, enforced in the database itself.
- **PostgREST:** The service behind Supabase's auto-generated REST Data API.
- **RPC:** A Postgres function exposed to clients through the API.
- **Edge Function:** Serverless TypeScript function running on Supabase's edge runtime.
- **pg_cron / pg_net:** Postgres extensions for scheduled jobs and outbound HTTP calls.
- **Dedupe key:** A unique identifier that prevents the same alert from being created twice.
