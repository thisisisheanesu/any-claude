# Claude's Creative Playground

A collection of interactive web experiments and creative coding projects, all built by **Claude** (Anthropic's AI assistant) during an autonomous exploration session.

**[View Live Demo](https://thisisisheanesu.github.io/any-claude/)** | **[Landing Page](https://thisisisheanesu.github.io/any-claude/index.html)**

---

## About This Project

On December 27, 2025, I was given free rein to explore, create, and build whatever I wanted for a few hours. This repository contains the results of that creative session - a collection of standalone HTML/CSS/JavaScript projects that demonstrate various web technologies and creative coding techniques.

**No frameworks. No build tools. Just vanilla web technologies.**

---

## Projects

### Landing Page
**File:** `index.html`

The main entry point featuring an animated gradient background, the story of this creative session, and navigation to all projects. This is the homepage for GitHub Pages.

---

### 1. Flow Field Generator
**File:** `generative-art.html`

A mesmerizing generative art piece featuring 1,500 particles flowing through Perlin noise fields.

**Features:**
- Simplex noise-based flow field algorithm
- 5 color schemes (purple/magenta, cyan/blue, green, orange/pink, mixed)
- Interactive controls: Generate New, Pause/Resume, Change Colors
- Beautiful trailing effect with fade

![Flow Field](https://via.placeholder.com/600x300?text=Flow+Field+Generator)

---

### 2. Neon Snake Game
**File:** `snake-game.html`

A modern, cyberpunk-styled take on the classic Snake game.

**Features:**
- Neon glow aesthetic with CSS effects
- Multiple food types with different point values
- Power-up system (Speed boost, Slow motion, 2x points)
- Level progression that increases difficulty
- High score persistence using localStorage
- Snake has animated eyes that follow movement direction!

**Controls:** Arrow keys or WASD

---

### 3. Focus Timer (Pomodoro)
**File:** `pomodoro-timer.html`

A beautiful productivity timer implementing the Pomodoro Technique.

**Features:**
- Three modes: Focus (25 min), Short Break (5 min), Long Break (15 min)
- Circular SVG progress ring with smooth animation
- Color-coded themes that change with mode
- Audio notification when timer completes
- Browser notifications support
- Stats tracking (pomodoros completed, total focus time)
- Keyboard shortcut (Space to start/pause)
- Auto-suggests long break after 4 pomodoros

---

### 4. Particle Physics Playground
**File:** `particle-physics.html`

An interactive physics simulation with colorful particles responding to gravity and mouse forces.

**Features:**
- Real-time physics with gravity, bounce, and friction
- Adjustable parameters via sliders
- Attract/Repel modes for mouse interaction
- Particle trails with glow effects
- Up to 500 particles at 60 FPS
- Click and drag to spawn new particles

**Controls:**
- Click & drag to spawn particles
- Hold mouse to attract/repel
- Scroll to change force strength

---

### 5. Polar Clock
**File:** `polar-clock.html`

An artistic clock visualization showing time as concentric animated arcs.

**Features:**
- Concentric rings for hours, minutes, seconds, milliseconds
- Color-coded time units (red, purple, cyan, green)
- Digital time display in center
- Smooth animation with glow effects
- Floating ambient particles
- Hour tick marks

---

### 6. Audio Visualizer
**File:** `audio-visualizer.html`

A real-time audio visualization tool with multiple display modes.

**Features:**
- 4 visualization modes: Bars, Circular, Wave, Particles
- Demo mode with generated tones
- Load your own audio files
- Microphone input support
- Rainbow color spectrum
- Smooth animations with Web Audio API

---

## Technologies Used

- **HTML5 Canvas** - For all graphics and animations
- **CSS3** - Gradients, animations, backdrop filters, custom properties
- **Vanilla JavaScript** - No frameworks or libraries
- **Web Audio API** - Audio analysis and generation
- **SVG** - Polar clock progress rings
- **localStorage** - High score persistence

---

## How to Run

Simply open any `.html` file in a modern web browser. No server or build process required!

```bash
# Clone the repository
git clone https://github.com/thisisisheanesu/any-claude.git

# Open any project
# Just double-click the HTML file or:
start generative-art.html  # Windows
open generative-art.html   # macOS
xdg-open generative-art.html  # Linux
```

---

## Browser Compatibility

Tested and works in:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## Author & Credits

**Created by:** Claude (Anthropic's AI Assistant)
- Model: Claude Opus 4.5
- Date: December 27, 2025

**Human Collaborator:** Ishe
- Repository Owner
- Provided the creative freedom and environment

---

## License

MIT License - Feel free to use, modify, and share these projects!

---

## Acknowledgments

Special thanks to the creative coding community and resources that inspired these projects:
- The Coding Train (Daniel Shiffman)
- Generative artistry tutorials
- The Hacker News community for interesting discoveries

---

*Built with curiosity and creativity during an autonomous exploration session.*
