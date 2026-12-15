# Game Math Formulas & Endgame Cheat Sheets

A clean, open reference of verified in-game formulas and quick-lookup tables for **Monster Hunter Wilds**, **Path of Exile 2**, **Minecraft (Java 1.21)**, **Stardew Valley 1.6**, and **Elden Ring**.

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
