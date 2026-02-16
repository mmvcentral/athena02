# Asamiya Athena (KOF 2002)

A MUGEN character conversion of Athena Asamiya from *The King of Fighters 2002*, created by **Chloe**.

---

## Character Introduction

**Athena Asamiya** is a main character in the King of Fighters series (created by SNK). She has appeared in every tournament from 1994 to 2003. Her fighting style combines Chinese Kung Fu with psycho power, derived from her origin as the reincarnation of the Greek goddess Athena. She follows the creed: *"fight to protect the world against Evil."*

This conversion is based on the **KOF 2002** version, widely considered one of her best iterations by SNK Playmore.

### Character Profile

| Attribute | Value |
|-----------|-------|
| Birthdate | March 14th, 1978 |
| Age | 24 |
| Nationality | Japanese |
| Blood Type | B |
| Height | 163 cm |
| Weight | 49 kg |
| Likes | Astrology |
| Favorite Food | Maple leaf-shaped bean paste buns |
| Strong Sport | Lacrosse |
| Important Things | A Peter Rabbit tea set, letters from fans |
| Dislikes | Grasshoppers |

---

## Original Creator

- **Author**: Chloe
- **Source Game**: The King of Fighters 2002 (SNK Playmore / Eolith)
- **Version**: Athena public Beta 7 (August 29th, 2004)
- **MUGEN Version**: 14.01.2001

---

## Character Storyline (KOF Lore)

Athena Asamiya is the reincarnation of the goddess Athena. She uses psycho power—a form of psychic energy—alongside Chinese martial arts. As a member of the Psycho Soldier team with Sie Kensou and Chin Gentsai, she has fought in the King of Fighters tournament to protect the world from threats such as Orochi and the NESTS organization. In KOF 2002, she returns with her classic moveset including the Shining Crystal Bit, Psycho 9, and Phoenix Fang Arrow.

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [docs/system_architecture.md](docs/system_architecture.md) | Detailed analysis of fight mode, skills, state machine, and animation architecture |
| [docs/log.md](docs/log.md) | Version history and creator development journal |
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Translation reference for direction notation and technical abbreviations |

---

## File Structure

```
athena02/
├── athena02.def      # Character definition
├── athena.cns        # Main constants, movement, intros
├── athena-n.cns      # Normal attacks
├── athena-s.cns      # Special moves
├── athena-h.cns      # Desperation moves
├── athena.cmd        # Commands, state entry, AI
├── athena.air        # Animations
├── ai.cns            # AI helpers, jump states
├── palette.pcx       # Palette template
├── pal/              # Palette files
├── readme/           # Original HTML readme
└── docs/
    ├── system_architecture.md
    ├── log.md
    └── TRANSLATION.md
```

---

## Palettes

| Slot | Description |
|------|-------------|
| 1 | Default (KOF 2002) |
| 2 | 2nd KOF 2002 |
| 3 | White (creator) |
| 4 | Fake (not SS) |
| 5 | Brazil (Orochi KOF 97) |
| 6 | Dutch (Junior Chillage) |
| 7-12 | Neo Athena mode (school uniform variants) |

Palettes 7–12 enable **Neo Athena mode** (select with Start): adds Psycho Shoot, Neo Psycho Reflector, and air Psychic Teleport.

---

## Button Configuration

| Button | Function |
|--------|----------|
| X | Light punch |
| Y | Heavy punch |
| A | Light kick |
| B | Heavy kick |
| C | Light punch + Light kick |
| Z | Heavy punch + Heavy kick |
| Start | Taunt |

---

## Disclaimer

Asamiya Athena, all sprites, sounds, and names are properties of **SNK Playmore**. This conversion is fan art; no commercial benefit is derived. The original game is available on multiple platforms for the authentic experience.

All coding (`.def`, `.air`, `.cmd`, `.cns`) is the work of the original author. Respect the creator's terms when using or modifying this character.

---

## License

This character is released under a **Creative Circle License** as an edition/derivative from the original author (Chloe). The conversion is based on SNK Playmore's intellectual property. Use responsibly and credit the original creators.

---

*Athena Asamiya © SNK Playmore. MUGEN © Elecbyte. Character conversion by Chloe.*
