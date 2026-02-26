# numberthreegemini

An interactive particle animation experiment built with React and HTML5 Canvas, co-created with Google Gemini AI. The third iteration of the *Organic Particles* series.

**Live demo:** [numberthreegemini.vercel.app](https://numberthreegemini.vercel.app)

## Overview

1,500 particles float and drift across a full-screen dark canvas. Moving the mouse repels nearby particles, which then elastically return to their original positions. Clicking cycles through color themes, each with a distinct mood.

## Features

- **1,500 particle simulation** — each particle has its own position, velocity, and size
- **Mouse repulsion** — particles within 100 px of the cursor are pushed away with configurable force
- **Elastic return** — particles spring back using lerp and friction (return speed 0.008, friction 0.95)
- **Three color themes** — Nebula Fire, Oceanic Depth, Forest Spirit
- **Formation animation** — particles animate into formation over 4000 ms using easeInOutCubic easing
- **Theme overlay indicator** — frosted-glass pill shows the current theme name
- **Zero dependencies** — plain React 18 via unpkg + Babel standalone

## Tech Stack

- **HTML / JavaScript** — single-file app (`index.html`)
- **React 18** — UI and state management (via CDN)
- **HTML5 Canvas** — 2D particle rendering
- **Vercel** — hosting and deployment

## Running Locally

Open `index.html` directly in any modern browser — no build step required.

```bash
open index.html
```
