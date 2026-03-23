# Trade Simulator Mechanics

This document defines the rules and logic for the Trade Simulator feature within the Mock Draft Builder. This feature allows users to predict draft-day trades and dynamically mutate their personal 32-pick draft board.

## 1. Core Feature Definition

The Trade Simulator is a UI component that allows a user to construct a 2-team trade proposal. When executed, the trade updates the ownership of the associated 2026 1st-round picks on the user's local mock draft board.

## 2. Trade Parameters & Asset Scope

To maintain visual fidelity while keeping the board mechanics isolated to the 1st round, the simulator handles assets as follows:

*   **2026 1st-Round Picks:** These are the *active* assets. Trading these picks directly mutates the 32-pick draft board UI.
*   **Non-1st-Round Assets (2nd/3rd rounders, future year picks):** The UI includes buttons to add these assets to a trade proposal to make it feel realistic. However, these assets are **visual only**. They are recorded in the trade summary (e.g., "Vikings trade Pick 11 + 2027 2nd Rounder to Browns for Pick 2") but they have zero mechanical effect on the 32-pick board.
*   **Multi-Team Trades:** The simulator strictly supports **2-team trades** only. 3-team trades are out of scope for the MVP.

## 3. Dynamic Pick Ownership & Re-trading

The mock draft board tracks **dynamic pick ownership**, not just the original static draft order.

*   **Re-trading:** A user *can* trade away a pick they just acquired in a previous trade.
*   *Example:* If a user executes a trade where the Vikings acquire Pick 11 from the Browns, the system state updates so the Vikings now own Pick 11. The user can then immediately construct a new trade where the Vikings trade Pick 11 to the Cowboys.
*   This requires the application state to maintain a mapping of `current_pick_owners` that updates sequentially as trades are executed.

## 4. Reversing a Trade (Undo Logic)

There is no dedicated "Undo" button or historical trade ledger panel.

*   **Manual Reversal:** If a user executes a trade and later changes their mind, they must manually construct the reverse trade in the simulator to swap the picks back to their original owners.
*   *Example:* If a user traded Pick 3 to Team B for Pick 11, they must construct a new trade where Team B trades Pick 3 back to Team A for Pick 11.

## 5. UI Simplifications

*   **No Trade Value Meter:** The system will not include a trade value indicator (e.g., Jimmy Johnson chart). The system accepts all user-constructed trades without validation or warning regarding fairness. The focus is purely on the mechanics of swapping the picks.
