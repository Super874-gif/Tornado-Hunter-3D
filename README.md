# Tornado Hunter 3D

A browser-based 3D tornado game by **SuperUltraSonic Studios**.

## Project files

The game is packaged as an itch.io browser upload. The main entry point is `index.html`.

## Current package

This repository's initial source package is the **Tornado Hunter 3D — Performance Fix + Mod Manager** build (v5.0).

The accompanying package notes describe these changes:

- Reduced graphics-buffer memory retained between frames.
- Storm damage checks run on a short interval instead of every rendered frame.
- Adaptive quality can reduce resolution and detail when performance drops.
- Temporary vehicles and city objects release geometry/material resources when removed.
- Supplemental city and ambient-world updates are throttled.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Keep an internet connection available: the page loads Three.js and fonts from external CDNs.

## Testing note

The package notes report that the HTML and inline JavaScript passed syntax checks. Actual browser stability and performance still need to be tested on target devices.

## Play

[SuperUltraSonic on itch.io](https://superultrasonic.itch.io/tornado-simulator)

---

Made by **SuperUltraSonic Studios**.
