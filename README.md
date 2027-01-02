# Portfolio -[ darshan.dev](https://darshan-parmar.vercel.app/)

Welcome to the repository for my personal portfolio website, showcasing my projects, skills, professional experience, and hidden interactive developer easter eggs as a full-stack developer.

---

## Features

- **Modern Split-Screen Layout**: Fixed Left Branding panel coupled with a smooth-scrolling Right Content section, responsive for mobile and desktop viewports.
- **Three.js Visual Effects**: A WebGL-powered custom shader grid distortion hero image that reacts dynamically to mouse movement.
- **Markdown-Powered Developer Blog**:
  - **Glassmorphic Feed Layout**: Articles presented in semi-transparent interactive cards (`TiltCard` with backdrop-blur) floating over a vibrant, blurred background vector.
  - **Dynamic Article View**: Native markdown parsing (`react-markdown` & GFM), inline syntax-highlighted code blocks, custom reading-progress tracker, and a personalized neo-brutalist wrapping CTA pointing to external development portals (Hashnode & GitHub).
- **Responsive Experience Timeline**:
  - Structured, responsive timeline with clean neo-brutalist connector bars and interactive tilt vectors.
  - Shows professional milestones in chronological order with primary job titles and customized tech-stack badges.
- **Developer Easter Eggs & Achievements System**:
  - ** Secrets Progress Badge**: A floating golden trophy widget (`🏆 X/5 Secrets Found`) tracking unlocked secrets with a neo-brutalist checklist tooltip, persistent via `localStorage`.
  - ** God Mode Developer Sandbox** (_Triggered by typing `konami` or keyboard arrows: `↑ ↑ ↓ ↓ ← → ← → B A`_): Opens an interactive, draggable control panel enabling recruiters to inspect:
    - _Wireframe Blueprint Mode_: Outlines all DOM elements with dashed green strokes.
    - _Page Editor_: Sets `designMode = 'on'` to edit any text directly on the page.
    - _Slow Motion_: Runs transitions/animations at 0.2x speed.
    - _Click to Explode_: Explodes page elements (they fly away in random directions with an 8-bit synth sound effect).
    - _Accent Hue Customizer_: Rotates the HSL color palette of the entire UI, leaving images natural.
  - **📟 Neo Matrix Rain Console** (_Triggered by typing `matrix` or `neo`_): Blackout digital rain streams showing a typewriter intro, responsive mouse force distortion (brighten, bend, repel), and a typewriter exit sequence ("_Disconnecting... Reality restored._").
  - **🖥️ CRT Whoami Terminal** (_Triggered by typing `darshan`_): Retro monochrome hacker terminal printing developer profile info.
  - **📊 Diagnostic Console** (_Triggered by typing `secrets`_): Neon-themed drawer reporting active bundle diagnostics and frequencies.
- **Live Integrations**:
  - **GitHub Calendar**: Live contribution graph showing yearly Git commits.
  - **GitRoll Card**: Live developer skill ratings badge.
- **Functional Contact Form**: Clean form integrated with **Web3Forms API** and `react-hot-toast` notifications.
- **Progressive Web App Support**: Installable web app manifest with branded 32px, 192px, and 512px icons.
- **Optimized Media**: Background and decorative graphics use WebP assets to reduce image size and improve loading performance.
- **SEO & Structured Data**: Page-level metadata, canonical URLs, Open Graph support, and JSON-LD for the home page, projects, organization, and blog articles.

---

## 🛠️ Tech Stack

### Frontend

- **React 19** - UI Library
- **Vite 7** - Ultra-fast bundler and dev server
- **TypeScript** - Type-safe programming
- **Tailwind CSS v3** - Utility-first styling and custom theme variables
- **Framer Motion v12** - Fluid gesture animations, exit transitions, and drag controls
- **Three.js** - 3D WebGL rendering (Grid Distortion Shader)
- **AOS (Animate On Scroll)** - Page-scroll entrance effects
- **React Snowfall** - Decorative canvas snow particles in the Experience section
- **React Markdown & Remark GFM** - Markdown articles with GitHub-flavored Markdown support
- **React Syntax Highlighter** - Language-aware code blocks in blog posts
- **React Helmet Async** - Page metadata and document SEO

### Backend & APIs

- **Web3Forms** - Secure, serverless email delivery
- **GitHub API** - Repository contribution data fetching
- **Web Audio API** - Oscillator synthesis for retro sound effects

### Performance & PWA

- **WebP** - Compressed background and decorative image assets
- **Web App Manifest** - Installable portfolio experience with branded icons

### Development & Linters

- **ESLint** & **TypeScript-ESLint** - Code quality enforcement
- **PostCSS** & **Autoprefixer** - CSS compilation and vendor prefixing

### Contact Form Setup

The contact form requires `VITE_WEB3FORMS_ACCESS_KEY`. Set it in a local `.env` file for development and in the Vercel project's Environment Variables for each deployment environment you use. Vite embeds `VITE_*` values during the build, so redeploy after changing the key.

---


## 🏗️ Project Structure

Built with Vite + React + TypeScript — organized into a few clear categories rather than a flat file dump:

```text
src/
├── components/
│   ├── 🎨 UI & Layout      → ProjectList, ProjectDetail, WorkExperience, TechStack, Contact
│   ├── 🕹️ Easter Eggs      → MatrixRain, WhoamiTerminal, DevSandbox, ConfettiOverlay, AchievementBadge
│   ├── ⚙️ Core Experience  → CommandPalette, CustomCursor, GridDistortion, FloatingShape
│   └── 🧩 Utilities        → CodeBlock, HintModal, DevSecretsDrawer, ScrollButton, Github, GitRoll
├── lib/           → scroll animation helpers
├── App.tsx        → layout, routing, global keydown hooks
└── index.css      → design tokens & utility layers
```

40+ components total — some build the actual UI, others exist purely for people who go looking.


---
## Blog content

The portfolio currently includes two bundled developer articles:

- **Adding Multilingual Support to Next.js with i18n** – locale routing, translations, accessibility, TypeScript, and SEO.
- **How to Structure a Full-Stack Next.js Project for Production** – routing, server/client boundaries, services, configuration, security, and observability.

Article metadata lives in `src/data/blogs.ts`, while the Markdown source is stored in `src/data/posts/` and imported at build time for reliable static deployments.

## Available scripts

| Command           | Description                          |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Start the Vite development server    |
| `npm run build`   | Generate the production static build |
| `npm run preview` | Preview the production build locally |
| `npm run lint`    | Run ESLint across the project        |

##  Design System

- **Color Palette**: Minimalist white/slate background contrasted with vibrant retro accents (lime, amber, emerald, cyan) styled using thick borders and flat shadow depths.
- **Typography**:
  - `Chromate` (Custom Local Font) - Retro-modern titles
  - `Inter` (Google Fonts) - Clean body text
- **Layout Philosophy**: High impact UI featuring clean, responsive grid systems, tactile click animations (`whileTap`), and micro-interactions.

---

##  Contact

- **Website**: [darshan.dev](https://darshan-parmar.vercel.app/)
- **Email**: [darshanparmar0302@gmail.com](mailto:darshanparmar0302@gmail.com)
- **GitHub**: [@darshan02parmar](https://github.com/darshan02parmar)
- **LinkedIn**: [Parmar Darshan](https://linkedin.com/in/parmar-darshan)

<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:00C6FF,50:7B2FF7,100:F72585&section=footer" width="100%" />

  <br/>

  <h3>✨ © 2027 Darshan Parmar</h3>

  <p>
    <sub>All Rights Reserved • Crafted with ❤️ and Code</sub>
  </p>

  <img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:F72585,50:7B2FF7,100:00C6FF&section=footer" width="100%" />

</div>
