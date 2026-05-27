# ZENTRY 🎮

An ultra-premium, high-fidelity gaming and metaverse landing page engineered to deliver a highly interactive, cinematic gaming brand experience. This project replicates and refines advanced scroll kinematics, liquid clip-path transformations, and state-driven video transitions.

## 🚀 Key Features

- **Fluid Cinematic Video Transitions**: Morphing geometric clip-paths that transition seamlessly upon user click and drag interactions.
- **Scroll-Triggered WebGL & CSS Timelines**: Masterfully orchestrated GSAP timelines synced perfectly to user scrolling.
- **Micro-Animations & Audio Reactivity**: Immersive background music toggles, interactive cursor trails, and touch-sensitive elements.
- **Fully Responsive Architecture**: A flawless layout optimized across 4K displays, ultrawides, standard desktops, tablets, and smartphones.
- **SEO & SPA Optimization**: Complete with meta tag structure and a `_redirects` routing configuration for zero-config SPA routing on Cloudflare Pages.

## 🛠️ Technology Stack

- **Framework**: Vite + React 19 (Modern React architecture)
- **Animation Suite**: GSAP 3 (GreenSock Animation Platform) + `@gsap/react`
- **Styling**: Tailwind CSS v3 + PostCSS (Highly responsive custom utilities)
- **Utility libraries**: `react-use` (Reactive state handlers), `react-icons` (Fluid SVG icon sets)

## 💻 Development & Build Setup

### Prerequisites

Ensure you have [Node.js](https://nodejs.org) (v18+ recommended) and npm installed.

### Installation

```bash
# Clone the repository
git clone https://github.com/V1b3Harshal/zentry.git
cd zentry

# Install dependencies
npm install
```

### Local Development

```bash
# Run the local Vite dev server
npm run dev
```
Open `http://localhost:5173` to view the application in real-time.

### Production Build

```bash
# Compile and build optimized static assets
npm run build
```
The production bundle will be generated in the `/dist` directory, ready to be statically deployed.

## ☁️ Deployment

This project is configured for seamless static serving. For deployments on **Cloudflare Pages**:
1. Connect your GitHub repository to Cloudflare Pages.
2. Select **Vite** preset or set **Build Command**: `npm run build` and **Output Directory**: `dist`.
3. The integrated `public/_redirects` file ensures correct SPA client-side routing on page refreshes.

---
Developed with passion by **Harshal** 🚀
