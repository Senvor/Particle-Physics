<div align="center">

# Particle Physics

**A tiny universe where everything pulls on everything.**

What happens when everything pulls on everything? Messy little solar systems, it turns out.

![Hackatime](https://hackatime.hackclub.com/api/v1/badge/U0B4TE3MN1G/Senvor/Particle-Physics)

**[Website](https://particlephysics.senvor.dev/)**

<a href="https://particlephysics.senvor.dev/"><img src="images/preview.png" alt="Particle Physics running in the browser" width="800" /></a>

</div>

---

## What is it?

It is a Gravity Sandbox where every particle acts like a planet and pulls on each other depending on how big and how close they are. It also shows the planets' paths, called orbits, and their slingshots, and sometimes a bunch of them just crash together and form a clump. I made them spawn way closer than real planets in space, so an orbit only takes a few seconds instead of a whole year.

When you click anywhere in the space, it drops in a huge, heavy gold particle that pulls everything nearby right toward it. You can also turn on trails to see their paths, and pause it to stop all the planets, or just reset the whole thing.

The starting point was the Hack Club [Particle Physics](https://workshops.hackclub.com/particle_physics/) workshop. I built on it with my own add-ons like clickable heavy particle, trails, pause, respawn, random sizes with better spawn spacing, and a small HUD.

## Why I Built It

I wanted to level up my programming and see what you can make with just code in a browser. Gravity felt perfect for that, because a few simple rules give you orbits, slingshots and crashes you never planned.

## Features

- **Real gravity between all the planet-like particles**, based on mass and distance.
- **Spinning start**: particles spawn in a ring around the centre with a sideways push, so they orbit instead of forming a clump.
- **Random sizes**: every particle gets a random mass, and a size that matches its mass.
- **Better spawn spacing**, so nothing spawns on top of another particle.
- **Big golden particle** that lands wherever you click.
- **Trails** showing the orbit paths.
- **Pause and respawn** any time.
- **Dark and light themes**, with the button in the top right corner.
- **HUD** with the controls, particle count and FPS.

<div align="center">
  <img src="images/closeup.png" alt="Close up of the particles with trails" width="800" />
  <br/>
  <i>Zoomed in with trails switched on.</i>
</div>

## Controls

- **Click** - drop a big heavy gold particle
- **R** - respawn all particles
- **T** - trails on or off
- **L** - dark or light theme
- **Space** - pause

## Getting Started

### Dependencies

- A modern browser (Chrome, Firefox, Edge or Safari)
- [p5.js](https://p5js.org/) v1.9.4, pulled in from a CDN so there's nothing to install
- Optional: a local server, like VS Code Live Server or Python's

### Installing

```
git clone https://github.com/Senvor/Particle-Physics.git
cd Particle-Physics
```

There's no build step and no packages.

### Running it

- The quickest way is the live preview at https://particlephysics.senvor.dev/
- To run it locally:
  1. Start a local server inside the folder
  2. Open the address it gives you in your browser

```
python -m http.server 8000
```

Then head to http://localhost:8000

## Help

- Blank page? Reload the tab or Restart your Browser.
- Laggy? Press **R** to respawn, or turn trails off with **T**.
- Everything piled up in one spot? That's just gravity doing its work. Press **R** and start over.

## Tech Stack

- **p5.js** - drawing and vector maths
- **JavaScript** - the physics and particle logic
- **HTML + CSS** - the page and the HUD box
- **GitHub Pages** - hosting

## Project Structure

```
Particle-Physics/
├── index.html    # the page and the HUD
├── style.css     # HUD styling
├── particle.js   # the Particle class: gravity, movement, drawing
├── sketch.js     # spawning, the main loop and controls
├── images/       # README screenshots
├── CNAME         # custom domain for GitHub Pages
└── LICENSE
```

## What I Learned

- Using vectors for position, velocity and acceleration for movement calculation.
- Newton's law of gravity in code, and softening it so particles that get close enough don't blow up.
- Using delta time so speed doesn't change with frame rate.
- Giving particles a starting spin so they orbit and move instead of aggregating.

## AI Usage

I used AI for a few parts of this project, mostly some of the simulation fixes and debugging. I tested and adjusted everything myself.

## License

This project is licensed under the [MIT License](LICENSE). You're free to use, modify, and share it, as long as the original copyright notice is kept.
