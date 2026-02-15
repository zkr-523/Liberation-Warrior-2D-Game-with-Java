# ⚔️ Liberation Warrior – 2D JavaFX Game

A fully playable 2D action combat game built with JavaFX, featuring a story-driven single-player campaign across 3 levels, a multi-phase boss fight, local 1v1 versus mode, sprite-sheet animations, original soundtracks, and a player profile system.

> 🏆 **1st Place** – Alfaisal University Annual Minigame Exhibition

---

## 🧠 Overview

Liberation Warrior follows a samurai warrior banished to another dimension by a powerful wizard, fighting his way through enemies and environments to return home for a final showdown. Players battle through progressively harder levels, each with unique enemies, arenas, and music — culminating in a multi-phase boss encounter.

---

## 🎮 Game Modes

### 🗡️ Story Mode (3 Levels)
| Level | Arena | Enemy Type | Features |
|-------|-------|------------|---------|
| LV1 | Ruined City | Standard enemies | Combat intro, scoring, rounds |
| LV2 | Fire Arena | Tougher enemies + Mini-Boss | Fireball projectiles, faster AI — ends with a mini-boss that sets up the final confrontation |
| LV3 | Castle Arena | Main Boss | Full multi-phase boss fight, unlocked after defeating the LV2 mini-boss |

### 👥 Versus Mode (1v1 Local)
- Two players on the same keyboard
- Full combat system with health bars, blocking, and special attacks
- Both players share the same boss encounter in VS11 mode

---

## ✨ Features

- **Sprite-sheet animation system** — idle, walk, run, attack, block, hurt, death states for player and all enemies
- **Multi-phase boss fight** — boss cycles through Blade Magic, Lightning Magic, and Fire Magic attacks based on HP thresholds
- **Player profiles** — register, login, and track score history across sessions
- **Original soundtracks** — unique OST per level (LV1OST, LV2OST, LV3OST, Main Menu OST)
- **Animated intro** — typewriter-effect story introduction before gameplay
- **Keyboard controls** — full movement, attack, block, and jump mapped to keyboard
- **Health & score system** — real-time HP bars, round tracking, and score display
- **Animated backgrounds** — parallax and animated GIF environments per level

---

## 🏗️ Project Structure

```
LiberationWarrior/
├── Code/
│   ├── GameIntro.java          # Main menu, player login/register, mode select
│   ├── intro_Description.java  # Typewriter story intro screen
│   ├── LV1.java                # Level 1 – Ruined City
│   ├── LV2.java                # Level 2 – Fire Arena (Mini-Boss)
│   ├── LV3.java                # Level 3 – Castle (Main Boss Fight)
│   ├── OneVsOne.java           # 1v1 Versus mode
│   └── VS11.java               # 1v1 Versus mode with full boss encounter
└── Resources/                  # All assets in flat folder
    ├── Player sprites          # Idle, Walk, Run, Attack, Block, Jump, Dead (PNG/GIF)
    ├── Enemy sprites           # Idle, Run, Attack, Hurt, Dead variants (PNG/GIF)
    ├── Boss sprites            # Idle, Blade/Lightning/Fire magic, Anger, Death (PNG)
    ├── Backgrounds             # Per-level arenas + main menu (PNG/JPG/GIF)
    ├── UI assets               # Buttons, icons, HUD, level maps, keyboard layouts
    └── Audio                   # Per-level OSTs + main menu OST (MP4/MP3)
```

---

## 🎯 Controls

### Player 1
| Action | Key |
|--------|-----|
| Move Left | ← |
| Move Right | → |
| Jump | ↑ |
| Attack | A |
| Block | S |

### Player 2 (Versus Mode)
| Action | Key |
|--------|-----|
| Move Left | A |
| Move Right | D |
| Jump | W |
| Attack | F |
| Block | G |

---

## 🚀 Getting Started

### Prerequisites

- Java 11+
- JavaFX SDK 17+ (not bundled with JDK 11+, must be added separately)
- IntelliJ IDEA or any Java IDE with JavaFX support

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/zkr-523/Liberation-Warrior-2D-Game-with-Java.git
   ```

2. Add JavaFX SDK to your project:
   - Download JavaFX SDK from [gluonhq.com](https://gluonhq.com/products/javafx/)
   - In IntelliJ: `File → Project Structure → Libraries → Add JavaFX SDK`

3. Set VM options:
   ```
   --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml,javafx.media
   ```

4. Update resource paths in each `.java` file to point to your local `Resources/` folder

5. Run `GameIntro.java` as the entry point

---

## 🛠️ Tech Stack

- **Java** – core game logic
- **JavaFX** – rendering, animation, input handling, media
- **JavaFX Timeline / KeyFrame** – frame-by-frame sprite animation
- **JavaFX MediaPlayer** – in-game audio and OST playback
- **Sprite sheet technique** – `Rectangle2D` viewport cycling for character animations

---

## 📖 Story

> *In a realm where swords clash with sorcery, a skilled samurai engages in a fierce battle with a powerful wizard. However, the tide turns when the wizard, in a desperate move, casts a unique spell that banishes the samurai to another dimension. Now, the displaced warrior embarks on a perilous journey through unknown lands, overcoming challenges and seeking a way to return to confront the elusive wizard once more — determined to settle the score in an epic showdown of skill and magic.*

---

## 👤 Author

**Zakariya Ba Alawi**  
Software Engineering Student — Alfaisal University  
[LinkedIn](https://linkedin.com/in/zakariya-s-ba-alawi-a17977276) · [GitHub](https://github.com/zkr-523)
