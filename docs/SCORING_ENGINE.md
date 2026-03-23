# Scoring Engine & Leaderboard Logic

This document defines the official scoring rules and leaderboard mechanics for the NFL Draft Challenge. The scoring system evaluates each user's mock draft against the official live draft results entered by the Admin.

## 1. Two-Layer Scoring System

The scoring engine evaluates each of the 32 pick slots using a two-layer system: a **Core** layer (mutually exclusive) and a **Bonus** layer (stacking).

### Layer 1: Core Scoring (Mutually Exclusive)

For each pick slot (1-32), the engine evaluates the user's prediction top-down and stops at the *first* condition that evaluates to TRUE. Only the highest applicable tier is awarded.

| Priority | Condition | Points | Description |
| :--- | :--- | :--- | :--- |
| 1 | Exact Match | **7** | Predicted the exact Player, exact Pick Number, and exact Team. |
| 2 | Right Player + Team | **5** | Predicted the Player and Team correctly, but the Pick Number was wrong (e.g., due to a real-life trade). |
| 3 | Right Player + Pick | **4** | Predicted the Player and Pick Number correctly, but the Team was wrong (a "lucky coincidence"). |
| 4 | Right Team + Position | **3** | Predicted the Team and the Position correctly, but got the specific Player wrong. |
| — | No Match | **0** | None of the above conditions were met. |

### Layer 2: Bonus Scoring (Stacking)

Bonus points are evaluated independently of the Core score and stack on top of it (or on top of a 0). All three conditions below can trigger simultaneously.

| Condition | Points | Description |
| :--- | :--- | :--- |
| Predicted Team Trade | **+2** | User predicted a trade would occur at this slot (changed the default team), and a trade *actually occurred* at this slot. Correct teams are not required; predicting the occurrence is enough. |
| Right Off/Def Side | **+1** | User correctly predicted the side of the ball (Offense/Defense) for the player drafted at this slot. |
| Right College | **+1** | User correctly predicted the college program of the player drafted at this slot. |

*Example:* A perfect prediction on a correctly called trade slot yields: 7 (Core) + 2 (Trade Bonus) + 1 (Off/Def) + 1 (College) = **11 points**.

## 2. The "Players Drafted" Bonus

A final bonus is awarded based on how many of the 32 specific players the user included in their mock draft are actually selected anywhere in the 1st round.

**Live Calculation:** This bonus is calculated *live* as the draft progresses. After each official pick is entered, the system recounts how many of the user's predicted players have been drafted so far, and applies the corresponding bonus to their Total Score immediately.

| Players Drafted | Bonus Points |
| :--- | :--- |
| 20 | 5 |
| 21 | 6 |
| 22 | 7 |
| 23 | 8 |
| 24 | 9 |
| 25 | 10 |
| 26 | 12 |
| 27 | 14 |
| 28 | 16 |
| 29 | 18 |
| 30+ | 20 |

## 3. The Leaderboard Data Model

The leaderboard is a dynamic dashboard displaying current performance and future potential.

| Column | Description |
| :--- | :--- |
| **Rank** | Current standing based on Total Score. |
| **Total Score** | All points combined (Core + all Bonus categories, including the current Players Drafted bonus). |
| **Pick Points** | Core Points + Trade/Off-Def/College bonus points combined into one column (excludes Players Drafted bonus). |
| **Players Drafted** | Live counter: "X / 32" with the current bonus value shown. |
| **Max Potential Score** | Total Score + best-case points from remaining unpicked slots (assuming all hit for 7 pts) + max achievable Players Drafted bonus based on remaining players. |

## 4. Tie-Breaker Logic (Skill-Based Cascade)

In the event of a tie in Total Score at the end of the draft, the following hierarchy breaks the tie based on prediction precision:

1.  Most 7-point Core hits (Exact Match)
2.  Highest "Players Drafted" count (out of 32)
3.  Most 5-point Core hits (Right Player/Team)
4.  Most 4-point Core hits (Right Player/Pick)
5.  *If still tied, users share the position.*
