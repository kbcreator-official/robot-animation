#  Interactive Robot Animation

A single-file, pure HTML/CSS/JavaScript project featuring a glowing sci-fi robot whose eyes follow your mouse cursor. Surrounded by rotating rings, orbiting arcs and floating particles, it runs with **no libraries, no frameworks and no build step**.


##  Features

-  **Eye tracking**: the pupils follow your mouse cursor in real time
-  **Auto blink**: the robot blinks every 4 seconds
-  **Rotating rings and arcs**: multiple neon rings spinning in different directions and speeds
-  **Floating particles**: 15 randomly generated glowing particles
-  **Pulsing inner glow**: a soft breathing light behind the robot
-  **Hover effect**: the robot scales up when you hover over it
-  **Zero dependencies**: just one `.html` file

##  Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/kbcreator-official/robot-animation.git
   ```
2. Open the folder:
   ```bash
   cd robot-animation
   ```
3. Open `interactive_robot_animation.html` in any modern browser.

##  Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Page structure |
| CSS3 | Gradients, keyframe animations, glow effects |
| JavaScript (Vanilla) | Mouse tracking, blinking, particle generation |

##  How It Works

- **Eye tracking:** On every `mousemove` event, the angle and distance between the cursor and the eyes are calculated with `Math.atan2()` and `Math.hypot()`. The pupils are shifted with a CSS `transform`, limited to 8px so they stay inside the eyes.
- **Blinking:** A `setInterval` squashes the eyes with `scaleY(0.1)` and restores them after 150ms.
- **Particles:** Created dynamically with JavaScript, each with a random position, delay and duration.
- **Rings and arcs:** Pure CSS `rotate` animations with different durations (6s to 20s).

##  Customization

- **Glow color:** replace `rgba(0, 255, 255, ...)` (cyan) with any color you like
- **Rotation speed:** change the durations in `.outer-ring`, `.middle-ring` and `.arc1` to `.arc3`
- **Particle count:** change the `15` in the `for` loop
- **Blink interval:** change `4000` (milliseconds) in `setInterval`

##  Browser Support

Works on all modern browsers: Chrome, Edge, Firefox, Safari and Opera.

##  Contributing

Contributions, issues and feature ideas are welcome. Feel free to fork the repo and open a pull request.

## Author

**KB**
GitHub: [@kbcreator-official](https://github.com/kbcreator-official)

---

⭐ If you like this project, give it a star!
