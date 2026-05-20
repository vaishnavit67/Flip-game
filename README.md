# Flip Game Solver & Algorithm Visualizer

An interactive JavaFX application that demonstrates multiple algorithmic approaches for solving the classic **Lights Out / Flip Game** puzzle.

The project combines:
- puzzle simulation,
- algorithm visualization,
- performance analysis,
- and parallel execution

to compare how different algorithms behave on the same board configuration in real time.

---

## Overview

The Flip Game is played on a grid where each cell can be either ON or OFF.

Clicking a tile flips:
- the selected tile,
- the tile above,
- below,
- left,
- and right.

The objective is to transform the board into the target state using valid moves.

This project focuses not only on gameplay, but also on exploring how different algorithmic paradigms solve the puzzle.

---

## Features

- Manual gameplay mode
- Real-time board animations
- Four independent solving algorithms
- Side-by-side algorithm visualization
- Parallel solver execution using multithreading
- Performance comparison dashboard
- Bitmask-based state representation
- JavaFX-based interactive UI

---

## Algorithms Implemented

### Greedy + Graph-Based Solver

#### Approach
- Tries all possible first-row flip combinations
- Forces remaining rows greedily
- Evaluates the resulting board configuration

#### Concepts Used
- Graph traversal
- Heuristic optimization
- State transitions

#### Complexity

```text
O(2^N × N²)
```

---

### Dynamic Programming / BFS Solver

#### Approach
- Represents the board as a bitmask
- Uses BFS to explore states level-by-level
- Stores visited states to avoid recomputation

#### Concepts Used
- Dynamic Programming
- Breadth First Search (BFS)
- Bitmask optimization
- State compression
- Memoization

#### Key Property
The first valid solution found guarantees the minimum number of moves.

#### Complexity

```text
O(N² × 2^(N²))
```

---

### Backtracking Solver

#### Approach
- Recursively explores all possible move combinations
- Uses pruning to reduce unnecessary exploration
- Tracks optimal solutions dynamically

#### Concepts Used
- Recursive search
- Decision trees
- Branch pruning
- Exhaustive exploration

#### Limitation
Computationally expensive for larger boards.

---

### Divide & Conquer Solver

#### Approach
- Divides the board into smaller regions
- Attempts solving regions independently
- Combines regional solutions progressively

#### Concepts Used
- Divide & Conquer
- Recursive decomposition
- Regional state solving

---

## Parallel Execution

All four algorithms can run simultaneously using multithreading for side-by-side comparison.

```java
ExecutorService executor = Executors.newFixedThreadPool(4);
```

This enables:
- synchronized solving,
- real-time visualization,
- and performance comparison.

---

## Performance Analysis

The application includes an analysis dashboard that compares:
- execution time,
- move count,
- completion behavior,
- and solver efficiency

across multiple generated boards.

The analysis section includes:
- charts,
- tables,
- board previews,
- and algorithm statistics.

---

## Technical Concepts Demonstrated

This project demonstrates:
- Dynamic Programming
- Breadth First Search (BFS)
- Backtracking
- Greedy Algorithms
- Divide & Conquer
- Bitmask Manipulation
- State Compression
- Parallel Computing
- JavaFX Animation
- Graph-Based Problem Solving

---

## Tech Stack

- Java
- JavaFX
- Data Structures & Algorithms
- Multithreading / ExecutorService
- Bit Manipulation
- Object-Oriented Programming

---

## Project Structure

## Project Structure

```text
Flip-Game/
│
├── .vscode/
├── bin/
├── images/
│
├── src/
│   └── pck/
│       ├── FlipGame_Backtracking.java
│       ├── FlipGame_DC.java
│       ├── FlipGame_Demo.java
│       ├── FlipGame_DP.java
│       └── FlipGame_Greedy.java
│
├── .classpath
├── .project
└── README.md
```

---

## How to Run

### Prerequisites

- Java 11 or higher
- JavaFX SDK

---

### Compile

```bash
javac --module-path /path/to/javafx/lib \
--add-modules javafx.controls,javafx.fxml \
-d out src/*.java
```

---

### Run

```bash
java --module-path /path/to/javafx/lib \
--add-modules javafx.controls,javafx.fxml \
-cp out FlipGame_Demo
```

---

## VM Arguments for JavaFX

If running from an IDE such as IntelliJ IDEA or Eclipse:

```text
--module-path "PATH_TO_FX" --add-modules javafx.controls,javafx.fxml
```

Example:

```text
--module-path "C:\javafx-sdk-24\lib" --add-modules javafx.controls,javafx.fxml
```

---

## Screenshots

### Main Gameplay

![Gameplay](images/Flip_Game_demo.png)

### Algorithm Visualization

![Algo Visual 1](images/Comparision1.png)
![Algo Visual 1](images/Comparision2.png)

### Analysis Dashboard

![Algo Analysis](images/Analysis.png)

---

## What This Project Demonstrates

This project focuses on:
- algorithm visualization,
- comparative analysis,
- optimization techniques,
- and computational problem solving.

It acts as both:
- a playable puzzle game,
- and an educational algorithm analysis platform.

---

## License

This project was developed for educational purposes to demonstrate algorithm analysis, visualization, and JavaFX application development.