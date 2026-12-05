# Geode Bobbin — Crystal Thread Puzzle

A single-file HTML5 Canvas puzzle game where you wind a glowing thread across a 5x5 crystal grid to match the target colour sequence while avoiding dark shard obstacles.

## How to Run
Open `index.html` directly in any modern desktop or mobile web browser — no build step or server required.

## Gameplay & Controls
- **Tap / Click** an orthogonally adjacent crystal (up, down, left, right) to extend the glowing thread.
- Match the **Target Pattern** sequence displayed at the top of the board.
- Avoid **dark shard (×)** tiles and never revisit a crystal already in your path.
- **Undo (↶ Undo)**: Remove the last thread segment.
- **Restart (↻ Restart level)**: Reset the current level board and move counter.

## Levels & Scoring
- **2 handcrafted levels** with increasing target pattern lengths (4 and 6 crystals).
- **Score formula**: `Math.max(30, 120 - moves * 5)` points earned per completed level.