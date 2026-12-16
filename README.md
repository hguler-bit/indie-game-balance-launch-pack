<div align="center">

<img src="assets/banner.svg" alt="Indie Game Balance, Juice & Launch Auditor" width="100%">

# Indie Game Balance, Juice & Launch Auditor

**Find the overpowered weapon, the keys nobody can rebind and the god-mode key left in the build, before your players do.**

Three agent skills, written for Claude Code, Cursor, Codex CLI and OpenClaw. $15 launch price, one-time.

### [Get it on Agensi →](https://agensi.io/skills/indie-game-balance-juice-launch-auditor)

</div>

> This is the public showcase. The skills and source code are delivered through Agensi and are not in this repository.

---

## What's inside

| | Skill | You get |
|---|---|---|
| ⚖️ | **Economy Balance Auditor** | Overpowered items, overpriced traps, tier inversions and broken loot tables in your JSON or CSV data, with the math and a number to playtest |
| 🎮 | **Game Feel & UX Auditor** | Hardcoded keys, hit reactions with no feedback, missing controller, volume, fullscreen and pause support, with code in your engine's language |
| 🚀 | **Launch & Playtest Readiness** | Test AppID, god-mode keys, unsafe save loading and other leftovers, a Go/No-Go report and a first-15-minutes playtest sheet |

## Real output

Actual run on a test project with planted bugs, 18 of 18 detected:

**Verdict: NO-GO**

| Severity | Finding | Where |
|---|---|---|
| BLOCKER | AppID 480 is Valve's Spacewar test app | `steam_appid.txt:1` |
| BLOCKER | F9 is wired to god mode | `src/game_loop.ts:20` |
| BLOCKER | Save is parsed outside a try block. A corrupt save will throw on load | `src/game_loop.ts:64` |
| GAME-BREAKING | `sunbreaker` has 8.88x the weapon median damage per cost (1.846 vs 0.208) | `data/units_and_items.json` |
| GAME-BREAKING | `boss_chest` drop chances sum to 1.35, expected 1.0 | `data/loot_table.csv` |
| HIGH IMPACT | Tier 3 `ember_knight` costs 120, below the tier 2 median cost of 155 | `data/units_and_items.json` |
| HIGH IMPACT | `applyHitDamage()` has no audio, VFX, shake, hitstop or tween call | `src/game_loop.ts:31` |
| HIGH IMPACT | Raw key `"KeyW"` read in code, no rebinding found | `src/game_loop.ts:43` |

## Who it's for

- **Solo devs a month from launch** who want one pass over balance, feel and leftovers
- **Strategy and RPG designers** who need to know which item breaks the curve, and by how much
- **Action game developers** whose combat feels flat
- **Teams shipping a Next Fest demo** that needs a Go/No-Go list and a playtest sheet

Godot, Unity, Unreal, Phaser, Three.js and custom JS/TS/C#/C++ games.

## What it does not do

It reads files you give it. It does not build, run or profile your game, and it does not replace a playtest. Findings are leads that your agent confirms in context, and nothing is changed without your approval.

## Try before you buy

The free little sibling audits your Steam store page draft: tags, short description and store copy.

**[Steam Store Page & Tag Optimizer (free) →](https://github.com/hguler-bit/steam-store-tag-optimizer)**

---

<div align="center">

### [Get all three skills for $15 →](https://agensi.io/skills/indie-game-balance-juice-launch-auditor)

</div>
