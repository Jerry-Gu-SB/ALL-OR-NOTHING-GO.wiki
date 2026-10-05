# Scarlet Veil Developer Documentation

Welcome to the internal development wiki for **Scarlet Veil**. This repo houses our fighting game built on the **Ikemen GO** engine.

### Directory Breakdown

| Directory | Primary Responsibility | Key Files Types Used |
| :--- | :--- | :--- |
| **`data/`** | Global config files, Game logic, UI, lifebars, character registration, and global rules. | `select.def`, `system.def`, `fight.def` | | [MUGEN DEF Specifications](https://elecbyte.com "DEF Format Documentation") |
| **`chars/`** | Playable fighters. Each character must be in its own named subfolder. | `.def`, `.cmd`, `.zss`, `.spr`, `.snd` |
| **`stages/`** | Battle environments, background graphics, and stage bounds. | `.def`, `.sff` |
| **`sound/`** | Stage BGMs, Sound Effects, and global system announcer tracks. | `.mp3`, `.ogg`, `.wav` |

### Common File Types Reference

Because Ikemen GO builds upon classic M.U.G.E.N configurations, it utilizes a specific set of proprietary file extensions to handle logic, graphics, and audio.

| Extension | File Type Name | Purpose & Function | Reference Documentation Links |
| :--- | :--- | :--- | :--- |
| **`.def`** | Definition File | The primary entry-point text file for almost every asset (character, stage, motif). It links all other files together and maps parameters. | [MUGEN 1.1 Docs](https://www.elecbyte.com/mugendocs-11b1/mugen.html) |
| **`.cmd`** | Command File | Contains the character's movement definitions, inputs, special/super move button combinations, and basic AI behavior strings. |
| **`.zss`** / **`.st`** | Scripting / State File | Contains the actual state data, hitboxes, frame data, damage calculations, and coding logic. Ikemen GO introduces native support for **ZSS (Z-State Scripting)**. |
| **`.cns`** | Constants File | Defines character-wide baseline parameters such as maximum life, power capacity, attack/defense scaling, walk speed, and jump height. |
| **`.spr`** / **`.sff`** | Sprite File / Sheet | Stores the packed, indexed graphical asset libraries used for character sprite animations (`.spr`) or stage layers and UI elements (`.sff`). |
| **`.snd`** | Sound File | An integrated library file containing compressed sound effects and audio clips linked to specific triggers or animation frames. |

---

## Engine & Documentation Links

When updating logic or assets, refer to the official engine guidelines and community document repositories:

* **Official Codebase & Core Documentation:** Check out the main [Ikemen GO Repository](https://github.com/ikemen-engine/Ikemen-GO "Ikemen-GO - GitHub") and its associated [Official GitHub Wiki](https://github.com/ikemen-engine/Ikemen-GO/wiki "Ikemen-GO Wiki - GitHub") for configuration syntaxes.
* **Old/Legacy Features Documentation:** Elecbyte's [M.U.G.E.N 1.1 docs.](http://www.elecbyte.com/mugendocs-11b1/mugen.html).
* **Merged Function Documentation:** Reference to the community-maintained [Ikemen GO Merged Documentation](https://potsmugen.github.io/ "M.U.G.E.N and Ikemen GO Documentation"). Automatically merges legacy M.U.G.E.N 1.1 parameters with modern Ikemen GO.

---