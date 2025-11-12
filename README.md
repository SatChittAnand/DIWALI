
# ✨ Elegant Diwali Fireworks 🎆

Celebrate the Festival of Lights with this elegant, interactive fireworks animation built using HTML5 Canvas and JavaScript. Designed to evoke joy and wonder, this project features dynamic particle trails, cursor-triggered sparkles, randomized firework bursts, and ambient animations like twinkling stars and floating lanterns—all set against a glowing night sky.

## 🌟 Features

- **Interactive cursor effects**: Move your mouse to trigger sparkles and occasional fireworks.
- **Auto-launching fireworks**: Random bursts light up the canvas every second.
- **Smooth particle trails**: Each firework leaves behind a glowing trail for added realism.
- **Twinkling stars**: A subtle starfield adds depth and serenity to the night sky.
- **Floating lanterns**: Gentle lanterns drift upward, symbolizing hope and blessings.
- **Glowing festive header**: A pulsing “Happy Diwali” greeting radiates warmth and celebration.
- **Responsive design**: Adapts to any screen size with full-window canvas.

## 🚀 How to Run

1. Clone or download the repository.
2. Open `index.html` in any modern browser.
3. Enjoy the show and share the joy!

## 🎨 Customization Tips

### 🔥 Fireworks
- Adjust frequency via `setInterval(launchRandomFirework, 1000)` in `script.js`.
- Modify particle colors, speed, and trail length in the `Particle` and `Firework` classes.
- Add shape variations like stars or hearts using custom draw functions.

### 🌠 Twinkling Stars
- Use an array of star objects with randomized opacity.
- Animate with `Math.random()` to simulate twinkle.

### 🏮 Floating Lanterns
- Create `Lantern` class with slow upward motion.
- Vary opacity and speed for realism.

### 💫 Glowing Text
Add this to `style.css` for a pulsing header:

```css
@keyframes glow {
  0% { text-shadow: 0 0 10px #ffcc00; }
  50% { text-shadow: 0 0 20px #ff6600; }
  100% { text-shadow: 0 0 10px #ffcc00; }
}

h1 {
  animation: glow 2s infinite;
  color: #fff;
  font-family: 'Segoe UI', sans-serif;
  text-align: center;
}
```

### 🔊 Sound Effects (Optional)
- Use Web Audio API to add crackling or burst sounds on firework launch.

## 📸 Perfect For

- Diwali greetings and digital cards
- Personal or portfolio websites
- Event landing pages
- Creative coding showcases
- Cultural tech workshops and demos

## 🛠️ File Structure

```
📁 DIWALI/
├── index.html         # Main HTML file with canvas and greeting
├── style.css          # Glowing text, background, and animation styles
├── script.js          # Fireworks, particles, stars, and lantern logic
└── README.md          # Project overview and instructions
```

## 💡 Inspiration

This project blends creative coding with cultural celebration—bringing joy, light, and interactivity to the screen. Inspired by the spirit of Diwali, it’s a tribute to tradition through technology.

## 🙌 Contributions Welcome

Feel free to fork, enhance, or remix this project for other festivals like New Year, Christmas, or Holi. PRs and stars are always appreciated!

---

🪔 Wishing you a bright, safe, and sparkling Diwali!  
Made with ❤️ and JavaScript.
```
