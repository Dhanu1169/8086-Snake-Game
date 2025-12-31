# 🐍 Snake Game using 8086 Assembly Language (COA Project)

## 📌 Project Overview
This project is a **Snake Game implemented using 16-bit 8086 Assembly Language** as part of a **Computer Organization and Architecture (COA)** course.  
The game runs in **real mode** and is executed using the **emu8086 emulator**.

The objective of the game is to control the snake using keyboard inputs, eat apples to increase the score and snake length, and avoid collisions with borders or the snake’s own body.

---

## 🎮 Features
- 16-bit real-mode 8086 assembly program  
- Snake movement using **W, A, S, D** keys  
- Apple generation at random positions  
- Score tracking and display  
- Snake grows after eating an apple  
- Increasing speed as score increases  
- Collision detection with walls and body  
- Game over screen with final score  
- Keyboard interrupt handling  

---

## 🛠️ Technologies & Tools Used
- **Assembly Language (8086 – 16 bit)**
- **emu8086 Emulator**
- **Visual Studio Code** (for editing)
- **DOS / BIOS interrupts**
- **Direct video memory access (B800h)**

---

## ⚙️ How to Run the Project

### Prerequisites
- emu8086 installed on your system
- Visual Studio Code (optional, for editing)

### Steps to Run
1. Open the project folder in **VS Code**
2. Edit the `snake.asm` file if needed
3. Open **emu8086**
4. Click **File → Open** and select `snake.asm`
5. Click **Compile**
6. Click **Run**
7. Control the snake using:
   - `W` → Move Up
   - `A` → Move Left
   - `S` → Move Down
   - `D` → Move Right
   - `Q` → Quit game

---

## 🧠 COA Concepts Used
- 8086 Architecture
- 16-bit Real Mode Execution
- Segment Registers (CS, DS, ES, SS)
- Interrupt Handling (Keyboard Interrupt)
- BIOS & DOS Interrupts
- Memory Addressing
- Stack Operations
- Loops and Conditional Jumps
- I/O Port Programming
- Direct Video Memory Access

---

## 📂 Project Structure

8086-Snake-Game/
│
├── snake.asm # Main assembly source code
├── README.md # Project documentation
├── .gitignore # Ignored compiled files


---

## 🎓 Academic Use
This project is suitable for:
- COA Lab Submissions
- Assembly Language Practice
- Viva / Practical Examinations
- Demonstrating low-level programming skills

---

## 👤 Author
**Dhanunjaya Reddy**  
B.Tech Student – Computer Science  
(8086 Assembly / COA Project)

---

## 📄 License
This project is for **educational purposes only**.
