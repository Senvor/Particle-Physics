<div align="center">

# Particle Physics

**A tiny universe where everything pulls on everything.**

A gravity sandbox that runs in your browser. 100 particles tug on each other and end up as small, messy solar systems.

![Hackatime](https://hackatime.hackclub.com/api/v1/badge/U0B4TE3MN1G/Senvor/Particle-Physics)

**[Live Preview](https://particlephysics.senvor.dev/)**

<a href="https://particlephysics.senvor.dev/"><img src="images/preview.png" alt="Particle Physics running in the browser" width="800" /></a>

</div>

---

## What is it?

It's a small gravity sandbox. Each particle behaves like a planet, and every one of them pulls on all the others depending on mass and distance. You get orbits, slingshots, and every so often a few of them collapse into a clump. I crammed them way closer together than real planets would be, so an orbit takes seconds to play out instead of a whole year.

Click anywhere and a big, heavy gold particle appears, and the ones nearby get dragged toward it. You can also switch on trails to see where everything has been, pause the sim, or respawn the lot.

The starting point was the Hack Club [Particle Physics](https://workshops.hackclub.com/particle_physics/) workshop. I built on it with the clickable heavy particle, trails, pause, respawn, random sizes with better spawn spacing, and a small HUD.

## Features

- **Real gravity between every pair** of particles, based on mass and distance
- **Spinning start**: particles spawn in a ring around the centre with a sideways push, so they orbit instead of dropping straight in
- **Random sizes**: every particle gets a random mass, and heavier ones are drawn bigger
- **Better spawn spacing**, so nothing begins on top of something else
- **Heavy gold particle** that lands wherever you click
- **Trails** showing the orbit paths
- **Pause and respawn** any time
- **HUD** with the controls, the particle count and FPS

<div align="center">
  <img src="images/closeup.png" alt="Close up of the particles with trails" width="800" />
  <br/>
  <i>Zoomed in with trails switched on.</i>
</div>

## Controls

- **Click** - drop a big heavy gold particle
- **R** - respawn all particles
- **T** - trails on or off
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

- Blank page? Load it through a local server or the live link rather than double clicking `index.html`, and make sure you're online, since p5.js comes from a CDN.
- Laggy? Hit **R** to respawn, or turn trails off with **T**.
- Everything piled up in one spot? That's just gravity doing its job. Press **R** and start over.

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

- Using vectors for position, velocity and acceleration
- Writing Newton's law of gravity in code, and softening it so particles that get close don't blow up
- Using delta time so speed doesn't change with frame rate
- Giving particles a starting spin so they really do orbit

## AI Usage

I used AI for a few parts of this project, mostly some of the sim fixes. I went through, tested and adjusted everything myself.

## License

This project is licensed under the [MIT License](LICENSE). You're free to use, modify, and share it, as long as the original copyright notice is kept.
