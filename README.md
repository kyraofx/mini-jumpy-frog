# Jumpy Frog

A lightweight browser game in which a frog swims through moving underwater obstacles, built using vanilla JavaScript and the HTML Canvas API.

*Part of [Workshop](https://github.com/kyraofx/workshop) — a collection of hands-on technical learning projects.*

**Category:** Game Development  
**Learning Focus:** Browser Game Development  
**Created:** [Month, Year]  
**Status:** Completed  
**Availability:** Live Demo

## Overview

Jumpy Frog was created to explore browser-based game development, animation, game physics, and programming logic using JavaScript.

Players control a frog swimming through underwater kelp, avoiding obstacles and earning points as they progress. All game visuals are rendered directly through the Canvas API without external image assets or game engines.

## Features

- Start, playing, and game-over states
- Keyboard, mouse, and touch controls
- Randomized obstacle gaps
- Score tracking
- Gravity and movement mechanics
- Collision detection
- Obstacle recycling
- Canvas-rendered underwater environment
- Responsive desktop and mobile layout

## Technologies

- HTML
- CSS
- Vanilla JavaScript
- Canvas API
- GitHub Pages

## How It Works

1. The player starts the game using keyboard, mouse, or touch input.
2. The animation loop continuously updates and renders the game.
3. Gravity affects the frog's movement, while player input moves it upward.
4. Kelp obstacles move across the screen with randomized gaps.
5. Collision detection determines whether the frog hits an obstacle or screen boundary.
6. The score increases whenever the frog successfully passes an obstacle.
7. The game-over state allows the player to restart.

## Key Technical Concepts

- **Canvas rendering:** Draws game characters, obstacles, and environments directly in JavaScript.
- **Animation loop:** Uses `requestAnimationFrame()` to update and render the game.
- **State management:** Tracks the start, playing, and game-over states.
- **Game physics:** Simulates gravity and upward movement.
- **Collision detection:** Identifies contact between the frog, obstacles, and screen boundaries.
- **Object recycling:** Repositions obstacles after they leave the screen.
- **Event handling:** Processes keyboard, mouse, and touch input.

## Controls

| Control | Action |
|---|---|
| `Space` | Start, swim upward, or restart |
| Click or tap | Start, swim upward, or restart |

## Project Structure

- `index.html` — Application structure and game canvas
- `style.css` — Visual styling and responsive layout
- `script.js` — Game logic, animation, physics, and controls
- `prompting_process.md` — Development and prompting documentation
- `README.md` — Project documentation

## How to Run

### Live Demo

[Play Jumpy Frog](https://kyraofx.github.io/mini-jumpy-frog/)

### Run Locally

Clone the repository:

```bash
git clone https://github.com/kyraofx/mini-jumpy-frog.git
cd mini-jumpy-frog
```

Open `index.html` in your browser.

No external dependencies, package installation, or build step is required.

---

### About Workshop

Workshop is my personal collection of small technical projects created to explore technologies through hands-on learning and experimentation.

Projects are intentionally limited in scope. They may be deployed, run locally, remain experimental, or be unfinished. They are not intended for production use or active maintenance.
