# Nimal’s Café — Specialty Coffee & Online Ordering

A responsive, zero-dependency web application for **Nimal’s Café** across **Kandy**, **Colombo**, and **Galle**, featuring a 3D-interactive storefront, online ordering & staff portal, and a browser arcade game.

## Project Structure
- `index.html` — **Menu & Roasteries**: Interactive 3D tilt cards, category filtering, direct order deep-links, scroll-reveal animations, and haptic feedback.
- `order-board.html` — **Order Online & Staff Portal**:
  - **Customer View**: Pickup order form with menu-driven pricing, live item preview, validation, and recent order status tracking.
  - **Staff / Owner Portal**: Kitchen Queue (`New` → `Preparing` → `Ready` + Cancel) and Branch Analytics.
- `game.html` — **Bean Catcher**: 60fps HTML5 Canvas game with mouse, touch/drag, arrow/WASD keys, on-screen touch buttons, haptic feedback, and `localStorage` high-score tracking.
- `assets/images/` — Local coffee and roastery photography (`latte.jpg`, `cappuccino.jpg`, `iced-americano.jpg`, `croissant.jpg`, `cinnamon-roll.jpg`, `kandy.jpg`, `colombo.jpg`, `galle.jpg`).

## Running Locally
Open `index.html` in any modern web browser.

## Deploying to GitHub Pages
1. Create a **Public** repository on GitHub (e.g. `nimals-cafe`).
2. Upload `index.html`, `order-board.html`, `game.html`, `README.md`, and the `assets/` folder.
3. Open **Settings → Pages**, set **Branch** to `main` and `/ (root)`, and click **Save**.
