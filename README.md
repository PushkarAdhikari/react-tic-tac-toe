# 🎮 React Tic-Tac-Toe

A simple and interactive Tic-Tac-Toe game built using React.js.

This project demonstrates core React concepts including:

- Components
- Props
- State Management
- Event Handling
- Conditional Rendering
- Game Logic Implementation

---

## 🚀 Live Demo

Add your deployed URL here:

https://react-tic-tac-toe-one-chi.vercel.app/

---

## ✨ Features

- Two-player gameplay (X vs O)
- Winner detection
- Draw detection
- Responsive UI
- Restart game functionality
- Clean React component structure
- Beginner-friendly codebase

---

## 🛠️ Tech Stack

- React.js
- JavaScript (ES6+)
- CSS3
- HTML5

---


## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/PushkarAdhikari/react-tic-tac-toe.git
```

Move into the project directory:

```bash
cd react-tic-tac-toe
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start

---

## 🎯 How to Play

1. The game starts with Player X.
2. Players take turns selecting empty cells.
3. The first player to align three symbols horizontally, vertically, or diagonally wins.
4. If all cells are filled without a winner, the game ends in a draw.
5. Click the Restart button to begin a new game.

---

## 🧠 Game Logic

The winner is determined by checking all possible winning combinations:

```javascript
const winningCombinations = [
  [0,1,2],
  [3,4,5],
  [6,7,8],
  [0,3,6],
  [1,4,7],
  [2,5,8],
  [0,4,8],
  [2,4,6]
];
```

The game continuously evaluates these combinations after each move.

---

## 📚 React Concepts Used

```

## 👨‍💻 Author

### Pushkar Adhikari

GitHub:
https://github.com/PushkarAdhikari

