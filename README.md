<div align="center">

# Modern Portfolio

**An animated, single-page developer portfolio with a 3D globe, built with Next.js 14, TypeScript, Tailwind CSS, Framer Motion and Three.js.**

![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-r164-000000?style=for-the-badge&logo=three.js)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-0055FF?style=for-the-badge&logo=framer&logoColor=white)

[Current portfolio](https://osamaayubdev.vercel.app) · [Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started) · [Roadmap](#roadmap)

</div>

---

## Overview

This is an earlier version of my portfolio, built to practise modern front-end techniques: WebGL in React, scroll-driven animation, reusable motion components and a content layer kept separate from the UI. The whole site is exported as static files, so it needs no server and can be hosted on any CDN.

> My current portfolio, with a CMS and an admin dashboard, lives at **[osamaayubdev.vercel.app](https://osamaayubdev.vercel.app)** ([source](https://github.com/osamaayub/personalPortfolio)).

## Features

| | Feature | How it works |
| --- | --- | --- |
| 🌍 | **Interactive 3D globe** | `three-globe` rendered through React Three Fiber, with animated arcs between cities. It is loaded with `next/dynamic` and `ssr: false`, so the WebGL bundle never blocks the first paint. |
| 🧱 | **Bento grid about section** | A responsive CSS grid of cards with a looping tech-stack list and a copy-email button that plays a Lottie confetti animation. |
| 🧭 | **Floating navigation** | Uses Framer Motion's `useScroll` and `useMotionValueEvent` to hide while scrolling down and reappear on scroll up, with `AnimatePresence` for smooth transitions. |
| ✨ | **Motion components** | A library of 12 reusable pieces in `components/ui/`: spotlight hero, text-generate effect, moving-border buttons, 3D pin cards, a canvas reveal effect and an infinite marquee with configurable direction and speed. |
| 🗂️ | **Content as data** | Navigation, cards, projects, testimonials, experience and social links all come from one typed file, `data/index.ts`. Updating the page never means touching a component. |
| 🌓 | **Theme support** | Class-based dark mode through `next-themes`, following the system setting by default. The design is dark-first. |
| ⚡ | **Static export** | `output: "export"` produces plain HTML, CSS and JS for Netlify, Vercel, GitHub Pages or any CDN. |

## Tech stack

| Layer | Tools |
| --- | --- |
| Framework | Next.js 14 (App Router), React 18 |
| Language | TypeScript |
| Styling | Tailwind CSS 3, `tailwindcss-animate`, `clsx` and `tailwind-merge` (combined in `utils/cn.ts`) |
| Animation | Framer Motion 11, Lottie |
| 3D and WebGL | Three.js, React Three Fiber, Drei, `three-globe` |
| Icons | React Icons, Tabler Icons |

## Architecture

```mermaid
flowchart TD
  D[data/index.ts<br/>typed content] --> S[Section components<br/>Hero, Grid, Projects,<br/>Testimonials, Experience,<br/>Approach, Footer]
  U[components/ui<br/>motion primitives] --> S
  S --> P[app/page.tsx]
  G[Globe.tsx<br/>loaded on the client only] -. next/dynamic .-> U
  P --> L[app/layout.tsx<br/>font + ThemeProvider]
  L --> E[Static export<br/>out/]
```

Three layers keep the code easy to change:

1. **Content** in `data/index.ts`: plain typed objects, no JSX.
2. **Sections** in `components/`: one file per page section, reading from the content layer.
3. **Primitives** in `components/ui/`: generic animated building blocks with no page-specific knowledge, reusable in any project.

### Project structure

```
app/
  layout.tsx           Root layout, Inter font, ThemeProvider
  page.tsx             Composes the page sections
  globals.css          Tailwind layers and theme tokens
components/
  Hero.tsx  Grid.tsx  RecentProjects.tsx  Testimonial.tsx
  Experience.tsx  Approach.tsx  Footer.tsx
  ui/                  Globe, BentoGrid, FloatingNav, Spotlight, MagicButton, ...
data/
  index.ts             All page content
  globe.json           Country polygons for the globe
  confetti.json        Lottie animation
public/                Images and SVG icons
utils/cn.ts            Class name helper
```

## Getting started

**Requirements:** Node.js 18.17 or newer.

```bash
git clone https://github.com/osamaayub/Modern-Portfolio.git
cd Modern-Portfolio
npm install
npm run dev
```

Open http://localhost:3000.

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server with hot reload |
| `npm run build` | Build and export the static site to `out/` |
| `npm run start` | Serve a production build |
| `npm run lint` | Run ESLint |

## Customizing

Everything visible on the page is in `data/index.ts`:

| Export | Controls |
| --- | --- |
| `navItems` | Links in the floating navigation |
| `gridItems` | The bento grid cards |
| `projects` | Title, description, image, tech icons and link for each project |
| `testimonials`, `companies` | Social proof sections |
| `workExperience` | The experience cards |
| `socialMedia` | Footer links |

Images referenced there live in `public/`. Theme colours are in `tailwind.config.ts`.

## Deployment

```bash
npm run build
```

Upload the generated `out/` folder to any static host. On Netlify or Vercel, set the build command to `npm run build` and the publish directory to `out`. For GitHub Pages under a project path, also set `basePath` in `next.config.mjs`.

## Roadmap

- [ ] Replace the sample project and testimonial entries in `data/index.ts` with my own work and real references
- [ ] Fix TypeScript errors and remove `typescript.ignoreBuildErrors` from `next.config.mjs`
- [ ] Remove the leftover Sentry example page, API route and `@sentry/nextjs` import in `app/global-error.jsx` (the package is not installed)
- [ ] Delete the unused `inspector` import in `data/index.ts` and the build output committed to `public/`
- [ ] Rename `eslintrc.json` to `.eslintrc.json` so ESLint picks it up
- [ ] Respect `prefers-reduced-motion` in the motion components
- [ ] Add Open Graph metadata and redeploy

## Credits

Built by following a JavaScript Mastery tutorial, using components adapted from [Aceternity UI](https://ui.aceternity.com/).

## Author

**Osama Ayub**, Full-Stack Software Engineer

[Portfolio](https://osamaayubdev.vercel.app) · [GitHub](https://github.com/osamaayub) · [LinkedIn](https://www.linkedin.com/in/osama-ayub/)
