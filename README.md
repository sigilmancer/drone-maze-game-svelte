# 🛸 2D Drone Labyrinth Visualiser

An interactive web application built with Svelte and TypeScript that visualises randomised maze creation and autonomous graph traversal algorithms in real-time. 

## 🛠️ Tech Stack & Highlights
* **Svelte & TypeScript**: High-performance, reactive UI updates with zero-overhead compile times.
* **Procedural Generation**: Implements a randomised **Wall-Carving (Depth-First Search)** algorithm to generate perfect, unsolvable-loop-free grids.
* **Algorithmic Path Animation**: Features an interactive asynchronous autopilot tracker that allows users to physically watch the drone's recursive search and backtracking logic step-by-step.
* **CSS Grid Engine**: Dynamic board layouts designed using modular grid structures with localised item coordinate debugging indicators.

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Launch the Development Server
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser to play and visualise!

### 3. Production Build
```bash
npm run build
```

## 🎮 How it Works
1. **Manual Mode**: Test the maze layout configuration using the interactive directional navigation pad (North, East, South, West).
2. **Auto-Pilot Engine**: Click **Start Auto-Pilot** to watch a real-time, animated Depth-First Search exploration execute. The drone drops localised markers, detects boundary collisions, handles dead ends, and backtracks cleanly until it secures the battery.

## 📸 Interface Preview
```text
   🛸 Drone Maze Visualiser 🛸
   [ Generate Random Maze ] [ Start Auto-Pilot ]
   Drone Location: (1, 1)

   +---+---+---+---+---+

   | 🛸| # | . | . | . |  (# = Wall, . = Walkable)
   +---+---+---+---+---+

   | . | # | # | # | . |
   +---+---+---+---+---+

   | . | . | . | # | 🔋|  (🔋 = Battery)
   +---+---+---+---+---+
```
