# Eldenvale - Chronicles of a Voxel Action RPG

![Eldenvale Banner](Eldenvale.exe)

A native Windows voxel-based action RPG with magic, combat, and an immersive story.

---

## 🎮 About the Game

**Eldenvale** is a native Windows C++ game built with OpenGL. Explore a procedurally generated world, battle creatures, master magic, and uncover the story of Eldenvale's restoration.

**Key Features:**
- 📖 **Prologue Story** - Cinematic intro that plays on new game (4 stages: Intro → World Overview → Magic Awakening → Quest Begins)
- ⚔️ **Combat System** - Melee weapons (swords, pickaxes) and magic spells
- 🔮 **Magic System** - Fireball (Q key) and Healing Pulse (R key), enhanced by Arcane Staff
- ⚙️ **Key Bindings** - Fully configurable controls
- ⚡ **FPS Cap** - Toggle 120 FPS cap or uncapped mode
- 🗺️ **World Exploration** - 4 biomes, dungeons, and dungeons
- 📋 **Quest System** - 4-act story with NPCs and objectives

---

## 🕹️ Controls

### Default Key Bindings:

| Action | Key |
|--------|-----|
| Move Forward | **W** |
| Move Backward | **S** |
| Move Left | **A** |
| Move Right | **D** |
| Jump | **Space** |
| Sprint | **Shift** |
| Attack/Mine | **Left Click** |
| Place/Use | **Right Click** |
| Fireball Spell | **Q** |
| Heal Spell | **R** |
| Inventory | **C** |
| Dialogue/Interact | **E** |
| Craft/Menu | **C** |
| Pause/Menu | **Escape** |
| Quick Save | **F5** |
| Camera Rotation (Arrows) | **← → ↑ ↓** |

### In-Game Features:
- **Prologue**: Skippable cinematic at game start (press any key to skip after intro)
- **HUD**: Compass, quest tracker, boss health, HP/MP bars
- **Debug (F3)**: FPS, RAM, chunks, position, biome, time

---

## 🏗️ Building the Game

### Prerequisites:
- **MinGW-w64** with G++ (C++20 support)
- **Make** build tool
- **OpenGL 3.3+** compatible graphics drivers

### Build Instructions:

```bash
# 1. Clone or download the repository
git clone https://github.com/your-username/Eldenvale.git
cd Eldenvale

# 2. Compile
make

# 3. Run
./Eldenvale.exe
```

### Alternative (Direct Execution):
- Simply run `Eldenvale.exe` included in the repository
- No installation required - native Windows executable

---

## 📖 Story & Progression

The game features a 4-act narrative that unfolds as you play:

### **Prologue** (Automatic on new game)
- Learn the history of Eldenvale and the Waystone
- Understand the fading magic and rising darkness

### **Act I - Initiation**
- Speak with Elder Rowan at Havenwood Village
- Receive starter gear from Blacksmith Brann
- Defeat 3 Meadow Slimes outside the village

### **Act II - The Goblin Siege**
- Raid the Goblin Outpost East (coordinates: 105, 40)
- Defeat Warlord Blightclaw
- Return Sunstone Shard to Elder Rowan
- Speak with Archmage Lyra to learn magic

### **Act III - Arcane Path**
- Delve the Basalt Ruins Southwest
- Defeat the Runebound Sentinel
- Forge the Aetherblade (requires 3 Aether Crystals)
- Ascend the Void Citadel North

### **Act IV - Victory**
- Defeat Malakor, the void entity
- Restore Eldenvale to its former glory
- Become the Guardian - build, craft, and explore freely!

---

## 📁 Project Structure

```
Eldenvale/
├── Eldenvale.exe          ← Compiled executable
├── Makefile               ← Build system
├── saves/
│   └── eldenvale.sav    ← Auto-save file
├── src/
│   ├── main.cpp           ← Entry point
│   ├── core/              ← Math types (Vec3, Mat4)
│   ├── audio/             ← Sound effects
│   ├── render/            ← OpenGL rendering
│   ├── world/             ← Voxel world generation
│   ├── rpg/               ← RPG systems (combat, items, story)
│   └── game/              ← Game loop, UI, prologue, input
└── README.md              ← This file
```

---

## ⌨️ Key Features Implemented

| Feature | Description |
|---------|-------------|
| **Prologue System** | 4-stage cinematic intro with original text and atmospheric visuals |
| **Magic System** | Fireball (Q) and Heal (R) spells, staff mana regen bonus |
| **Key Bindings** | Fully configurable via `settings_.keys` structure |
| **FPS Cap** | Toggle 120 FPS cap or uncapped mode via title screen |
| **Arrow Key Rotation** | Camera rotation using arrow keys (sensitivity matches mouse) |
| **Mana on Kill** | 10 MP per regular enemy, 30 MP per boss |
| **Enhanced Textures** | Improved slime, goblin, skeleton, and boss character models |
| **HUD Enhancement** | Stylized crosshair, compass, boss bar, quest tracker |
| **Smooth Camera** | Mouse look + arrow key alternates, 1.5x/2.5x/ sensitivity options |

---

## 🎯 Development Notes

**Built with:**
- **C++20** standard
- **OpenGL 3.3** core profile
- **MinGW-w64** compiler
- **Make** build system (single `make` command)

**Features Added During Development:**
1. Prologue cinematic story system
2. Magic system (Fireball + Healing)
3. Configurable key bindings
4. FPS cap at 120 FPS
5. Arrow key camera rotation
6. Mana gain on enemy kills
7. Enhanced entity textures and models
8. Improved UI/HUD design
9. Screen shake fix and chapter title deduplication

---

## 📜 License

This project is open source. Feel free to modify, learn from, or build upon the code.

**Created with** ❤️ using native C++ and OpenGL.

---

## 🆘 Need Help?

- Check the `saves/eldenvale.sav` for current progress
- Press **F3** for debug HUD (FPS, RAM, chunks, biome, time)
- Press **F5** to manually save
- The game auto-saves every 45 seconds

---

**Enjoy your journey through Eldenvale!** 🏰✨

---
*Generated for Eldenvale game project*
