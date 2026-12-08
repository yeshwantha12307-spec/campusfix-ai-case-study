<!-- Animated Hero Header -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1B3D,55:162B57,100:A6192E&height=210&section=header&text=CampusFix%20AI&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=AI-Powered%20Institutional%20Facility%20Problem%20Resolution%20Portal%20%E2%80%A2%20MAMCET%20IT&descSize=16&descAlignY=62&animation=fadeIn" width="100%" alt="CampusFix AI Animated Banner" />

  <a href="https://campus-fix-woad.vercel.app">
    <img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&weight=600&size=18&duration=2600&pause=900&color=A6192E&center=true&vCenter=true&width=780&lines=Gemini+2.5+Flash+Vision+Auto-Fill+%26+Domain+Triage;60-Generation+Genetic+Algorithm+Technician+Routing;Non-Negotiable+Reporter-Verified+Ticket+Closure;Strict+%40mamcet.com+RBAC+%2B+20-Table+Supabase+PostgreSQL" alt="CampusFix AI Key Engineering Highlights" />
  </a>

  <br />

  <!-- Badges -->
  <a href="https://campus-fix-woad.vercel.app" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/LIVE_DEMO-campus--fix--woad.vercel.app-A6192E?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Next.js_16-0B1B3D?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/TypeScript_5-162B57?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS_v4-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Supabase_PostgreSQL-064E3B?style=for-the-badge&logo=supabase&logoColor=34D399" alt="Supabase PostgreSQL" />
  <img src="https://img.shields.io/badge/Gemini_2.5_Vision-4A154B?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini 2.5 Flash" />

  <br /><br />

  <!-- Quick-Jump Navigation -->
  <p>
    <a href="#live-walkthrough"><b>Live Walkthrough</b></a> &nbsp;•&nbsp;
    <a href="#system-architecture"><b>System Architecture</b></a> &nbsp;•&nbsp;
    <a href="#features"><b>Visual Tour &amp; Features</b></a> &nbsp;•&nbsp;
    <a href="#making-of-blueprint"><b>Making-Of Blueprint</b></a>
  </p>
</div>

---

## Live Walkthrough

**CampusFix AI** is the production institutional facility & IT infrastructure problem resolution platform built for **M.A.M. College of Engineering & Technology (MAMCET) — Department of Information Technology**. Every complaint flows from AI-assisted multimodal photo intake through cross-department automated routing, Genetic Algorithm batch dispatch scheduling, after-work proof upload, and exclusive **reporter-verified sign-off** before closure.

> [!NOTE]
> Drop a recorded screen walkthrough GIF at `./assets/demo.gif` to animate the live product preview below. Once added, GitHub renders the full workflow automatically inside this README.

<div align="center" id="live-walkthrough">
  <img src="./assets/demo.gif" width="92%" alt="CampusFix AI Live Walkthrough Preview (Place walkthrough recording at ./assets/demo.gif)" />
</div>

---

## System Architecture

<div align="center" id="system-architecture">
  <img src="./assets/architecture.svg" width="100%" alt="CampusFix AI Animated System Architecture SVG" />
</div>

<br />

<details>
<summary><b>Click to expand Core Engineering Pillars (Security, State &amp; Data Flow, Performance, Mobile UX, Deployment)</b></summary>
<br />

| Engineering Pillar | Architectural Implementation |
| :--- | :--- |
| **Security & Dual-Layer RBAC** | `src/proxy.ts` and API handlers enforce verified `@mamcet.com` sessions (Google Workspace OAuth via Supabase SSR + Web-Crypto HMAC-SHA256 fallback cookie). A strict 2-portal boundary isolates `ADMIN` (`/admin`, single allowlisted IT Admin email) from `STUDENT` / `FACULTY` Reporters (`/dashboard`, `/report`). Only the original reporter can invoke `/api/tickets/confirm` to mark `CONFIRMED` or `REOPENED`. |
| **Data & State Flow** | Normalized **20-table Supabase PostgreSQL schema** with Row-Level Security (`RLS`), SECURITY DEFINER workflow RPCs (`submit_campus_problem`, `staff_transition_problem`, `register_problem_attachment`), and an Admin CRUD Registry API (`/api/admin/registry`) prioritizing `createSupabaseServiceClient()` with non-blocking `audit_logs` and soft deactivation (`is_active = false`, `status = 'RETIRED'`). |
| **Multimodal AI & Evolutionary Dispatch** | Uploading a complaint photo in `/report` calls `/api/ai/analyze-photo` (`gemini-2.5-flash` JSON vision + priority-ordered fallback heuristic) to auto-fill title, description, and severity without blocking manual edits. On `/admin`, `optimizeDispatchScheduleGA` evolves a 40-chromosome population across 60 generations optimizing SLA urgency, specialty match, inter-floor travel, and workload standard deviation. |
| **Performance & Sync UX** | Independent Supabase reference/attachment/profile lookups run concurrently via `Promise.all`. Portals render layout-matched skeletons (`PortalDashboardSkeleton`, `TicketDetailSkeleton`, `ReportWizardSkeleton`, `CardListSkeleton`), perform optimistic UI updates with rollback, and silently re-sync via `document.visibilitychange` + `router.refresh()`. |
| **Storage Lifecycle & Magic-Byte Safety** | Uploads validate binary magic bytes (JPEG, PNG, WebP) under a 5 MB ceiling, write strictly to `{collegeId}/{problemId}/{before\|after}/{timestamp}-{sanitizedFileName}` in the private `ticket-attachments` bucket, resolve via signed URLs, and degrade gracefully with `EvidenceImage` (`"Evidence photo archived (30-day retention policy)"`) when purged. |
| **Mobile UX & Production Hosting** | Responsive from `360px` mobile to `1440px+` desktop using `overflow-x: clip` (preserving sticky navigation), responsive table-to-card breakpoints (`hidden md:block` / `md:hidden`), enlarged proof lightboxes (`max-h-[90vh] overflow-y-auto`), and continuous GitHub-linked Vercel deployment (`https://campus-fix-woad.vercel.app`). |

</details>

---

<h2 id="features">Visual Tour &amp; Core Features</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/01-hero-landing-desktop.png">
        <img src="./screenshots/01-hero-landing-desktop.png" width="100%" alt="MAMCET CampusFix AI Institutional Landing Page" />
      </a>
      <br />
      <b>01. Institutional Hero &amp; Department Showcase (<code>/</code>)</b><br />
      MAMCET Navy (<code>#0B1B3D</code>) and Crimson (<code>#A6192E</code>) landing experience featuring a 1.8s session-scoped crest intro reveal, IT Department workflow topology, facility zones (Labs 1–3, Classrooms 1–3, Restrooms, Handwash Points), and sticky navigation drawer.
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/02-auth-sso-portal.png">
        <img src="./screenshots/02-auth-sso-portal.png" width="100%" alt="MAMCET Google Workspace SSO and Institutional Login" />
      </a>
      <br />
      <b>02. Strict <code>@mamcet.com</code> Workspace SSO (<code>/login</code>)</b><br />
      Dual authentication supporting Supabase Google OAuth and credential sign-in/signup with domain verification, automatic Student (batch-digit regex) vs. Faculty inference, and zero self-assignable admin escalation.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/03-report-wizard-ai-autofill.png">
        <img src="./screenshots/03-report-wizard-ai-autofill.png" width="100%" alt="6-Step Problem Reporting Wizard with Gemini Vision Auto-Fill" />
      </a>
      <br />
      <b>03. 6-Step Wizard &amp; Gemini Vision Auto-Fill (<code>/report</code>)</b><br />
      Location-driven hierarchy selector (Floor &rarr; Room &rarr; Asset &rarr; Category) with top-mounted camera/file capture that calls <code>/api/ai/analyze-photo</code> to auto-fill problem title, technical description, and realistic severity before cross-team routing.
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/04-reporter-dashboard.png">
        <img src="./screenshots/04-reporter-dashboard.png" width="100%" alt="Student and Faculty Reporter Dashboard" />
      </a>
      <br />
      <b>04. Reporter Dashboard &amp; Sign-Off Queue (<code>/dashboard</code>)</b><br />
      Personalized KPI cards, compact multi-stage progress bars, and prominent <i>Action Required</i> verification cards where only the original reporter can inspect after-work proof and click <b>Verify &amp; Close</b> or <b>Reopen</b>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/05-admin-command-ga-scheduler.png">
        <img src="./screenshots/05-admin-command-ga-scheduler.png" width="100%" alt="Admin Command Portal and Genetic Algorithm Dispatch Optimizer" />
      </a>
      <br />
      <b>05. Admin Command &amp; GA Dispatch Optimizer (<code>/admin</code>)</b><br />
      Operational KPI command deck, 3-bucket complaint queues (<i>Pending</i>, <i>Awaiting Confirmation</i>, <i>Verified Closed</i>), and a live <b>Genetic Algorithm Batch Scheduler</b> evolving optimal technician routes and SLA risk reduction metrics.
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/06-campus-registry-incharge.png">
        <img src="./screenshots/06-campus-registry-incharge.png" width="100%" alt="Campus Rooms, Assets and Maintenance In-Charge Registry" />
      </a>
      <br />
      <b>06. Campus Rooms, Assets &amp; In-Charge Registry (<code>/admin</code>)</b><br />
      Live database manager for IT Block floors, classrooms/labs, equipment assets (PCs, projectors, fans/lights, plumbing fixtures), maintenance teams, and priority-ranked category routing rules synchronized instantly with <code>/report</code>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="./screenshots/07-ticket-evidence-timeline.png">
        <img src="./screenshots/07-ticket-evidence-timeline.png" width="100%" alt="Ticket Detail Side-by-Side Before and After Evidence Comparison" />
      </a>
      <br />
      <b>07. Side-by-Side Proof, Lightbox &amp; Audit Trail (<code>/tickets/[id]</code>)</b><br />
      Immutable status audit trail, internal vs. public comments, side-by-side Before/After evidence zoom lightbox, and graceful 30-day archive fallback badges via <code>EvidenceImage</code> when storage links expire.
    </td>
    <td width="50%" valign="top">
      <a href="./screenshots/08-mobile-responsive-360px.png">
        <img src="./screenshots/08-mobile-responsive-360px.png" width="100%" alt="360px Mobile Responsive Layout with Zero Overflow" />
      </a>
      <br />
      <b>08. Cross-Device Responsive UX (<code>360px</code> &rarr; <code>1440px+</code>)</b><br />
      Adaptive card queues replacing desktop tables below <code>768px</code>, word-wrapped institutional emails and ticket IDs, scrollable full-height modals, skeleton loading states, and zero horizontal overflow.
    </td>
  </tr>
</table>

---

<h2 id="making-of-blueprint">Making-Of Blueprint &amp; Documentation</h2>

Explore how **CampusFix AI** was architected, refined through production bug fixes, and structured for reproducible AI-assisted engineering:

| Document | Purpose | Inside |
| :--- | :--- | :--- |
| [**HOW-WE-MADE.md**](./HOW-WE-MADE.md) | **End-to-End Engineering Journal** | Brand color tokens, 2-portal RBAC boundary, 20-table DB/RLS model, Gemini Vision + GA optimizer architecture, mobile responsiveness rules, and Problem &rarr; Fix log |
| [**PROMPTS.md**](./PROMPTS.md) | **Structured AI Prompt Playbook** | Complete 0-to-production prompt sequence covering schema & auth, landing choreography, AI reporting wizard, Admin GA scheduler, Campus Registry, and perf polish |
| [**PSEUDOCODE.md**](./PSEUDOCODE.md) | **Core Algorithm & Flow Blueprints** | Plain-language pseudocode for 2-portal role inference, Gemini Vision fallback heuristics, GA chromosome fitness evolution, magic-byte upload governance, and optimistic UI sync |
| [**GIT_PUBLISH_COMMANDS.txt**](./GIT_PUBLISH_COMMANDS.txt) | **Screenshot Checklist &amp; Publish Guide** | Exact 10-shot capture checklist (`360px` &amp; `1440px`), GIF walkthrough notes, and standalone GitHub push commands |

---

<!-- Animated Footer -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:A6192E,50:162B57,100:0B1B3D&height=115&section=footer&text=MAMCET%20IT%20Department%20%E2%80%A2%20Science%20is%20about%20knowing,%20Engineering%20is%20about%20doing&fontSize=14&fontColor=E2E8F0&fontAlignY=68" width="100%" alt="CampusFix AI Animated Footer" />
</div>
