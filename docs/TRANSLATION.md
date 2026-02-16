# Translation Reference

This document provides translation tables for non-English terms and notation used in the character files and documentation.

---

## Direction Notation (French → English)

The move list in the original readme uses French direction notation. Use this table for reference:

| French | English | Notation |
|--------|---------|----------|
| droite | right | F (Forward) |
| gauche | left | B (Back) |
| bas | down | D |
| haut | up | U |
| bas_gauche | down-left | DB |
| bas_droite | down-right | DF |
| haut_droite | up-right | UF |
| haut_gauche | up-left | UB |

---

## Technical Abbreviations

| Abbreviation | Full Form | Description |
|--------------|-----------|-------------|
| DM | Desperation Move | Super move (costs power) |
| SDM | Super Desperation Move | Level 2 super move |
| HSDM | Hidden Super Desperation Move | Secret super (requires low life) |
| SCB | Shining Crystal Bit | Athena's signature super |
| PFA | Phoenix Fang Arrow | Air super move |
| P9 | Psycho 9 | Multi-hit super with combo finishers |
| AI | Artificial Intelligence | CPU-controlled behavior |
| IA | Intelligence Artificielle | French for AI (used in changelog) |
| P2 | Player 2 | Opponent |
| CNS | Constants | Mugen state/behavior definition file |
| CMD | Commands | Mugen input definition file |
| DEF | Definition | Mugen character definition file |
| AIR | Animation | Mugen animation definition file |
| Clsn | Collision | Hit/collision box |
| Clsn2 | Collision Type 2 | Attack collision box |
| HitDef | Hit Definition | Defines hit properties |
| Statedef | State Definition | Defines a character state |
| Var | Variable | Persistent variable |
| VelSet | Velocity Set | Sets movement speed |
| PosSet | Position Set | Sets character position |

---

## Variable Reference (var)

| Variable | Purpose |
|----------|---------|
| var(1) | Ending/start poses randomizer |
| var(2) | Fast jump enabler |
| var(3) | Hit voices randomizer |
| var(4) | Psycho9 P2 state |
| var(5) | Hit count |
| var(6) | Super level |
| var(7) | Psycho Sword |
| var(8) | MoveType = H (helper) |
| var(9) | Helper ID, MoveType = H |
| var(10) | Dizzy gauge |
| var(11) | Guard gauge |
| var(12) | Throw limiter |
| var(13) | HSDM |
| var(14) | Stand / Neo Athena mode (1 = Neo) |
| var(15) | Special level |
| var(16) | Guard var (AI) |
| var(50) | AI starter/activation |

---

## State Number Reference

| State Range | Category |
|-------------|----------|
| 0 | Stand |
| 40-52 | Jump (start, up, land) |
| 90 | Intro helper state |
| 100-115 | Movement (run, hop back, roll) |
| 170-199 | Win/Intro/Taunt |
| 200-235 | Standing attacks |
| 300-330 | Crouching attacks |
| 400-435 | Aerial attacks |
| 500-550 | Basic combos (Chained Kick, Rush, etc.) |
| 530-535 | Phoenix Bomb |
| 600-640 | Throws |
| 1000-1090 | Psychic Teleport |
| 1100-1200 | Psycho Ball |
| 1300-1310 | Psycho Reflector |
| 1400-1460 | Phoenix Arrow |
| 1500-1550 | Psycho Sword |
| 1600 | Neo Psycho Reflector |
| 1800 | Psycho Shoot |
| 2000-2310 | Phoenix Fang Arrow |
| 3000-3800 | Shining Crystal Bit |
| 4000-4097 | Psycho 9 |
| 4500-4600 | HSDM |
| 5200-5210 | Recovery |
| 5300 | Dizzy |
| 9000-9012 | Dizzy states |
| 9741-9742 | AI Helper |

---

## Inline Comment Reference (CNS/CMD/DEF)

All source file comments are in English. Key comment patterns used:

| Comment | Location | Meaning |
|---------|----------|---------|
| `; Stop moving if low velocity or 4 ticks pass` | athena.cns | VelSet trigger logic |
| `; Clear all int variables` | athena.cns | VarRangeSet on round start |
| `; Intro for round 1` | athena.cns | First round intro trigger |
| `; Turn if not facing opponent` | athena.cns | Recovery turn logic |
| `; Just in case your opponent is very poorly coded` | ai.cns | AI helper safety check |
| `; a -> light kick` | athena.cmd | Button mapping |
| `; Required (do not remove)` | athena.cmd | Essential command |
| `; AIR file not created with MCM 2.0b :p` | athena.air | Editor note |
