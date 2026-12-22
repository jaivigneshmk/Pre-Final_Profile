# Jai Vignesh M — Engineering Portfolio

A dark editorial, responsive personal engineering portfolio built with **React**, **TypeScript**, **Vite**, **Tailwind CSS**, **Framer Motion**, and **Lucide React**.

## Quick Start

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## Centralized Editable Content

All personal data, technical skills, projects, credentials and Sentinel-X case-study content live in `src/data/`:

- `src/data/profile.ts` — Name, headline, bio, education, contact links, email, `formEndpoint`, and static resume PDF toggle.
- `src/data/skills.ts` — Six editable capability categories (no fabricated proficiency percentages).
- `src/data/sentinelX.ts` — Flagship **Sentinel-X** case study (explicitly tagged Confirmed / In Development / Proposed).
- `src/data/projects.ts` — Secondary engineering projects and domain filters.
- `src/data/journey.ts` — 7-step engineering approach, vertical timeline, NPTEL/Infosys certifications, RACE'25, AICTE workshop, and active learning roadmap.

## Replacing Placeholders with Genuine Assets

1. **Portrait Photo**: Save at `public/images/profile-portrait.jpg`.
2. **Sentinel-X Evidence & Hardware Photos**: Save inside `public/images/projects/sentinel-x/`.
3. **Certificates**: Save scans inside `public/images/certificates/` and fill `verificationUrl` in `src/data/journey.ts`.
4. **Static PDF Resume**: Save at `public/resume.pdf` and set `resumePdfAvailable: true` in `src/data/profile.ts`.
5. **Live Contact Form Delivery**: Set `formEndpoint` in `src/data/profile.ts` to your Formspree, Web3Forms, or FastAPI endpoint URL.
6. **Email Address**: Update `email` in `src/data/profile.ts` with your complete verified email domain (e.g., `name@domain.com`).
