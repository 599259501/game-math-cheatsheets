# Game Math Formulas & Endgame Cheat Sheets

A clean, open reference of verified in-game formulas and quick-lookup tables for **Monster Hunter Wilds**, **Path of Exile 2**, **Minecraft (Java 1.21)**, **Stardew Valley 1.6**, **Elden Ring**, **GTA 6**, **Witchbrook**, and **Persona 4 Revival & Golden**.

---

## 1. Monster Hunter Wilds — Tempered Hunter Symbol Tiers

Only **Tempered Monsters** (purple outline in High Rank Investigations, Field Surveys, or Optional Quests) drop guaranteed Hunter Symbols:

| Tier | Quest Star Rank | Notable Tempered Targets |
| :--- | :---: | :--- |
| **Hunter Symbol I** | 5★ Tempered | Chatacabra, Quematrice, Lala Barina, Balahara, Rathian |
| **Hunter Symbol II** | 6★ Tempered | Doshaguma, Ajarakan, Rathalos, Gravios, Seregios, Mizutsune |
| **Hunter Symbol III** | 7★–8★ Tempered | Rey Dau, Uth Duna, Nu Udra, Jin Dahaad, Gore Magala, Arkveld |

- **Tip:** Thunder and Ice cover the widest spread of High Rank & Tempered monsters with the fewest immunities.
- Full 25-monster filterable table (by Symbol tier & element): https://bosssheet.com/monster-hunter-wilds/weakness-and-hunter-symbol-sheet/

---

## 2. Path of Exile 2 — Stash, Vendor & Waystone Regex Syntax

- **Search Bar Limit:** `250` characters max (case-insensitive substring match).
- **Negation (`!`):** Put each excluded mod in its own quoted block separated by a space (AND logic):
  ```text
  "!lable: 0" "!ral cha" "!of chil" "!energy shield"
  ```
- **OR Highlight (`|`):** Combine desired rolls inside one quoted block:
  ```text
  "m.+e:|i.+ty:|quan"
  ```
- **Campaign Vendor Speed-Scan:**
  ```text
  "!quiver" "mov sp|spirit|to level of|to att"
  ```
- Interactive 250-character Regex Builder (one-click presets + live counter): https://bosssheet.com/path-of-exile-2/regex-generator/

---

## 3. Minecraft (Java 1.21) — Beating the 39-Level Anvil Cap

- **Prior Work Penalty (PWP) ladder:** `0 → 1 → 3 → 7 → 15 → 31 → 63` (`2^n - 1`).
- Any single Survival anvil step at **40+ levels** is blocked (`Too Expensive!`).
- **Rule:** Combine books in a **balanced binary tree** (pair equal-use items, keep the higher-cost book on the LEFT slot). For 7-enchantment Boots, sequential combining peaks at **65 levels (fails)** while binary-tree order peaks at **37 levels (safe)**.
- Interactive Anvil Binary Tree Optimizer: https://bosssheet.com/minecraft/anvil-enchantment-calculator/

---

## 4. Stardew Valley 1.6 — Keg vs. Preserves Jar Crossover Math

- **Fruits:** `3P = 2P + 50 → P = 50g` (Kegs win per crop above 50g base; Preserves Jars win at or below 50g).
- **Vegetables:** `2.25P = 2P + 50 → P = 200g` (Only Pumpkins 320g and Red Cabbage 260g beat Jars per crop in Kegs; Hops Pale Ale & Wheat Beer are special Keg kings).
- Live Season/Day Crop Profit & Keg/Jar Simulator: https://bosssheet.com/stardew-valley/crop-profit-calculator/

---

## 5. Elden Ring — Exact Rune & Matchmaking Formulas

- **Next Level Rune Cost:** `x = max(0, (RL + 81 - 92) * 0.02)`, `Cost = floor((x + 0.1) * (RL + 81)^2) + 1`
- **Co-op Host Range:** `RL ± (10 + 0.1 * RL)` (e.g., RL 150 summons RL 125–175).
- **Invader Range:** `RL - 0.1 * RL` to `RL + 20 + 0.1 * RL`.
- Interactive Rune & Summon Range Calculator: https://bosssheet.com/elden-ring/rune-and-summon-calculator/

## GTA 6 — Cheat Codes, 51 Fixed Safe/Bunker Codes, Missables & 100% Math

- **49 Verified D-Pad Cheat Codes (PS5 `L1+R1` & Xbox `LB+RB`):** [GTA 6 Cheat Codes List & Unlock Tracker](https://bosssheet.com/gta-6/cheat-codes/)
  - Covers all 10 Player, 11 Combat, 3 Environment/Time, 13 Vehicle Spawns (`← ↑ → ↓ ←` prefix), and 12 unique Screen Filters (`↓ ↓ ↑ → → ↑ ← ←` prefix) across the 61-cheat post-story menu (note: no God Mode or Lower Wanted Level cheat exists).
- **51 Verified Fixed Safe, Keypad, Bunker & Secret Garage Codes + 3 Randomized Bank Rules:** [GTA 6 Safe & Keypad Codes Instant Finder](https://bosssheet.com/gta-6/safe-and-keypad-codes/)
  - Includes Illegal Operations (`6823`, `0300`, `6969`, `7777`, `031462`), Presidential Cold War Bunker (`010317` / `2975`), IAA Black Site (`085355` / `090607`), and all 6 Secret Vehicle Garages (`92665`, `092319`, `360782`, `6156`, `2727`, `120113`).
- **35-Task 100% Completion Formula:** `50% (91 Story) + 6% (100 Optional) + 3% (39 Gang Ops) + 32 × (41/32)% = 100.0%` — [GTA 6 100% Completion Calculator](https://bosssheet.com/gta-6/100-percent-completion-calculator/)
- **16 Chapter 1–5 Point-of-No-Return Cutoffs & Criminal Profile Ending Planner:** [GTA 6 Chapter Checklist & Ending Calculator](https://bosssheet.com/gta-6/chapter-checklist-and-ending-calculator/)


---

## Witchbrook — Crossplay Matrix, Squad Cost Math & 10 Revealed Birthdays (Jan 28, 2027)

- **Release Date & Price:** **January 28, 2027** · **$24.99 USD** digital across PC (Steam / Microsoft Store), Xbox Series X|S, Xbox One, PS5, Nintendo Switch 2, and Nintendo Switch.
- **Multiplayer & Cross-Gen Rules (Up to 4 Players Online, No Couch Split-Screen):**
  - **Nintendo Switch 1 ↔ Switch 2:** Cross-gen online co-op supported.
  - **Xbox Series X|S ↔ Xbox One ↔ PC (Microsoft Store / Game Pass):** Included **Day One on Game Pass** ($0 extra for subscribers; 4-player Game Pass squad = $0 upfront vs. $99.96 standalone).
  - **PC (Steam) & PS5:** Online co-op within platform ecosystem at launch (no full cross-platform crossplay confirmed at launch).
- Interactive Crossplay, Squad Cost & Countdown Checker: [Witchbrook Crossplay & Release Checker](https://bosssheet.com/witchbrook/multiplayer-crossplay-and-release-checker/)

### Officially Revealed Romanceable Covenmates (10 of 11 Pre-Launch)

| Character | Birthday | Mossport Address | Role / Hangout |
| :--- | :---: | :--- | :--- |
| **Leif Blomgren** | Spring 18 | 3 Marble Road | Herbalist · Greenhouses & Mossport Market |
| **Cormac Fitzroy** | Summer 7 | 1 Whitecap Esplanade | Coastal Painter · The Briny Brush Art Shop |
| **Pip Marin** | Summer 12 | 2 Fresnel Road | Witch-Mechanic · Harbor Workshop |
| **Vivi Barcenas** | Summer 25 | 1 Shadhollow Forest | Wildlife Tracker · Shadhollow Forest |
| **Hana Satō** | Autumn 2 | 1 Pepper Street | Fashion · Calico (Boardwalk Clothing Shop) |
| **Kiara Chandra** | Autumn 15 | 2 Casterwick Avenue | Post-Grad Arcane Arts · Evening Campus |
| **Evadne Gladwin** | Autumn 23 | 1 Coracle Road | Fellow Student · Mossport Town & Campus |
| **Eli Ivers** | Winter 4 | 2 Adelard Cross | Post-Grad Editor · Witchbrook Oracle Office |
| **Klaus Landry** | Winter 13 | 4 Adelard Cross | Bookish Adventurer · Campus Reading Nooks |
| **Ann Cotton** | Winter 21 | 6 Ori Lane | Mossport Resident · Ori Lane |

- *(Covenmate #11 reveals on launch day, Jan 28, 2027.)*
- Full filterable character roster & 28-day 4-season calendar: [Witchbrook Romance & Birthdays](https://bosssheet.com/witchbrook/romance-and-character-gifts/) · [Witchbrook Calendar & Classes Planner](https://bosssheet.com/witchbrook/calendar-and-classes-planner/)

---

## Persona 4 Revival & Golden — 204-Persona 2-Body & 3-Body Fusion Math + Cutoffs

- **Persona 4 Revival Launch:** **February 18, 2027** on PC (Steam / MS Store), PS5 & Xbox Series X|S (**Day One Game Pass**); **May 20, 2027** on Nintendo Switch 2.
- **Exact Velvet Room Fusion Formulas (204 Personas · 23 Arcanas incl. Aeon & Jester · 17 Special Spreads):**
  - **2-Body Normal (Different Arcanas):** Look up target Arcana on the 23×23 chart, compute `floor((Base Lv A + Base Lv B) / 2) + 1`, and select the **lowest-level Normal Persona** in that Arcana at or above that value (skipping Special multi-body spreads).
  - **2-Body Same Arcana (Rank Down):** Select the **highest Normal Persona strictly below** `floor((Base Lv A + Base Lv B) / 2)`.
  - **3-Body (Triangle) Fusion:** Set aside the ingredient with the **highest current level** (breaking ties by Arcana order), fuse the other two on the normal 2-body chart, cross that intermediate Arcana with the set-aside Persona on the triangle chart, and select the lowest Normal Persona at or above `floor((Base Lv A + Base Lv B + Base Lv C) / 3) + 5`.
- **Hard Social Link Deadlines & Margaret Empress Chain:**
  - **Nov 1 (Hard Cutoff):** Tohru Adachi (Jester) Rank 6.
  - **Nov 3 (Hard Cutoff):** Ryotaro Dojima (Hierophant).
  - **Dec 22 (Mandatory for Golden Epilogue):** Marie (Aeon) Rank 10 before clearing the December dungeon.
  - **Margaret (Empress, Zero Time Cost):** Rank 2 `Ippon-Datara (Sukukaja)` → R3 `Matador (Mahama)` → R4 `Gdon (Rampage)` → R5 `Neko Shogun (Bufula)` → R6 `Black Frost (Auto-Sukukaja)` → R7 `Yatagarasu (Megido)` → R8 `Yatsufusa (Mediarama)` → R9 `Ganesha (Tetrakarn)` → R10 `Trumpeter (Mind Charge)`.
- Interactive 2-Body / 3-Body Fusion Engine & Rainy-Day Schedule: [Persona 4 Fusion Calculator (204 Personas)](https://bosssheet.com/persona-4/fusion-calculator/) · [23-Arcana Social Link Schedule](https://bosssheet.com/persona-4/social-link-schedule/) · [True Ending Checklist](https://bosssheet.com/persona-4/true-ending-checklist/)
