# UB Snake

A classic Snake game built with vanilla JavaScript and HTML5 Canvas. Guide the snake to eat food and grow longer while avoiding obstacles and the game boundaries.

![UB Snake preview](./preview.png)

## 🎮 Features

- 🐍 Classic snake gameplay mechanics
- 🎯 Food collection system
- 🎨 Smooth graphics and animations
- ⌨️ Keyboard controls
- 📱 Responsive design
- 🏆 Score tracking
- 🎵 Sound effects (optional)
- 💪 Increasing difficulty

## 🛠️ Tech Stack

- HTML5 Canvas
- Vanilla JavaScript
- CSS3

## 🚀 Getting Started

### Installation

1. Clone the repository or download the files
2. Open `index.html` in your web browser

### How to Play

- **Arrow Keys** - Move the snake (Up, Down, Left, Right)
- **Space** - Start/Pause game
- Eat the food (red square) to grow longer
- Avoid hitting the walls or yourself
- The game ends if you collide with a boundary or your own body

## 🎮 Game Rules

1. The snake starts with a small length
2. Food appears randomly on the game board
3. Each food eaten increases your score
4. The snake grows after eating food
5. Game speed increases as the score increases
6. Colliding with walls or yourself ends the game

## 📁 Project Structure

```
ub-snake/
├── index.html       # Game HTML
├── script.js        # Game logic
├── style.css        # Styling
├── README.md        # This file
└── LICENSE          # MIT License
```

## 🎨 Customization

### Adjust Game Speed

Edit `script.js` to modify the initial game speed:
```javascript
const GAME_SPEED = 100; // milliseconds
```

### Change Colors

Edit `style.css` to customize the game appearance:
```css
canvas {
  background-color: #000;
}
```

### Modify Grid Size

Adjust the grid dimensions in `script.js`:
```javascript
const GRID_SIZE = 20; // pixels
const CANVAS_WIDTH = 400;
const CANVAS_HEIGHT = 400;
```

## 🐛 Troubleshooting

### Game not responding to keyboard
- Make sure the game window is focused
- Check browser console for errors
- Try a different browser

### Poor performance
- Close other browser tabs
- Update your browser
- Try a different device

## 🌐 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ Mobile browsers

## 📜 License

MIT License - Copyright (c) 2025 Abhijith Krishna G

See [LICENSE](LICENSE) for details.

## 📧 Contact

- GitHub: [@yourusername](https://github.com/yourusername)
- Live Demo: [ub-snake.vercel.app](https://ub-snake.vercel.app)

---

Made with ❤️ by Abhijith Krishna G
