# Maze

A procedural, terminal-based maze game written from scratch in C, featuring dynamic grid scaling, recursive backtracking generation, and an arcade strike system.

## Overview

This project began as a personal programming challenge to learn the C language and explore low-level game mechanics without external game engines. What started as a simple static grid has evolved into a dynamically scaling arcade game powered by graph algorithms and manual memory management.

## Features

* **Procedural Maze Generation:** Uses a **Randomized Depth-First Search (DFS)** algorithm with recursive backtracking to carve through a solid grid of walls, guaranteeing every level is unique and 100% solvable.
* **Dynamic Grid Scaling:** Powered by `malloc` and `free`, the maze dimensions physically expand as you advance through levels.
* **Arcade Progression & Strike System:** Tracks total player moves and enforces a strict **3-strikes health system**—running out of strikes resets your progress back to Level 1.
* **Zero External Dependencies:** Built purely with standard C libraries for lightweight, fast execution in Linux terminals.

## Evolution of the Project

* **Version 1.0 (Static Foundations):** Launched with a hard-coded `20x20` maze grid where the map layout, spawn point, and exit coordinates were completely static. This phase focused on mastering 2D arrays, nested loops, and terminal keyboard input handling.
* **Version 2.0 (Dynamic & Procedural Architecture):** Replaced the fixed matrix with dynamic heap allocation (`malloc` / `free`) to support growing grid sizes across levels, integrated the Randomized DFS generator, and introduced move tracking alongside the 3-strikes survival mechanic.

## Getting Started

### Prerequisites

* A C compiler (`gcc` or `clang`)
* A POSIX-compliant terminal (Linux / macOS recommended)

### Installation & Running

1. **Clone the repository:**
   ```bash
   git clone https://github.com/xpheonix27/maze
   cd maze
   ```

2. **Compile the source code:**
   ```bash
   gcc -O2 -Wall -Wextra maze.c -o maze
   ```

3. **Run the game:**
   ```bash
   ./maze
   ```

*(Optional)* To play from anywhere in your terminal, move the compiled binary into your local bin directory:
```bash
sudo mv maze /usr/local/bin/
```

## How to Play

* Navigate from the starting point to the exit across increasingly larger procedurally generated grids.
* Keep an eye on your move counter and avoid hitting walls or traps that cost strikes—**3 strikes** sends you back to Level 1.

## Project Structure

```text
maze/
├── maze.c        # Core game loop, memory management, and DFS maze generator
└── README.md     # Project documentation
```

## Roadmap

* Add a `Makefile` for streamlined building and system-wide installation
* High-score and lowest-move tracking across sessions
* Optional 2D graphical mode using Raylib
*
