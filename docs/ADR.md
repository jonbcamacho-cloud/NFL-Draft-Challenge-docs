# Architectural Decision Record (ADR)

This document formalizes the architectural decisions and system constraints for the MVP build of the NFL Draft Challenge.

## 1. Data Management & Synchronization

### Decision 1: Relational Data Model (Retired Hybrid Approach)
*   **Context:** The initial plan used static JSON for draft order and prospects, and Supabase for user data. This created synchronization risks and referential integrity issues.
*   **Decision:** The system uses a fully relational PostgreSQL model in Supabase. `draft-order.json` and `prospects.json` are used strictly as seed files during setup.
*   **Rationale:** Allows the Admin to update the draft order dynamically (via pre-draft trades) without a code deployment. Ensures users can only select valid `prospect_id`s.
*   **Status:** Locked.

### Decision 2: Client Payload Optimization
*   **Context:** Sending 150+ prospects with full scouting reports as a single JSON payload is too heavy for mobile.
*   **Decision:** Utilize Next.js Server Components to fetch only necessary list data (e.g., top 50 available players).
*   **Rationale:** Detailed scouting reports are lazy-loaded or fetched on-demand when a user clicks a player's context card, drastically reducing Time to Interactive (TTI).
*   **Status:** Locked.

## 2. The "Commish" Admin Panel

### Decision 3: Admin Security & Data Entry
*   **Context:** The live draft requires a secure, real-time entry point.
*   **Decision:** The Admin role is secured via Supabase Row Level Security (RLS) tied to a specific Admin User UUID.
*   **Rationale:** Ensures only the authenticated Admin can write to the `actual_draft_results` table.
*   **Status:** Locked.

### Decision 4: Correcting Mistakes & Fallbacks
*   **Context:** The Admin makes a typo or loses connection.
*   **Decision:** The Admin UI includes an "Edit Pick" function that triggers a score recalculation for that slot. If the Admin goes offline, the live broadcast simply freezes for all users until reconnection.
*   **Rationale:** Prioritizes data accuracy over complex distributed handoff systems for MVP.
*   **Status:** Locked.

## 3. League & Social Logic

### Decision 5: One Master Draft per User
*   **Context:** Handling user submissions across multiple leagues.
*   **Decision:** A user creates exactly one master mock draft. When they join multiple leagues, that single draft is entered into all of them.
*   **Rationale:** Drastically reduces UI complexity and database relationships.
*   **Status:** Locked.

### Decision 6: Draft Visibility & Locking
*   **Context:** Preventing users from copying competitors' drafts.
*   **Decision:** Mocks are strictly hidden until the Admin flips a global "Lock All Drafts" toggle (stored in a `system_settings` table).
*   **Rationale:** Ensures competitive integrity. Once locked, the UI reveals a "League View" to browse all submissions.
*   **Status:** Locked.

## 4. Scope Constraints (Non-Negotiable for MVP)

*   **Compensatory Picks:** Out of scope. The system is strictly 32 slots (Round 1 only).
*   **Data Licensing:** The app is a private, friends-only tool for the current season, mitigating immediate proprietary data concerns.
*   **Stress Testing:** Large-scale concurrent load testing is out of scope for the friends-and-family MVP.

## 5. Trade Simulator Logic

### Decision 7: Trade Mechanics & Scope
*   **Context:** Handling user-predicted trades and board mutation.
*   **Decision:** The simulator supports 2-team trades with dynamic pick ownership (allowing re-trading of acquired picks). Non-1st-round assets are visual-only. Undoing a trade requires manual reversal.
*   **Rationale:** Balances realism (visual assets, re-trading) with MVP development velocity (no complex ledger, no 3-team algorithms, no trade value chart).
*   **Status:** Locked.
