# How We Built CampusFix AI

An architectural and engineering retrospective on building **CampusFix AI** (`campusfix-ai`), the institutional facility & IT infrastructure problem resolution portal for **M.A.M. College of Engineering & Technology (MAMCET) — Department of Information Technology** ([campus-fix-woad.vercel.app](https://campus-fix-woad.vercel.app)).

---

## 1. Product Philosophy & Core Guarantee

Campus facility issue trackers frequently fail due to two operational breakdowns:
1. **Misrouted complaints** — An IT department water leak or broken classroom projector sits unassigned or bounces across generic civil queues.
2. **Premature closure** — Tickets get closed by staff without verifying whether the physical repair actually resolved the student or faculty member's problem.

CampusFix AI addresses both at the database and API layers:
- **Problem Department ≠ Responsible Team:** Automated triage & priority-ranked `routing_rules` decouple where a failure happens (IT Laboratories, Classrooms, Server Room, Restrooms, Handwash Points) from which specialized team executes the repair (`IT Technical Support`, `Electrical Maintenance Team`, `Maintenance & Plumbing Team`, `Housekeeping & Sanitation Team`, `Civil & Physical Infrastructure Team`).
- **Non-Negotiable Reporter Sign-Off:** Every complaint requires mandatory **After-Work Evidence Photo** + **Resolution Notes** (`RESOLVED_BY_STAFF` / `AWAITING_CONFIRMATION`), and **only the original reporter** can transition the ticket to `CONFIRMED` or trigger `REOPENED` via `/api/tickets/confirm`.

---

## 2. Visual Direction, Branding & CSS Design Tokens

To feel unmistakably institutional while remaining crisp across smartphones and wide command monitors, all UI tokens live centrally in `src/app/globals.css` and `src/lib/constants.ts`:

| Token / Class | Value | Usage |
| :--- | :--- | :--- |
| `--color-mamcet-navy` | `#0B1B3D` | Primary institutional chrome, Admin Command banner, secondary buttons, intro reveal backdrop |
| `--color-mamcet-navy-dark` | `#071228` | Deep footer & drawer footer surfaces |
| `--color-mamcet-navy-light` | `#162B57` | Hover elevation state for navy CTAs |
| `--color-mamcet-crimson` | `#A6192E` | Primary CTAs (`REPORT A PROBLEM`), warning accents, GA optimize action |
| `--color-mamcet-crimson-dark` | `#831222` | Active/hover crimson button state |
| `--color-bg-light` | `#F8FAFC` | Application workspace canvas |
| `--color-border-subtle` | `#E2E8F0` | Hairline card and table dividers |
| `.bg-blueprint-grid` | Radial `24px × 24px` dot grid | Architectural blueprint backdrop behind Hero & workflow zones |

### Typography & Micro-Motion Choreography
- **Fonts:** System geometric sans (`Segoe UI` / `Roboto` / `-apple-system`) paired with institutional serif display headings (`font-serif font-black uppercase`) and tabular monospace identifiers (`font-mono`) for `CF-MAM-*` ticket IDs, room codes, and timestamps.
- **Session-Scoped Opening Reveal (`IntroAnimation.tsx`):** Plays once per browser session (`sessionStorage.getItem('mamcet_intro_seen')`) over `1.8s` (MAMCET Crest &rarr; College Name &rarr; Department of IT &rarr; Fade Reveal).
- **Accessible Motion:** Includes `@keyframes fadeIn`, `fadeInUp`, `pulseSubtle`, and `beaconRing`, automatically disabled under `@media (prefers-reduced-motion: reduce)`.

---

## 3. Authentication, 2-Portal RBAC & Data Architecture

### Strict `@mamcet.com` Boundary (`src/lib/auth.ts`, `src/proxy.ts`)
- **Domain Verification:** All email/password signups, logins, and Google OAuth callbacks enforce an `@mamcet.com` domain suffix via `validateMamcetDomain()`. Personal domains are rejected at both client and server boundaries.
- **Single-Admin Allowlist:** Only the configured departmental IT Administrator (`ADMIN_EMAILS`) maps to `'ADMIN'` (`IT_ADMIN` in Supabase `public.users`). Every other `@mamcet.com` user is deterministically classified as a Reporter:
  - Email local-part containing digits (batch identifier) &rarr; `'STUDENT'`
  - Non-digit academic address &rarr; `'FACULTY'`
  - Self-registration never exposes an Admin role selector.
- **Dual Session Resolver (`src/lib/auth-server.ts` & `src/lib/session.ts`):** Supports Supabase SSR session cookies alongside an `HttpOnly` Web-Crypto HMAC-SHA256 fallback cookie (`campusfix_auth_session`), ensuring both OAuth SSO and local credential sign-ins resolve a verified profile.
- **2-Portal Routing Guard (`src/proxy.ts`):** Intercepts `/admin`, `/api/admin/*`, `/dashboard*`, and `/report`:
  - `ADMIN` visiting `/dashboard` redirects cleanly to `/admin`.
  - `STUDENT` / `FACULTY` visiting `/admin` redirects cleanly to `/dashboard`.
  - Unauthenticated requests to `/api/admin/*` return JSON `401`; non-admin sessions return `403`.

### 20-Table PostgreSQL Schema & Soft-Deactivation Governance
Backed by Supabase PostgreSQL with Row-Level Security (`supabase/schema.sql`), the relational core connects:
- **Hierarchy:** `colleges` &rarr; `departments` &rarr; `buildings` &rarr; `floors` &rarr; `locations` &rarr; `assets`
- **Classification & Dispatch:** `problem_categories`, `location_category_mappings`, `problem_types`, `responsible_teams`, `routing_rules`
- **Ticket Lifecycle & Audit:** `users`, `problems`, `problem_assignments`, `problem_status_history`, `problem_comments`, `attachments`, `reporter_confirmations`, `audit_logs`, `notifications`

Inside `/api/admin/registry`, deletions are implemented strictly as **safe soft-deactivations** (`locations.is_active = false`, `responsible_teams.is_active = false`, `routing_rules.is_active = false`, and `assets.status = 'RETIRED'`) so foreign-key integrity on existing tickets and audit trails is never broken. Admin CRUD endpoints prioritize `createSupabaseServiceClient()` before falling back to the SSR user client, with `audit_logs` inserts isolated in non-blocking `try/catch` blocks.

---

## 4. Multimodal AI Photo Analysis & Evolutionary Dispatch Scheduling

### Gemini Vision + Domain-Prioritized Heuristic Fallback (`/api/ai/analyze-photo`)
1. When a user uploads or captures a complaint photo at the top of Step 4 in `/report`, the route calls `gemini-2.5-flash` (`responseMimeType: 'application/json'`, `maxOutputTokens: 1024`) with instructions to visually examine the hazard in the photo alongside `locationName`, `assetName`, `categoryName`, `floorName`, and `locationType`.
2. If no external Vision key is configured or the upstream call fails, `buildFallbackAnalysis` resolves the domain via `resolveCategoryAndDomain` strictly in priority order:
   1. Explicit `categorySlug` / `categoryName`
   2. Selected `assetName` (e.g., `Ceiling Fans & Lighting Bank` &rarr; `electrical`)
   3. Descriptive filename tokens
   4. Generic infrastructure default
3. Domain baseline severity floors prevent electrical or active water-leakage faults from ever receiving `'LOW'` urgency.

### Genetic Algorithm Batch Scheduler (`src/lib/scheduler/geneticScheduler.ts`)
Available directly inside the Admin Portal (`/admin` &rarr; `AI & GA Dispatch Optimizer` via `POST /api/admin/optimize-schedule`), `optimizeDispatchScheduleGA`:
- Maps active pending tickets (`SUBMITTED`, `IN_PROGRESS`, `REOPENED`) into chromosomes of `{ technicianIndex, orderWeight }` genes.
- Evaluates each chromosome across four weighted objectives:
  1. **SLA Compliance Penalty:** Severity weights (`CRITICAL: 4.0`, `HIGH: 2.5`, `MEDIUM: 1.5`, `LOW: 1.0`), repair minutes, and SLA breach targets (`60 / 120 / 240 / 480 mins`).
  2. **Specialty Alignment Reward:** `+42` reward for specialty match, `-26` penalty otherwise.
  3. **Inter-Floor Travel Cost:** `Math.abs(prevFloor - ticket.floorNumber)` penalized at `14` points per floor hop (`3 mins` per floor travel).
  4. **Workload Balance:** Population-load standard deviation penalty (`stdDev * 24`) mapped to a `0–100%` balance score.
- Evolves a 40-chromosome population (including a domain warm-start chromosome) over 60 generations using tournament selection (`k = 3`), single-point + `orderWeight` crossover, skill-biased reassignment/swap mutation, and 2-elite preservation.

---

## 5. Mobile Responsiveness, Skeletons & Storage Resilience

- **Zero Horizontal Overflow (`360px` &rarr; `1440px+`):** `globals.css` uses `overflow-x: hidden; overflow-x: clip;` on `html, body` so `position: sticky` headers continue working while long `@mamcet.com` emails, ticket numbers (`CF-MAM-*`), and breadcrumbs wrap safely with `min-w-0`, `break-words`, and `break-all`.
- **Responsive View Switching:** Desktop management tables (`hidden md:block` inside `overflow-x-auto`) automatically switch to touch-friendly stacked cards (`md:hidden`) under `768px`, and modals use `w-full max-w-lg mx-4 max-h-[90vh] overflow-y-auto` so submit buttons are never clipped on small screens.
- **Skeletons & Optimistic Sync:** Replaced blank loading states with `PortalDashboardSkeleton`, `TicketDetailSkeleton`, `ReportWizardSkeleton`, and `CardListSkeleton` (`src/components/ui/PageSkeleton.tsx`), paired with optimistic mutations, rollback snapshots, `router.refresh()`, and `document.visibilitychange` background re-fetching.
- **Magic-Byte Uploads & 30-Day Archive Fallback:** `/api/storage/upload` validates JPEG (`FF D8 FF`), PNG (`89 50 4E 47`), and WebP (`RIFF....WEBP`) headers before uploading to `{collegeId}/{problemId}/{before|after}/{timestamp}-{sanitizedFileName}`. When a signed URL from a purged temporary photo fails `<img>` load, `EvidenceImage` (`src/components/ui/EvidenceImage.tsx`) renders `"Evidence photo archived (30-day retention policy)"` cleanly instead of a broken image icon.

---

## 6. Key Engineering Challenges & Resolutions

| Problem Observed | Root Cause | Verified Resolution |
| :--- | :--- | :--- |
| **Upload rejected with path validation error** | Uploads lacked the exact `{collegeId}/{problemId}/before\|after/...` prefix expected by `register_problem_attachment`. | Standardized folder generation in `/api/storage/upload` + service-role storage client fallback cleanly handling `before` and `after` folders. |
| **Workflow error transitioning `RESOLVED_BY_STAFF -> AWAITING_CONFIRMATION`** | DB RPC `staff_transition_problem` accepted `IN_PROGRESS -> RESOLVED_BY_STAFF` directly (without `ACCEPTED` or redundant `AWAITING_CONFIRMATION`). | Updated `transitionSupabaseProblem` to step cleanly `SUBMITTED/REOPENED -> IN_PROGRESS -> RESOLVED_BY_STAFF` and mapped both states to UI awaiting-confirmation views. |
| **Verified Closed KPI showed `0` after confirmation** | Legacy `CLOSED`, `VERIFIED_CLOSED`, and `CONFIRMED_RESOLVED` variants weren't matched uniformly across KPI cards. | Extracted `isVerifiedClosedStatus(status, resolutionStatus, reporterConfirmation)` in `src/lib/auth.ts` and shared it across `/admin` and `/dashboard`. |
| **Electrical ceiling assets misclassified as civil repairs (`LOW`)** | Fallback analyzer matched `"ceiling"` inside `"Ceiling Fans & Lighting Bank"` against structural regex before electrical keywords. | Refactored `/api/ai/analyze-photo` (`resolveCategoryAndDomain` + `buildFallbackAnalysis`) to prioritize category & asset context first and enforce non-`LOW` severity on electrical/water hazards. |
| **Broken image icons after 30-day storage retention purge** | Direct `<img>` elements lacked `onError` recovery when temporary signed URLs expired or were purged. | Extracted `EvidenceImage.tsx` tracking `failedSrc === cleanSrc` per URL and rendering an accessible archive badge while disabling lightbox zoom on missing photos. |
| **Sequential Supabase waterfalls & stale portal counts** | Profile, reference tables, and attachment lookups awaited serially; registry updates ran fire-and-forget without awaiting re-sync. | Parallelized queries via `Promise.all` in `service.ts` and `/tickets/[id]`, prioritized `createSupabaseServiceClient()` in `/api/admin/registry` with non-blocking `audit_logs`, and awaited `loadRegistry(true)` + `router.refresh()`. |
