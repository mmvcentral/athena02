# Athena Asamiya - System Architecture Analysis

This document provides a detailed technical analysis of the character's fight mode, skills, and animation architecture.

---

## 1. File Structure Overview

| File | Purpose |
|------|---------|
| `athena02.def` | Character definition, palette config, file references |
| `athena.cns` | Main constants, standard moves, intros, win poses, recovery |
| `athena-n.cns` | Normal attacks (standing, crouching, aerial) |
| `athena-s.cns` | Special moves (Psychic Teleport, Psycho Ball, Psycho Reflector, etc.) |
| `athena-h.cns` | Hyper/Desperation moves (Phoenix Fang Arrow, Shining Crystal Bit, Psycho 9, HSDM) |
| `athena.cmd` | Command definitions, state entry (-1), AI logic |
| `athena.air` | Animation definitions with collision boxes |
| `ai.cns` | AI helper states (9741, 9742), jump states (38, 39) |

---

## 2. Fight Mode Architecture

### 2.1 State Types
- **S** (Standing): Ground idle, walking
- **C** (Crouching): Crouch stance
- **A** (Air): Jumping, aerial
- **L** (Lying): Ground recovery

### 2.2 Physics Modes
- **S**: Standing physics (ground friction)
- **A**: Air physics (gravity, yaccel)
- **N**: No physics (during specials)
- **C**: Crouch physics
- **H**: Hit physics (during hitstun)

### 2.3 Mode Selection (var(14))
- **var(14) = 0**: Standard Athena (KOF 2002 moveset)
- **var(14) = 1**: Neo Athena mode (palettes 7-12) - adds Psycho Shoot, Neo Psycho Reflector, air Psychic Teleport, C+Z knockdown

---

## 3. Skills & State Architecture

### 3.1 Standard Movement

| State | Name | Anim | Description |
|-------|------|------|--------------|
| 0 | Stand | 0/1 | Idle (var(14) switches sprite set) |
| 40 | Jump Start | 40 | Initiates jump, sets velocity |
| 50 | Jump Up | 41-43, 48 | Airborne, after-images for fast jump |
| 52 | Jump Land | 47 | Landing recovery |
| 100-102 | Run | 100-101 | Forward dash (FF) |
| 105-106 | Hop Back | 105-106 | Back dash (BB), can cancel to Phoenix Bomb (531) |
| 107-108 | Edge Jump | 106 | Bounce off screen edge |
| 110 | Roll Forward | 110 | Invincible roll (A+X or C) |
| 115 | Roll Back | 115 | Invincible roll back |

### 3.2 Basic Attacks

| State | Attack | Anim | HitDef |
|-------|--------|------|--------|
| 200-205 | Stand Light Punch | 200, 205 | Near/far variants |
| 210-215 | Stand Light Kick | 210, 215 | |
| 220-225 | Stand Strong Punch | 220, 225 | |
| 230-235 | Stand Strong Kick | 230, 235 | |
| 300-310 | Crouch Light Punch/Kick | 300, 310 | |
| 320-330 | Crouch Strong Punch/Kick | 320, 330 | |
| 400-435 | Aerial attacks | 400-435 | Diag variants (405, 415, 425, 435) |

### 3.3 Special Moves

| State | Move | Command | Anim | Counter Parties |
|-------|------|---------|------|-----------------|
| 1000 | Psychic Teleport Low | qcf+A | 1010 | Helper at 4100, invincible |
| 1050 | Psychic Teleport Far | qcf+B | 1015 | Same, different distance |
| 1020 | Psychic Teleport Air (Neo) | qcf+A (air) | 1000 | var(14)=1 only |
| 1080 | Psychic Teleport Air Far (Neo) | qcf+B (air) | 1015 | var(14)=1 only |
| 1100 | Psycho Ball Light | qcb+X | 1100 | Projectile |
| 1200 | Psycho Ball Heavy | qcb+Y | 1200 | Projectile |
| 1300-1310 | Psycho Reflector | qcb+A/B | 1300 | Projectile reflect stance |
| 1400-1460 | Phoenix Arrow | qcb+A/B (air) | 1400 | Light/heavy, diagonal dive |
| 1500-1550 | Psycho Sword | qcf+X/Y | 1500 | Anti-air slash |
| 1600 | Neo Psycho Reflector | hcb+B | 1600 | var(14)=1 only |
| 1800 | Psycho Shoot | qcb+df+X/Y | 1800 | var(14)=1 only, knockdown |

### 3.4 Desperation Moves (DM/SDM/HSDM)

| State | Move | Power | Condition |
|-------|------|-------|------------|
| 2000-2310 | Phoenix Fang Arrow | 1000/2000 | Air only |
| 3000-3800 | Shining Crystal Bit | 1000-3000 | Stance or jump |
| 3010-3170 | Crystal Shoot | - | During SCB |
| 4000-4097 | Psycho 9 | 2000 | 9-hit combo + finishers |
| 4500-4600 | HSDM | 3000 | Life ≤ 500 |

---

## 4. Animation & Counter Party Mapping

### 4.1 Air File Structure
- **Clsn**: Collision boxes (Clsn1 = hurt, Clsn2 = attack)
- **Clsn2default**: Default attack collision
- **Anim format**: `group, element, x, y, time [, flags]`

### 4.2 Animation Number ↔ State Mapping

| Anim Range | Usage |
|------------|-------|
| 0-1 | Stand (idle) |
| 5-6 | Turn |
| 10-12 | Walk |
| 20-21 | Guard |
| 40-48 | Jump |
| 90-199 | Intros, win poses, taunt |
| 100-115 | Run, hop, roll |
| 200-235 | Standing attacks |
| 300-330 | Crouching attacks |
| 400-435 | Aerial attacks |
| 500-550 | Basic combos |
| 1000-1015 | Psychic Teleport |
| 1100-1200 | Psycho Ball |
| 1300 | Psycho Reflector |
| 1400-1460 | Phoenix Arrow |
| 1500 | Psycho Sword |
| 2000-2310 | Phoenix Fang Arrow |
| 3000-3800 | Shining Crystal Bit |
| 4000-4097 | Psycho 9 |
| 4500-4600 | HSDM |
| 5200-5210 | Recovery |
| 5300 | Dizzy |
| 9741-9742 | AI Helper (invisible) |

### 4.3 Helper/Explod Counter Parties

| ID | Name | Parent State | Purpose |
|----|------|--------------|---------|
| 4000 | uniform | 90 | Intro helper (uniform throw) |
| 4100 | athena | 1000/1050/1020/1080 | Teleport appearance |
| 9741 | AI Helper | -3 | AI activation (single) |
| 9742 | AI Helper (Simul) | -3 | AI activation (team) |
| PFA | Phoenix Fang Arrow | 2010/2050 | Helper projectiles |

---

## 5. AI Architecture

### 5.1 AI Activation (Winane)
- **var(50) = 1**: AI active
- **var(50) = -2**: AI paused (round end, KO)
- Helper 9741/9742 monitors: RoundState, Alive, Parent commands
- Direction/button hold toggles AI on/off

### 5.2 AI Decision Priorities
1. **Projectile defense**: Psycho Reflector when enemy has projectiles
2. **Zoning**: Psycho Ball, Psycho Shoot at distance
3. **Pressure**: Chained Kick, Rush, throws at close range
4. **Anti-air**: Psycho Sword, Phoenix Arrow when opponent jumps
5. **Super usage**: SCB, Psycho 9, HSDM based on power/life

### 5.3 AI State Logic (ai.cns)
- **State 38**: Long jump (AI approach)
- **State 39**: Jump forward (AI approach)
- **State 9741**: Single player AI helper
- **State 9742**: Team/simul AI helper (partner compatibility)

---

## 6. Intro/Win Pose Logic

### 6.1 Intros (State 190)

| State | Condition | Anim |
|-------|-----------|------|
| 191 | var(1)=0, default | 192 (friends) |
| 192 | var(1)=1 | 193 (friends 2) |
| 198 | vs Athena | 191 |
| 199 | vs Kensou | 199 |

### 6.2 Win Poses (State 180)

| State | Condition | Anim |
|-------|-----------|------|
| 181 | var(1)=0 | 181 |
| 182 | vs Kensou | 182 |
| 183 | vs Athena | 183 |
| 184 | var(1)=1 | 184 |

---

## 7. Technical Dependencies

### 7.1 External References
- **common1.cns**: Mugen common states (hit, guard, etc.)
- **athena.sff**: Sprite data
- **athena.snd**: Sound data

### 7.2 Code Credits

| Component | Author |
|-----------|--------|
| Dizzy | Ragnarok |
| Throw limiter | Sorrowedge |
| AI activation | Winane |
| Jump states 38/39 | Iron Mugen |
