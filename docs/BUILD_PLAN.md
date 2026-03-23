# NFL Draft Challenge — Build Plan

This document defines the phased implementation plan for the NFL Draft Challenge MVP. Phases are sequential and gate-based: a phase is not considered complete until all deliverables are verified and the acceptance criteria are met. No phase may begin until the previous phase is closed.

---

## Phase 0 — Foundation & Infrastructure

**Goal:** Establish a production-grade local and cloud development environment. Nothing user-facing is built in this phase.

### Deliverables
- [ ] Next.js 15 project initialized with TypeScript strict mode
- [ ] Tailwind CSS v4 + Shadcn/UI configured with dark/professional theme
- [ ] Supabase project provisioned (development org + project)
- [ ] Supabase local dev environment configured (`supabase init`, CLI linked)
- [ ] Environment variable structure established (`.env.local`, `.env.local.example`)
- [ ] Supabase SSR client helpers in place (`/src/lib/supabase/client.ts`, `server.ts`)
- [ ] Git repository initialized with a clean initial commit
- [ ] Vercel project created and linked to GitHub repo (auto-deploy on `main`)
- [ ] Project deploys to Vercel with zero errors

### Acceptance Criteria
- `npm run dev` starts without errors
- `npm run build` passes cleanly
- App is live on a Vercel preview URL
- Supabase local stack starts with `supabase start`

### Status: ✅ Complete

---

## Phase 1 — Data Layer

**Goal:** Establish the full relational database schema, seed data, and migration pipeline. This is the single source of truth for all subsequent phases.

### Deliverables
- [ ] All tables created via Supabase migration files (never manual SQL):
  - `prospects` — `id`, `name`, `position`, `side_of_ball`, `school`, `grade`, `notes`
  - `teams` — `id`, `name`, `abbreviation`, `division`
  - `draft_order` — `pick_slot`, `team_id` (FK), `needs`, `notes`
  - `profiles` — `user_id` (FK → auth.users), `username`, `avatar_url`
  - `leagues` — `id`, `name`, `invite_code`, `owner_id` (FK → profiles)
  - `league_members` — `league_id` (FK), `user_id` (FK), composite PK
  - `mock_draft_picks` — `user_id` (FK), `pick_slot`, `prospect_id` (FK), `predicted_team_id` (FK)
  - `actual_draft_results` — `pick_slot`, `prospect_id` (FK), `actual_team_id` (FK)
  - `system_settings` — `key`, `value` (stores `drafts_locked` boolean)
- [ ] Row Level Security (RLS) enabled on every table — default deny, explicit allow policies
- [ ] `actual_draft_results` write policy restricted to Admin UUID only
- [ ] Seed scripts written for `teams`, `prospects`, and `draft_order` from JSON source files
- [ ] JSON seed files created: `src/data/prospects.json`, `src/data/draft-order.json`
- [ ] Migration successfully runs on both local and remote Supabase environments
- [ ] `profiles` row auto-created on user sign-up via database trigger

### Acceptance Criteria
- `supabase db reset` runs cleanly and seeds all reference data
- All tables visible in Supabase Studio with correct data
- RLS blocks unauthenticated reads on all protected tables
- Admin-only write on `actual_draft_results` verified

---

## Phase 2 — Authentication & Identity

**Goal:** Implement end-to-end auth flows. Users can sign up, log in, and maintain a session. Protected routes are enforced at the middleware level.

### Deliverables
- [ ] Supabase Auth enabled (email/password provider for MVP)
- [ ] Next.js middleware protecting all routes under `/app/*`, `/draft/*`, `/league/*`
- [ ] Public routes: `/`, `/login`, `/signup`
- [ ] Sign up flow — creates Supabase auth user + triggers `profiles` row creation
- [ ] Login / logout flows
- [ ] Session persistence via Supabase SSR cookie handling
- [ ] Auth state accessible in both Server and Client Components
- [ ] Basic profile page (`/profile`) — username display only

### Acceptance Criteria
- Unauthenticated users are redirected to `/login` when hitting protected routes
- Sign-up creates both an auth user and a `profiles` row
- Session persists across page refreshes
- Logout clears the session and redirects to `/`

---

## Phase 3 — Mock Draft Builder

**Goal:** The core product. A user can build, save, and edit their personal 32-pick mock draft. This is the highest-complexity phase and must be fully functional before any social features are added.

### Deliverables

#### 3a — Draft Board (Read)
- [ ] `/draft` route — Server Component fetches the 32-slot draft order from Supabase
- [ ] 32-pick board renders with current `draft_order` team ownership (respects any pre-draft trades entered by Admin)
- [ ] Each slot shows: pick number, team logo/name, current player assignment (or empty state)
- [ ] If user has an existing draft, it is loaded and displayed

#### 3b — Player Search & Assignment
- [ ] Player search panel — Server-side filtered list (top 50 by default, paginated/searched on demand)
- [ ] Each player card shows: name, position, school, side of ball, grade
- [ ] Clicking a player slot opens the search panel filtered to that slot
- [ ] Selecting a player assigns them to the slot and saves to `mock_draft_picks`
- [ ] A player already assigned to another slot is visually marked as taken and cannot be double-assigned
- [ ] Scouting detail card lazy-loaded on player card expand (does not block initial render)

#### 3c — Trade Simulator
- [ ] Trade Simulator UI accessible from the draft board
- [ ] User selects 2 teams and the 1st-round picks to swap
- [ ] Non-1st-round assets (future picks, 2nd/3rd rounders) are addable as visual-only items in the trade summary
- [ ] On trade confirmation: `draft_order` pick ownership updates in local state immediately
- [ ] Trade history log displayed on the board (e.g., "Pick 3 → Eagles via trade")
- [ ] Manual reversal: user can construct the inverse trade to undo
- [ ] Re-trading supported: acquired picks can be included in a subsequent trade

#### 3d — Draft Locking
- [ ] Draft board checks `system_settings.drafts_locked` on load
- [ ] When locked: board is read-only, no edits permitted, user sees lock state indicator
- [ ] When unlocked: full editing is permitted

### Acceptance Criteria
- A user can fill all 32 slots with unique players and the draft persists on refresh
- The trade simulator correctly mutates pick ownership on the board
- A locked board cannot be edited (verified at both UI and RLS levels)
- Initial board render does not load full scouting data (confirmed via Network tab)

---

## Phase 4 — League Management

**Goal:** Users can create leagues, invite friends via a shareable code, and join existing leagues. The social layer that ties individual drafts into a competition.

### Deliverables
- [ ] `/league/create` — user creates a league, generates a unique invite code
- [ ] `/league/join` — user enters an invite code to join a league
- [ ] `/league/[id]` — league home page showing members list
- [ ] A user's master draft is automatically entered into all leagues they belong to
- [ ] League owner can see all members
- [ ] **Hidden submissions:** member drafts are not visible to other members until `drafts_locked = true`
- [ ] **League View (post-lock):** once locked, `/league/[id]` reveals all member draft boards for browsing

### Acceptance Criteria
- Invite code correctly adds user to the league's `league_members` table
- Member drafts are not queryable by other members before the lock (verified at RLS level, not just UI)
- Post-lock League View renders all member picks correctly

---

## Phase 5 — Admin (Commish) Panel

**Goal:** The Commish has a secure, dedicated interface to manage the live draft. This is the operational backbone of the live event.

### Deliverables
- [ ] `/admin` route — accessible only to the Admin UUID (enforced in middleware + RLS)
- [ ] Pre-draft: Admin can edit `draft_order` team assignments (to reflect real pre-draft trades)
- [ ] Live entry: Admin enters actual picks into `actual_draft_results` pick-by-pick
- [ ] Edit Pick: Admin can correct a previously entered pick; triggers score recalculation for that slot
- [ ] Draft Lock toggle: Admin can flip `system_settings.drafts_locked` to `true` (one-way for MVP)
- [ ] All Admin writes broadcast via Supabase Realtime to all connected clients

### Acceptance Criteria
- Non-admin users receive a 403/redirect when accessing `/admin`
- Entering a pick updates the leaderboard in real time for a connected test client
- Editing a pick correctly recalculates affected scores
- Lock toggle makes all draft boards read-only immediately

---

## Phase 6 — Scoring Engine & Leaderboard

**Goal:** Implement the full scoring logic and a live leaderboard. The game becomes real.

### Deliverables
- [ ] Scoring engine implemented as pure TypeScript functions in `/src/lib/game-engine/`
  - `scorePick()` — evaluates one pick slot against the actual result, returns core + bonus breakdown
  - `scorePlayersDraftedBonus()` — calculates the tiered bonus for total players included in the round
  - `scoreDraft()` — runs all 32 slots and returns a full score summary per user
- [ ] Unit tests written for all scoring functions covering edge cases
- [ ] Leaderboard page `/league/[id]/leaderboard` — displays: Rank, Total Score, Pick Points, Players Drafted (X/32 + bonus), Max Potential Score
- [ ] Leaderboard updates in real time as Admin enters picks (Supabase Realtime subscription)
- [ ] Tie-breaker logic implemented and reflected in rank ordering
- [ ] Max Potential Score recalculates after each new pick is entered

### Acceptance Criteria
- All scoring unit tests pass
- Exact Match (7 pts) + trade bonus (2) + side of ball (1) + college (1) = 11 confirmed via test
- Leaderboard rank updates within 2 seconds of Admin entering a pick on a local network
- Tie-breaking cascade correctly orders tied users

---

## Phase 7 — Polish & Pre-Launch

**Goal:** Harden the application for real users. No new features — only quality, reliability, and experience.

### Deliverables
- [ ] Mobile responsiveness audit — draft board, leaderboard, and league views all usable on 375px viewport
- [ ] Loading states and skeleton screens on all async data fetches
- [ ] Empty states for all list views (no draft, no league members, no results yet)
- [ ] Error boundaries on critical UI sections (draft board, leaderboard)
- [ ] `layout.tsx` and `metadata` updated with correct app name, description, favicon
- [ ] All placeholder/template content removed from the codebase
- [ ] Environment variables documented in `.env.local.example`
- [ ] Final `npm run build` passes with zero errors and zero TypeScript errors
- [ ] Production Supabase project provisioned (separate from dev) with migrations applied
- [ ] Vercel production environment variables set
- [ ] Smoke test: full user journey completed on production URL

### Acceptance Criteria
- App is fully usable on a mobile device
- `npm run build` is clean
- Full end-to-end flow works on the production Vercel URL: sign up → create draft → join league → admin enters picks → leaderboard updates
