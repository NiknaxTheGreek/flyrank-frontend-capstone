# Reel Good — Frontend Capstone

Reel Good is a responsive movie discovery application, where you can browse films, receive streaming recommendations and manage personal favorites. It was developed in a sequence of 14 stages or assignments, where each assignment is given its own dedicated branch in this repository. 

**[Explore the live application](https://flyrank-frontend-capstone-snowy.vercel.app/)** · **[Movie picker](https://flyrank-frontend-capstone-snowy.vercel.app/pick-a-movie)**

![Integrated production application](https://raw.githubusercontent.com/NiknaxTheGreek/flyrank-frontend-capstone/fe14-production-release/docs/assignment-14/evidence/production-integrated-mobile-2026-11-20.jpeg)

## Features

- Live movie search and details from OMDb.
- Firebase authentication and personal favorites.
- Streaming recommendations with contextual follow-ups, Stop and retry.
- Validated movie lookup with structured result cards.
- Planet Studio, Shader Lab, Motion Lab, accessible controls and preferences.

**Stack:** React, TypeScript, Vite, Node.js, Gemini, OMDb, Firebase, Zod and Vercel.

## Assignment guide

Each branch contains its implementation and evidence. The production branch integrates the completed features.

| Assignment | Contribution |
| --- | --- |
| [A1 — Setup](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe01-project-setup) | Repository and tooling |
| [A2 — Specification](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe02-spec) · [First pass](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe02-vague) | Prompt comparison and validated settings |
| [A3 — Movie app](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe03-movie-app) | Catalogue, details and favorites |
| [A4 — Deployment](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe04-scaffold-deploy) | Routing and responsive scaffold |
| [A5 — Accessibility](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe05-accessibility-playground) | Keyboard and focus patterns |
| [A6 — Streaming](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe06-reel-good-movie-chat) | Conversational interface |
| [A7 — Tool lifecycle](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe07-movie-lookup-tool) | Typed movie lookup |
| [A8 — Resilience](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe08-resilience-checkpoint) | Recovery and empty states |
| [A9 — Motion](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe09-button-lifecycle) | Async button feedback |
| [A10 — Testing](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe10-tests-and-ci) | Regression tests and CI |
| [A11 — 3D](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe11-planet-studio) | Interactive world configurator |
| [A12 — Audit](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe12-performance-accessibility) | Performance and accessibility |
| [A13 — Shader](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe13-fragment-shader) | Interactive GLSL hero |
| [A14 — Release](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/tree/fe14-production-release) | Integrated production application |

## Architecture

```mermaid
flowchart TD
  UI[React application] --> Movies[Movie API]
  UI --> Chat[Streaming chat API]
  UI --> Firebase[Auth and favorites]
  Movies --> OMDb
  Chat --> Gemini
  Chat --> Tool[Validated movie lookup]
  Tool --> OMDb
  UI --> Labs[Interactive labs]
```

The application keeps provider credentials on the server. Firebase rules isolate user data. Lazy-loaded visual modules and static fallbacks reduce rendering costs.

## Run and review

Use Node.js 24 and npm. Follow the [production setup guide](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/blob/fe14-production-release/README.md) to clone the integrated application and configure its environment.

[Release verification](https://github.com/NiknaxTheGreek/flyrank-frontend-capstone/blob/fe14-production-release/docs/assignment-14/README.md) records 100 passing component/server tests and 24 passing browser journeys. Real Safari and iPhone Safari were unavailable; desktop and mobile WebKit checks passed.

## Development workflow

I used ChatGPT as a tool for planning, code suggestions, debugging, testing and documentation. Gemini powers the runtime movie assistant. The assignment branches document specific development decisions and verification.
