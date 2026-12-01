# Modern Portfolio

A single-page developer portfolio built with **Next.js 14 (App Router)**, **TypeScript**, **Tailwind CSS**, **Framer Motion** and **Three.js**. It focuses on motion and depth: an interactive 3D globe, a bento-style about grid, animated project cards and an infinite testimonial marquee, all exported as a static site.

![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-r164-000000?style=flat-square&logo=three.js)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-0055FF?style=flat-square&logo=framer&logoColor=white)

> **Current portfolio:** this repo is an earlier version. My up-to-date portfolio is at **[osamaayubdev.vercel.app](https://osamaayubdev.vercel.app)** ([source](https://github.com/osamaayub/personalPortfolio)).

---

## Highlights

- **3D globe** rendered with `three-globe` through React Three Fiber, with animated arcs between cities (`components/ui/Globe.tsx`, `data/globe.json`).
- **Bento grid** about section with a responsive CSS grid, a tech-stack marquee and a copy-email button with a Lottie confetti effect.
- **Animated UI primitives** in `components/ui/`: spotlight hero, text-generate effect, moving-border buttons, 3D pin cards, canvas reveal effect and a floating nav that hides on scroll.
- **Content separated from layout.** Navigation, grid cards, projects, testimonials, experience and social links all live in one typed data file, `data/index.ts`, so the page can be updated without touching components.
- **Static export.** `output: "export"` produces plain HTML, CSS and JS that any static host can serve.
- **Dark and light themes** through `next-themes`, defaulting to the system setting.

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | Next.js 14 (App Router), React 18 |
| Language | TypeScript |
| Styling | Tailwind CSS 3, `tailwindcss-animate`, `clsx` + `tailwind-merge` (`utils/cn.ts`) |
| Motion | Framer Motion 11, Lottie (`react-lottie`) |
| 3D | Three.js, React Three Fiber, Drei, `three-globe` |
| Icons | React Icons, Tabler Icons |

## Project structure

```
app/
  layout.tsx            Root layout, font and theme provider
  page.tsx              Page composition: Hero, Grid, Projects, Testimonials, Experience, Approach, Footer
  globals.css           Tailwind layers and theme tokens
components/
  Hero.tsx, Grid.tsx, RecentProjects.tsx, Testimonial.tsx,
  Experience.tsx, Approach.tsx, Footer.tsx
  ui/                   Reusable animated primitives (Globe, BentoGrid, FloatingNav, ...)
data/
  index.ts              All page content (single source of truth)
  globe.json            Country polygons for the globe
  confetti.json         Lottie animation
public/                 Images and SVG icons
utils/cn.ts             Class name helper
```

## Getting started

Requirements: Node.js 18.17 or newer.

```bash
git clone https://github.com/osamaayub/Modern-Portfolio.git
cd Modern-Portfolio
npm install
npm run dev          # http://localhost:3000
```

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build and export the static site to `out/` |
| `npm run start` | Serve a production build |
| `npm run lint` | Run ESLint |

## Customizing

Edit `data/index.ts`:

- `navItems`: links in the floating navigation
- `gridItems`: the bento grid cards
- `projects`: title, description, image, tech icons and link for each project
- `testimonials`, `companies`, `workExperience`: the social proof and experience sections
- `socialMedia`: footer links

Images referenced there live in `public/`.

## Deployment

The build is fully static, so it can be hosted on Netlify, Vercel, GitHub Pages or any CDN:

```bash
npm run build        # outputs to out/
```

Point the host at the `out/` folder. For GitHub Pages under a project path, also set `basePath` in `next.config.mjs`.

## Known issues and next steps

I keep this list honest so the repo reflects its real state:

- **Sample content.** The `projects` and `testimonials` entries in `data/index.ts` still contain placeholder content from the course this layout is based on. They should be replaced with real projects before this version is shown publicly.
- **Type errors are ignored at build time** (`typescript.ignoreBuildErrors: true` in `next.config.mjs`). They should be fixed and the flag removed.
- **Leftover code to remove:** the Sentry example page and API route (`app/sentry-example-page`, `app/api/sentry-example-api`), an unused `import { url } from "inspector"` in `data/index.ts`, and build output (`index.html`, `index.txt`, `404.html`) committed inside `public/`.
- **ESLint config** is named `eslintrc.json` and should be `.eslintrc.json` to be picked up.
- **Not currently deployed.** The old Netlify site is offline and the GitHub Pages workflow was removed.

## Credits

The layout and animated components are based on the [JavaScript Mastery](https://www.youtube.com/@javascriptmastery) Next.js portfolio tutorial and on [Aceternity UI](https://ui.aceternity.com/) components.

## Author

**Osama Ayub**, Full-Stack Software Engineer

- Portfolio: [osamaayubdev.vercel.app](https://osamaayubdev.vercel.app)
- GitHub: [@osamaayub](https://github.com/osamaayub)
- LinkedIn: [osama-ayub](https://www.linkedin.com/in/osama-ayub/)
- YouTube: [@osamaayubdev](https://www.youtube.com/@osamaayubdev)
