<div align="center">

# Call of the Night Spirit

**A modular, real-time 60 FPS 2D action-survival shooter engineered in ISO C11 and raylib — powered by five custom, generic, raylib-independent data structures.**

[![Language](https://img.shields.io/badge/Language-ISO%20C11-A8B9CC?style=flat-square&logo=c&logoColor=white)](https://en.cppreference.com/w/c/11)
[![Library](https://img.shields.io/badge/Graphics%20%26%20Audio-raylib%205.x-1E1E1E?style=flat-square&logo=raylib&logoColor=white)](https://www.raylib.com/)
[![Build](https://img.shields.io/badge/Build-GNU%20Make-427819?style=flat-square&logo=gnu&logoColor=white)](Makefile)
[![Tests](https://img.shields.io/badge/Unit%20Tests-5%2F5%20Passing-166534?style=flat-square)](#running-unit-tests)
[![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-44403C?style=flat-square)](#building--running)

*CSE124: Data Structure — Mini Lab Project · Department of Computer Science & Engineering, Daffodil International University*

</div>

---

## Overview

**Call of the Night Spirit** is a 2D four-zone survival shooter built from scratch in **ISO C11** (`5,222` lines across `34` `.c`/`.h` files plus a `122`-line cross-platform `Makefile`). Set inside a `4840×720` scrolling arena viewed through a smooth `1080×720` 2D camera, the player fights escalating zombie waves across four distinct themed environments before facing a two-phase final boss, **The Night Spirit**.

Rather than relying on managed game engines or standard template libraries, every dynamic runtime system is driven directly by **five custom generic (`void *`) abstract data types (ADTs)** implemented without any graphics dependency — verified independently through automated `assert`-based C unit tests (`make test`) and exposed live on the in-game HUD.

---

## Core Data Structures & Algorithms

All five data structures live in pure ISO C11 (`include/ds_*.h` and `src/ds_*.c`), compile with `-std=c11 -Wall -Wextra` with zero warnings, and require **zero raylib headers**.

| Data Structure | Source Files | `GameState` Handle(s) | Gameplay Responsibility | Key Complexity |
| :--- | :--- | :--- | :--- | :--- |
| **Doubly Linked List** | `ds_list.h` / `ds_list.c` | `g->zombies`, `g->pickups` | Living enemies and ground loot; safe arbitrary mid-traversal deletion via 4-case unlink (`list_remove`) without shifting borrowed pointers | Push/Remove: `O(1)` |
| **Singly Linked FIFO Queue** | `ds_queue.h` / `ds_queue.c` | `g->wave_queue` | Escalating wave spawn pipeline (`4 + 3w` enemies per wave) with an empty-tail reset guard (`q->tail = NULL`) for safe multi-wave reuse | Enqueue/Dequeue: `O(1)` |
| **Dynamic Array LIFO Stack** | `ds_stack.h` / `ds_stack.c` | `g->weapons`, `Pool->free_slots` | Pure-LIFO weapon inventory (`Pistol`, `Shotgun`, `SMG`) rotated strictly via auxiliary `Stack *tmp`, plus internal Object Pool free-list tracking; safe `realloc` doubling | Push: `O(1)*` · Pop/Peek: `O(1)` |
| **Zero-Allocation Object Pool** | `ds_pool.h` / `ds_pool.c` | `g->bullets` (`100`), `g->bombs` (`16`) | Single upfront contiguous memory slab + active bitmap + reverse free-slot stack; eliminates runtime `malloc`/`free` churn with bounds, stride-alignment, and double-release checks | Acquire/Release: `O(1)` |
| **Binary Min-Heap** | `ds_heap.h` / `ds_heap.c` | `g->target_heap` | Comparator-driven priority queue ordering surviving zombies by squared Euclidean distance (`dx² + dy²`, no `sqrtf`) for real-time `[Q]` Auto-Aim lock-on | Push/Pop: `O(log n)` · Peek/Clear: `O(1)` |
| **4-Neighbor BFS Flood-Fill** | `assets.c` | Startup pipeline | Pure-C grid Breadth-First Search (`strip_white_flood_grid`) removing outer sprite-sheet backgrounds at startup without erasing bright interior highlights | Startup: `O(W × H)` |
| **Persistent Top-5 Leaderboard** | `score.c` | `scores.txt` | In-place descending kill-count insertion (tie-breaking by wave reached) flushed immediately to disk | Record: `O(K)`, `K ≤ 5` |

---

## Architecture & Module Interconnection

The codebase is organized into **four decoupled tiers** so every gameplay module shares state cleanly via `GameState *g` while keeping internal clocks and helpers private (`static`):

```mermaid
flowchart TB
    L4["Tier 4: Entry Point & 5-Screen Orchestrator<br/>src/main.c — Window, Audio Stream, FSM & Strict 9-Step 60 FPS Loop"]
    L3["Tier 3: 8 Gameplay & Engine Modules (src/*.c + include/*.h)<br/>player · weapon · combat · zombie · pickup · world · assets · score"]
    L2["Tier 2: Shared Runtime State Hub<br/>include/game.h + src/game.c — GameState, game_init(), game_free()"]
    L1["Tier 1: 5 Pure ISO C11 Custom Data Structures (Zero raylib)<br/>ds_list · ds_queue · ds_stack · ds_pool (uses ds_stack) · ds_heap"]
    T["Standalone Unit Tests<br/>tests/test_*.c — make test (No raylib required)"]
    R["External Graphics & Audio<br/>raylib 5.x + OS Native Libraries"]

    L4 -->|"drives 60 FPS"| L3
    L3 -->|"passes GameState *g"| L2
    L2 -->|"owns 7 ADT handles"| L1
    L4 --> R
    L3 --> R
    T -->|"links directly"| L1
```

### Deterministic Per-Frame Update Order (`src/main.c`)
On every 60 FPS gameplay frame (`Screen_Play`), modules execute in strict dependency order to preserve pointer and memory safety:
1. `player_update(&game)` — Normalized WASD movement and separate-axis X/Y wall sliding
2. `weapon_update(&game)` — Pure-LIFO weapon stack rotation (`Tab` / Mouse Wheel)
3. `combat_fire(&game)` & `combat_throw_bomb(&game)` — `O(1)` Object Pool slot acquisition
4. `combat_update(&game)` — Bullet/bomb physics, wall/enemy hit detection, chain blasts, `O(1)` pool release
5. `zombies_update(&game)` — FIFO wave dequeuing, enemy/boss AI, loot drops, and `O(1)` removal + `free()` of dead enemies
6. `world_update(&game)` — One-way zone seals (`10 / 25 / 45 / 65` kills), weather particles, and smooth camera clamping
7. `combat_update_targets(&game)` — `O(1)` `heap_clear()` + Min-Heap rebuild **strictly from surviving zombies** (zero dangling pointers)
8. `pickups_update(&game)` — Loot pickup contact, weapon refills, and expiry cleanup

---

## Gameplay Features & Progression

### Four Progressive One-Way Zones (`4840 × 720`)
| Stage | Zone | Unlock Condition | Highlights |
| :---: | :--- | :--- | :--- |
| **1** | **Blood-Moon Courtyard** | Starting Zone | Manual/auto-aim HUD introduction, Walker waves, graveyard cover props |
| **2** | **Cursed Catacombs** | `10` Kills (Seal 1) | Runners & heavy Tanks join the wave queue; Zone 1 locks behind the player |
| **3** | **Dead Streets** | `25` Kills (Seal 2) | Multi-circle vehicle cover steering, slanted rain with `O(1)` splash recycling |
| **4** | **Crimson Canyon** | `45` Kills (Seal 3) | Pre-boss wave escalation → **The Night Spirit (`1200 HP`)** awakens at `65` kills |

### Arsenal & Controls
| Input | Action |
| :--- | :--- |
| `W` `A` `S` `D` | Move hero (diagonal-normalized with smooth axis wall sliding) |
| `Mouse Move` | Aim weapon in world space |
| `Left Click (LMB)` | Fire equipped weapon (`Pistol` unlimited · `Shotgun` 5-pellet burst · `SMG` rapid fire) |
| `Right Click (RMB)` / `G` | Throw chain-detonating bomb (pooled, max 16 active) |
| `Tab` / `Mouse Wheel` | Cycle weapon inventory (pure-LIFO Stack rotation) |
| `Q` | Toggle **Binary Min-Heap Auto-Aim** ON / OFF |
| `ESC` | Return to Main Menu (safely invokes `game_free()`) |
| `ENTER` | Replay immediately from Victory / Game Over screen |

---

## Building & Running

### Prerequisites
- **C Compiler:** GCC or Clang supporting `-std=c11`
- **Build Tool:** GNU `make`
- **Graphics/Audio Library:** [raylib 5.x](https://www.raylib.com/) *(only required for the game; unit tests build without raylib)*

### Quick Start

```bash
git clone https://github.com/scatterfahad/Call-of-the-Night-Spirit.git
cd Call-of-the-Night-Spirit
```

#### Windows (MSYS2 / MinGW64 or w64devkit)
The `Makefile` defaults to `RAYLIB_DIR=C:/raylib/w64devkit` and automatically passes `-idirafter` so raylib's bundled headers never conflict with MSYS2's standard library headers:
```bash
make run
# Or specify a custom raylib installation folder:
make run RAYLIB_DIR=D:/path/to/raylib
```

#### macOS (Homebrew)
```bash
brew install raylib
make run
```

#### Linux (Debian / Ubuntu / Fedora / Arch)
```bash
# Install raylib via your package manager (with pkg-config), then:
make run
```

### Useful `Makefile` Targets
| Command | Description |
| :--- | :--- |
| `make` / `make all` | Compile `src/ds_*.c` to `src/ds_*.o` and link `game` / `game.exe` |
| `make run` | Build and launch the game immediately |
| `make test` | Build and run all 5 standalone data-structure unit test suites (**no raylib required**) |
| `make info` | Print detected OS, compiler flags, raylib paths, game sources, and test binaries |
| `make clean` | Remove all compiled `.o` object files, test binaries, and game executables |

---

## Running Unit Tests

All five data structures can be built and verified on any machine with GCC and GNU Make — **even without raylib installed**:

```bash
make test
```

Expected output:
```text
== tests/test_heap
  heap_create OK
  heap sorted pop + duplicates + growth OK
  heap small case OK
  heap_clear OK
  heap auto-aim OK
== tests/test_list
  list_create OK | list_push_back OK | list_push_front OK | list_remove OK
== tests/test_pool
  pool_create OK | pool full OK | pool release/reuse/clear OK
  pool double release OK | pool invalid release OK | pool iterate OK
== tests/test_queue
  queue_create OK | queue_enqueue OK | queue_dequeue OK | queue reuse OK
  ALL QUEUE TESTS PASSED
== tests/test_stack
  stack_create OK | stack push/pop/peek OK | stack grow OK
ALL TESTS PASSED
```

---

## Project Structure

```text
Call-of-the-Night-Spirit/
├── Makefile                  # Cross-platform build (Windows/macOS/Linux) + raylib-free make test
├── scores.txt                # Persistent top-5 high-score leaderboard
├── include/                  # 14 public C11 headers (451 lines)
│   ├── ds_list.h             # Doubly Linked List API
│   ├── ds_queue.h            # Singly Linked FIFO Queue API
│   ├── ds_stack.h            # Dynamic Array LIFO Stack API
│   ├── ds_pool.h             # Zero-Allocation Object Pool API
│   ├── ds_heap.h             # Generic Binary Min-Heap API
│   ├── game.h                # Central GameState struct & init/free API
│   ├── assets.h              # Texture/sprite atlas & BFS loader API
│   ├── world.h               # 4-zone arena, collision, seals & camera API
│   ├── player.h              # Hero movement, wall-slide & muzzle API
│   ├── weapon.h              # Weapon definitions & LIFO stack API
│   ├── combat.h              # Pooled bullets/bombs & Min-Heap auto-aim API
│   ├── zombie.h              # Wave spawning, enemy AI & Night Spirit boss API
│   ├── pickup.h              # Timed ground loot API
│   └── score.h               # Top-5 file persistence API
├── src/                      # 15 ISO C11 source modules (4,471 lines)
│   ├── ds_list.c             # (103 lines)
│   ├── ds_queue.c            # (80 lines)
│   ├── ds_stack.c            # (67 lines)
│   ├── ds_pool.c             # (106 lines)
│   ├── ds_heap.c             # (129 lines)
│   ├── game.c                # (49 lines)  — Paired container init & leak-free teardown
│   ├── main.c                # (281 lines) — 5-screen FSM, audio & 60 FPS update loop
│   ├── player.c              # (373 lines) — Hero physics, wall-sliding & animations
│   ├── weapon.c              # (171 lines) — Pure-LIFO weapon rotation & ammo fallback
│   ├── combat.c              # (417 lines) — Pooled bullets, chain bombs & Min-Heap auto-aim
│   ├── zombie.c              # (654 lines) — Wave queue, list deaths, steering & 2-phase boss
│   ├── pickup.c              # (148 lines) — Loot drops, bobbing animation & expiration
│   ├── world.c               # (1,486 lines) — 4 zones, algebraic tiles, 33 props & weather
│   ├── assets.c              # (309 lines) — Startup 4-neighbor BFS sprite white-stripping
│   └── score.c               # (98 lines)  — Sorted top-5 scores.txt persistence
└── tests/                    # 5 standalone unit test suites (300 lines, zero raylib)
    ├── test_list.c
    ├── test_queue.c
    ├── test_stack.c
    ├── test_pool.c
    └── test_heap.c
```

---

## Team & Academic Credits

Developed for **CSE124: Data Structure** at the **Department of Computer Science and Engineering, Daffodil International University (DIU)**.

- **Supervisor:** MD. Jakaria Zobair (MJZ), Lecturer, Dept. of CSE, DIU
- **Stakeholder:** Mr. Mehadi Hasan, Programming and Problem Solving (PPS) Faculty, Dept. of CSE, DIU

| Team Member | Student ID | Role & Contribution |
| :--- | :---: | :--- |
| **Abdullah Al Fahad** *(Team Leader)* | `261-15-316` | Core Architecture (`game.c`, `main.c`, `Makefile`), Object Pool (`ds_pool`) & Binary Min-Heap (`ds_heap`), Combat & Auto-Aim (`combat.c`), 4-Zone World (`world.c`), Git Integration & Debugging |
| **Shinjan Talukder** | `261-15-189` | Wave Queue (`ds_queue`) & Doubly Linked List (`ds_list`), Enemy AI & Night Spirit Boss (`zombie.c`), BFS Asset Pipeline (`assets.c`), Automated Unit Testing (`make test`) & Complexity Analysis |
| **Shahanaz Airin** | `261-15-438` | Information Collection, Requirement Analysis, UI/HUD Review & Playtesting, Project Planning, Presentation Preparation & Project Report Documentation |
| **Shahrea Ahmed** | `261-15-391` | Information Collection, Stakeholder Coordination (Mr. Mehadi Hasan), System Flowchart & Architecture Diagrams, Project Planning, Presentation Preparation & Project Report Documentation |
| **Narattum Saha** | `261-15-267` | Dynamic Stack (`ds_stack`) & Pure-LIFO Weapon Inventory (`weapon.c`), Player Controls (`player.c`), Ground Pickup System (`pickup.c`), High-Score File Persistence (`score.c`, `scores.txt`) & QA Debugging |

---

## License & Acknowledgments

- Built with **[raylib](https://www.raylib.com/)** (zlib/libpng license).
- Developed as an academic open-source project for **CSE124: Data Structure** at Daffodil International University.
