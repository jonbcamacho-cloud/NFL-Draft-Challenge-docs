# NFL Draft Challenge (MVP)

A professional-grade, mobile-responsive web application for hosting private NFL Draft Mock Draft competitions. Users create mock drafts for Round 1, join leagues with friends, and compete for points based on real-time draft results managed by a "Commish" (Admin).

## Core Technical Stack

*   **Framework:** Next.js 14+ (App Router, Server Components)
*   **Language:** TypeScript (Strict Mode)
*   **Styling:** Tailwind CSS + Shadcn/UI (Theme: Dark/Professional)
*   **Backend/Auth:** Supabase (PostgreSQL, Auth, Real-time Subscriptions)
*   **Deployment:** Vercel (CI/CD via GitHub)

## System Architecture

The project is structured as a modular monorepo:

*   `/src/app` (App Shell): Routing, Layout, Authentication flows, and Global State.
*   `/src/components/draft` (Draft Engine): The UI for the 1-32 pick board, player search/filter, and scouting context cards. Includes the Trade Simulator UI.
*   `/src/lib/game-engine` (Scoring & Logic): TypeScript functions executing the official mutually exclusive scoring rules and real-time leaderboard calculations.
*   `/src/data` (Seed Data): JSON files (`prospects.json`, `draft-order.json`) used *only* for initial database seeding.

### Key Architectural Decisions (Locked)

1.  **Fully Relational Data Model:** Moving away from static JSON at runtime. Prospect and Draft Order data live in Supabase tables. User picks reference `prospect_id` via foreign keys to ensure data integrity.
2.  **Server-Side Rendering:** Next.js Server Components handle the initial data fetch (e.g., top 50 available players) to minimize mobile payload size. Full scouting reports are lazy-loaded on demand.
3.  **Real-Time Admin Updates:** The "Commish" updates the official draft order and actual picks via a secure Admin UI (protected by Supabase RLS). Changes broadcast instantly to all connected clients via Supabase real-time subscriptions.
4.  **Single Master Draft:** A user creates *one* master mock draft. That single draft is entered into every league the user joins, simplifying the UI and database schema.
5.  **Hidden Submissions:** All mock drafts are hidden from other league members until the Commish locks the system. Once locked, a "League View" unlocks to see competitors' boards.

## The Game Engine (Scoring)

The scoring engine evaluates each of the 32 pick slots using a two-layer system: a mutually exclusive Core tier, and an independent Stacking Bonus tier.

For full scoring logic, including tie-breakers and leaderboard calculations, see [docs/SCORING_ENGINE.md](docs/SCORING_ENGINE.md).

## Trade Simulator (TBD)

The Mock Draft Builder includes a Trade Simulator allowing users to predict trades and mutate their personal draft board. 

**Status:** Architecture pending final definition of the following rules:
*   [ ] Asset Scope (Are non-1st-round assets visual-only or excluded?)
*   [ ] Multi-Team Trades (Are 3-team trades supported?)
*   [ ] Undo Mechanism (Ledger vs. Manual Reverse)
*   [ ] Re-trading (Can a user trade a pick they just acquired?)
*   [ ] Value Meter (Is a trade value indicator shown?)

## Database Schema (MVP)

| Table | Key Columns | Notes |
| :--- | :--- | :--- |
| `prospects` | `id`, `name`, `position`, `school`, `grades` | Seeded from JSON; read-only at runtime. |
| `draft_order` | `pick`, `team_id`, `needs`, `notes` | Editable by Commish; real-time subscribed. |
| `profiles` | `user_id`, `username` | Extends Supabase Auth. |
| `leagues` | `id`, `name`, `invite_code`, `owner_id` | Created by any user. |
| `league_members` | `league_id`, `user_id` | Join table. |
| `mock_draft_picks` | `user_id`, `pick_slot`, `prospect_id`, `predicted_team_id` | One row per slot per user. |
| `actual_draft_results` | `pick_slot`, `prospect_id`, `actual_team_id` | Written only by Admin (RLS enforced). |
| `system_settings` | `drafts_locked` (bool) | Global state flag controlled by Commish. |

## Implementation Roadmap

*   **Week 1:** Infrastructure setup (Next.js, Supabase, Shadcn). Data ingestion and database seeding.
*   **Week 2:** User Authentication & Database Schema implementation.
*   **Week 3:** Build the "Mock Draft" UI (The Builder & Trade Simulator).
*   **Week 4:** Build League Management & Invitations.
*   **Week 5:** Code the Scoring Engine & Admin "Live Entry" Panel.
*   **Week 6:** UX/UI Polish & Mobile Optimization.
*   **Week 7:** Launch.
