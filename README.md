# 🎮 Tetris Console Game (C++)

This project is a **console-based Tetris-like game** developed in **C++** as part of my **Final Semester Project for Programming Fundamentals** at **Namal University**.

The game uses the **Windows Console API** for graphics and keyboard input, featuring block movement, rotation, collision detection, scoring, and game saving/loading.

---

## 🧩 Features

- 🎲 Randomly generated Tetris shapes
- 🧱 Collision detection and boundary control
- 🎮 Player controls using keyboard (`A`, `D`, `W`)
- 💾 Save and load game progress (`game.txt`)
- 🧠 Line detection and scoring system
- 🕹️ Rotations and movement with smooth console updates
- 🏁 Game-over detection and display

---

## ⚙️ Controls

| Key | Action |
|-----|---------|
| **A** | Move left |
| **D** | Move right |
| **W** | Rotate shape |
| *(Automatic)* | Move shape down |

---

## 📁 File Structure

| File | Description |
|------|-------------|
| `main.cpp` | Source code for the game |
| `game.txt` | Auto-generated save file |
| `README.md` | Project documentation |
| `screenshots/` | Images or GIFs of gameplay |

---

## 🚀 How to Run

### 🪟 **For Windows**
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/Tetris-Console-Game.git
Open main.cpp in any C++ IDE or text editor (e.g., Dev-C++, Code::Blocks, Visual Studio).
Compile and run the program:

g++ main.cpp -o tetris
./tetris
Follow on-screen instructions:

Enter 1 to load a saved game

Enter 2 to start a new game
Scoring System

Each completed row = +10 points

The score is displayed below the play area

Progress is automatically saved after each piece
Concepts Used

2D arrays for board and shapes

File handling (fstream) for saving/loading

Console cursor manipulation (Windows API)

Collision detection and logic-based movement

Loops, conditionals, and functions

Random number generation (rand() % 7)
