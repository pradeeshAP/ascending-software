<div align="center">

# Ascending Software — Marketing Website

**A premium, animation-rich marketing website for a software & digital solutions company.**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)

<img src=".github/assets/preview.jpg" alt="Ascending Software home page" width="900">

</div>

---

## Overview

A multi-page marketing site (Home, Services, About and Contact) for **Ascending Software**. It uses a light, glass-and-nature design. The focus is on **premium motion design that stays fast and accessible**.

## Highlights

- **Motion system:** GSAP and Framer Motion reveals, Lenis smooth scrolling, rolling-text statements, count-up stats and magnetic buttons.
- **Animated icon set:** custom icons with hover animations that match each icon's meaning.
- **Shader-powered cards:** WebGL feature cards built with `@paper-design/shaders-react`.
- **Component architecture:** sections such as Hero, Pillars, Industries, Solutions, Process, Tech Stack and CTA are composed from reusable UI primitives (GlassCard, RevealOnScroll, SectionHeading).
- **Accessible UI:** Radix UI accordion and dialog primitives, semantic markup and reduced-motion handling.
- **Typed content layer:** page copy lives in `src/data` with types in `src/types`, so content changes don't touch components.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Framer Motion · GSAP · Lenis · Radix UI · Lucide icons · class-variance-authority

## Getting started

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
npm run lint
```

## Project structure

```
src/
├── app/                 # routes: /, /services, /about, /contact
├── components/
│   ├── layout/          # navbar, footer, smooth-scroll provider
│   ├── sections/        # page sections (Hero, Industries, Solutions, ...)
│   └── ui/              # primitives and animated icons
├── hooks/  lib/
├── data/                # typed site content
└── types/
```

## Related

This site has three design explorations:
[**ascending-software**](https://github.com/pradeeshAP/ascending-software) (this repo: Next.js, light glass theme) ·
[**AS1**](https://github.com/pradeeshAP/AS1) (Next.js, editorial espresso and brass theme) ·
[**as-new**](https://github.com/pradeeshAP/as-new) (Vite, React and Three.js, dark cinematic theme).

## Author

Built by **[Pradeesh](https://github.com/pradeeshAP)**.
