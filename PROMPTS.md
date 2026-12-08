# AI Build & Refinement Prompt Playbook — CampusFix AI

This structured prompt playbook reconstructs the end-to-end engineering workflow behind **CampusFix AI** (`campusfix-ai`), organized sequentially from architectural foundation through feature implementation, AI optimization, and production hardening.

---

## Prompt 0 — Architectural Brief & Constraints

> Build **CampusFix AI**, an institutional facility and IT infrastructure problem resolution platform for **M.A.M. College of Engineering & Technology (MAMCET) — Department of Information Technology** using Next.js 16 App Router, React 19, TypeScript, Tailwind CSS v4, and Supabase PostgreSQL + Storage.
>
> Core constraints:
> 1. **Domain & RBAC Isolation:** Restrict access strictly to `@mamcet.com` email accounts across Google OAuth and email/password flows. Enforce a clean **2-Portal Model**: `ADMIN` (`/admin`) vs. Reporter (`STUDENT` / `FACULTY` on `/dashboard` and `/report`).
> 2. **Department Decoupling:** Route issues using database-driven location hierarchies and routing rules (*Problem Department ≠ Responsible Team*).
> 3. **Non-Negotiable Verification Gate:** Administrators must submit resolution notes plus a mandatory after-work photo before requesting verification. Only the original reporter can confirm closure (`CONFIRMED`) or reopen (`REOPENED`).
> 4. **Visual Identity:** Institutional Navy (`#0B1B3D`), Crimson (`#A6192E`), Slate Light (`#F8FAFC`), dot-matrix blueprint grids, and accessible reduced-motion support.

---

## Prompt 1 — Database Schema, RLS Policies & Service Layer

> Design the PostgreSQL schema in `supabase/schema.sql` with Row-Level Security covering:
> - Institutional hierarchy (`colleges`, `departments`, `buildings`, `floors`, `locations`, `assets`)
> - Categories & intelligent routing (`problem_categories`, `location_category_mappings`, `problem_types`, `responsible_teams`, `routing_rules`)
> - Ticket workflow & governance (`users`, `problems`, `problem_assignments`, `problem_status_history`, `problem_comments`, `attachments`, `reporter_confirmations`, `audit_logs`, `notifications`)
>
> Build a resilient server service layer (`src/lib/supabase/service.ts` + `src/lib/server-db.ts` fallback) that resolves UUIDs seamlessly, fetches reference bundles concurrently via `Promise.all`, maps dual-status flags (`resolutionStatus`, `reporterConfirmation`), and generates short-lived signed URLs for private bucket attachments.

---

## Prompt 2 — Institutional Authentication, Single-Admin Allowlist & Proxy Guard

> Implement authentication and route protection across `src/lib/auth.ts`, `src/lib/session.ts`, `src/lib/auth-server.ts`, `src/app/auth/callback/route.ts`, `src/app/api/auth/*`, and `src/proxy.ts`:
> - Configure an explicit single-admin email allowlist (`ADMIN_EMAILS`) that maps to `IT_ADMIN` in Supabase `public.users`.
> - Automatically infer `'STUDENT'` when the `@mamcet.com` local-part contains batch digits and `'FACULTY'` otherwise; remove any public role dropdown that could escalate privileges during registration.
> - Support Google Workspace OAuth callback syncing + email/password sign-in via Supabase SSR cookies and a Web-Crypto HMAC-SHA256 fallback cookie (`campusfix_auth_session`).
> - Protect `/admin`, `/api/admin/*`, `/dashboard`, and `/report` inside `src/proxy.ts` with automatic portal redirects and strict `401`/`403` JSON enforcement on protected API routes.

---

## Prompt 3 — Institutional Landing Page, Motion & Shared Shell

> Build the MAMCET homepage (`src/app/page.tsx`) and shared navigation components (`Header.tsx`, `Footer.tsx`, `IntroAnimation.tsx`, `ScrollReveal.tsx`):
> - Include a subtle `1.8s` opening reveal (`IntroAnimation`) gated via `sessionStorage` displaying MAMCET Crest &rarr; College Name &rarr; Department of IT.
> - Compose `HeroSection`, `DepartmentSection` (showing the 3-step infrastructure & triage topology), `FacilitiesSection` (Ground Floor Labs 1–3, First Floor Classrooms 1–3, Utility Zones), `HowItWorksSection`, and `ReportCtaBanner`.
> - Build a responsive sticky `Header` with session sync, mobile slide-out drawer navigation, active hash tracking, and quick portals tailored to the signed-in role.

---

## Prompt 4 — 6-Step Reporting Wizard & Multimodal Gemini Vision Auto-Fill

> Create `/report` (`src/app/report/page.tsx`) and `POST /api/ai/analyze-photo`:
> - Structure the reporting wizard in 6 location-driven stages: Floor & Room &rarr; Registered Asset (or general facility) &rarr; Category & Issue Type &rarr; Top-mounted Camera/File Photo Upload + Editable Details &rarr; AI Triage Review &rarr; Confirmation Receipt.
> - Move photo capture above Title and Description; on file selection, call `/api/ai/analyze-photo`.
> - Inside `/api/ai/analyze-photo`, invoke Gemini Vision (`gemini-2.5-flash`) with a structured JSON prompt referencing the actual visual hazard alongside `locationName`, `assetName`, and `categoryName`.
> - Implement a deterministic contextual fallback (`resolveCategoryAndDomain` + `buildFallbackAnalysis`) that prioritizes explicit category and asset metadata ahead of generic structural regexes, enforcing non-`LOW` severity on electrical and active water-leakage hazards.

---

## Prompt 5 — Secure Evidence Storage, Signed URLs & Archive Resilience

> Build `/api/storage/upload` and a shared `<EvidenceImage />` component:
> - Enforce JPEG/PNG/WebP validation using both MIME type and binary file magic-byte signatures, capped at 5 MB.
> - Store files strictly at `{collegeId}/{problemId}/{before|after}/{timestamp}-{sanitizedFileName}` inside the private `ticket-attachments` Supabase Storage bucket, falling back to `createSupabaseServiceClient()` when storage policies require elevated server write permissions.
> - In `<EvidenceImage />`, attach an `onError` handler keyed by `src` so purged/expired 30-day evidence photos display an `"Evidence photo archived (30-day retention policy)"` badge rather than broken image placeholders.

---

## Prompt 6 — Reporter Dashboard, Ticket Detail & Verification Enforcement

> Build `/dashboard`, `/track`, and `/tickets/[id]`, backed by `/api/tickets`, `/api/tickets/[id]`, `/api/tickets/[id]/comments`, and `/api/tickets/confirm`:
> - Show reporters live progress steppers, awaiting-confirmation action cards with resolution notes and proof thumbnails, and search lookup on `/track`.
> - Enforce on `/api/tickets/confirm` that only the matching `reporterId` or `reporterEmail` can confirm satisfaction (`CONFIRMED`) or reopen (`REOPENED`) with mandatory feedback.
> - Build `/tickets/[id]` with dual-status governance callouts, side-by-side Before/After photo comparison with clickable zoom lightboxes, AI triage metadata, internal vs. public comments, and a real-time audit trail.

---

## Prompt 7 — Admin Operations Command & Genetic Algorithm Dispatch Scheduler

> Implement `src/lib/scheduler/geneticScheduler.ts`, `POST /api/admin/optimize-schedule`, and `/admin`:
> - Create `optimizeDispatchScheduleGA(tickets, technicians, options)` to evolve `{ technicianIndex, orderWeight }` chromosomes over 60 generations (40-chromosome population with domain warm-start, tournament selection, crossover, mutation, and 2-elite preservation).
> - Maximize SLA urgency compliance, technician specialty match, inter-floor travel minimization (`totalTravelFloors`), and workload standard deviation balance (`workloadBalanceScore`), computing `slaRiskReductionPct` against a naive baseline.
> - Build the `/admin` portal with 4 KPI cards (using unified `isVerifiedClosedStatus`), search & multi-facet filters, an interactive GA Dispatch Optimizer panel, 3 separated complaint queues, an Inspect Before/After & Timeline modal, and a mandatory Resolution Proof upload modal enforcing clean workflow transitions (`SUBMITTED/REOPENED -> IN_PROGRESS -> RESOLVED_BY_STAFF`).

---

## Prompt 8 — Campus Registry & Maintenance In-Charge Manager

> Add `src/app/api/admin/registry/route.ts` and `CampusRegistryManager.tsx` inside `/admin`:
> - Restrict `GET`, `POST`, `PATCH`, and soft `DELETE` strictly to `ADMIN`, using `createSupabaseServiceClient()` first for writes and non-blocking `try/catch` around `audit_logs`.
> - Build a top-level view switcher (`Ticket Operations` vs. `Campus Rooms & In-Charge Registry`) with 3 mobile-friendly management panels: Floor & Room Directory, Room Assets Manager, and Maintenance Teams & Category Routing Rules (`routing_rules`).
> - Wire `/api/reference` and `analyzeProblemReport` in `src/lib/ai.ts` to read active DB rooms, non-retired assets, maintenance teams, and priority-ranked routing rules so admin updates immediately propagate to `/report`.

---

## Prompt 9 — Performance, Optimistic Sync & Cross-Device Refinement

> Audit and upgrade the entire UI for speed, live synchronization, and `360px -> 1440px+` layout polish:
> - Parallelize remaining sequential Supabase fetches inside `src/lib/supabase/service.ts` and `/tickets/[id]` using `Promise.all`.
> - Add `PageSkeleton.tsx` (`PortalDashboardSkeleton`, `TicketDetailSkeleton`, `ReportWizardSkeleton`, `CardListSkeleton`).
> - Add optimistic UI state updates with snapshot rollback, `router.refresh()`, awaited registry re-fetches, and `document.visibilitychange` silent re-sync listeners across all portals and `Header.tsx`.
> - Prevent horizontal overflow cleanly (`overflow-x: hidden; overflow-x: clip;`, `min-w-0`, `break-words`, `break-all`), switch tables cleanly to mobile cards below `768px`, and constrain modals to `w-full max-w-lg mx-4 max-h-[90vh] overflow-y-auto`.
