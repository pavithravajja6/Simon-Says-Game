# Simon Says Game 🎮

A classic browser-based **Simon Says** memory game built from scratch using **HTML, CSS, and Vanilla JavaScript**. Test your memory by repeating an increasingly long sequence of flashing colored pads.

## ✨ Features
* **Random Sequence Generation:** Generates a new random color step on every level.
* **Step-by-Step Input Validation:** Checks each player click in real time against the game sequence.
* **High Score Tracking:** Tracks and updates your highest score during the session.
* **Visual Feedback:** Distinct flash animations for system sequence cues, user clicks, and game-over states.
* **Clean, Dependency-Free Code:** Built purely with core DOM manipulation and CSS Flexbox—no external libraries or frameworks.

## 🛠️ Technologies Used
* **HTML5** – Semantic structure for the game board and score display
* **CSS3** – Flexbox grid layout, button styling, and flash state classes
* **JavaScript (ES6)** – DOM manipulation, event listeners, array state management, and `setTimeout` animations

## 🕹️ How to Play
1. Press **any key** on your keyboard to start the game.
2. Watch which colored pad flashes on **Level 1**.
3. Click the pads in the **exact order** they were shown from the beginning of the sequence.
4. Each correct round advances you to the next level and adds one new step to the sequence.
5. Clicking the wrong pad ends the game, updates your high score if beaten, and lets you press any key to play again.

## 🚀 Getting Started
To run the project locally:

1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the project folder:
   ```bash
   cd Simon-Says-Game
   ```
3. Open `index.html` in any web browser.

## 📂 Project Structure
```text
├── index.html   # Game layout and DOM elements
├── style.css    # 2x2 grid layout, colors, and flash animations
└── app.js       # Game loop, sequence logic, and event handling
```
