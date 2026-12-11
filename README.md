<div align="center">

<a href="https://github.com/Harshit-888/Project-Neura">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-banner-light.svg" />
    <img alt="Project-Neura — AI-Based Student Performance Prediction System" src="docs/assets/hero-banner-dark.svg" width="100%" />
  </picture>
</a>

<br />
<br />

**Predict academic scores, classify letter grades with boundary confidence, and generate tailored study plans in real time.**

Built with **TanStack Start**, **React 19**, **TypeScript**, and **Tailwind CSS v4** — engineered for instant SSR, type-safe routing, and one-click Vercel deployment.

<br />

[![CI](https://img.shields.io/github/actions/workflow/status/Harshit-888/Project-Neura/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/Harshit-888/Project-Neura/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-f4a86c?style=flat-square)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](tsconfig.json)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black)](package.json)
[![TanStack Start](https://img.shields.io/badge/TanStack_Start-1.168-FF4154?style=flat-square)](vite.config.ts)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.2-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](src/styles.css)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-8cdbc0?style=flat-square)](CONTRIBUTING.md)

<p>
  <a href="#preview">Preview</a> •
  <a href="#features">Features</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#prediction-model">Model Spec</a> •
  <a href="#documentation">Docs</a> •
  <a href="#contributing">Contributing</a>
</p>

</div>

---

## Overview

**Project-Neura** is a full-stack web application for estimating student academic outcomes and turning predictions into concrete study actions. Given three core behavioral inputs—weekly self-study hours, class attendance, and classroom participation—the system computes a projected exam score (`0–100`), assigns a letter grade (`A`–`F`), estimates decision confidence near grade boundaries, and surfaces actionable study recommendations.

Designed around a warm-obsidian aesthetic (`Space Grotesk` + `JetBrains Mono` + OKLCH glassmorphism), Project-Neura delivers real-time reactive feedback, server-side rendering via TanStack Start, and serverless deployment via Nitro's Vercel preset.

---

## Preview

<table>
  <tr>
    <td colspan="2" align="center">
      <a href="docs/assets/preview-landing.png">
        <img src="docs/assets/preview-landing.png" alt="Project-Neura Landing Page" width="100%" />
      </a>
      <br />
      <sub><strong>Landing Overview (<code>/</code>)</strong> — Ambient aurora backdrop, model summary metrics (~70% accuracy, 3 features, 10k samples), and pipeline breakdown.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="docs/assets/preview-predict.png">
        <img src="docs/assets/preview-predict.png" alt="Interactive Prediction Studio" width="100%" />
      </a>
      <br />
      <sub><strong>Prediction Studio (<code>/predict</code>)</strong> — Real-time sliders for self-study hours, attendance, and participation with live score, grade, and certainty preview.</sub>
    </td>
    <td width="50%" align="center">
      <a href="docs/assets/preview-recommendations.png">
        <img src="docs/assets/preview-recommendations.png" alt="Personalized Study Recommendations" width="100%" />
      </a>
      <br />
      <sub><strong>Study Coach (<code>/recommendations</code>)</strong> — Zod-validated result summary paired with tiered, actionable study steps.</sub>
    </td>
  </tr>
</table>

---

## Features

| Capability                  | Description                                                                                 | Route                                                |
| --------------------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Score Regression**        | Projects a clamped numeric score (`0–100`) instantaneously as student metrics change        | [`/predict`](src/routes/predict.tsx)                 |
| **Grade Classification**    | Maps predicted scores to standard letter grades (`A`, `B`, `C`, `D`, `F`)                   | [`/predict`](src/routes/predict.tsx)                 |
| **Boundary Confidence**     | Computes a certainty score (`70%–99%`) from proximity to adjacent grade cutoffs             | [`/predict`](src/routes/predict.tsx)                 |
| **Staged ML Loader**        | Animated 6-stage inference progress overlay displaying computed metrics prior to navigation | [`/predict`](src/routes/predict.tsx)                 |
| **Personalized Coaching**   | Delivers 5 score-banded diagnostic summaries and 3 tailored action cards per tier           | [`/recommendations`](src/routes/recommendations.tsx) |
| **Type-Safe Routing & SSR** | File-based TanStack Router with Zod `v4` search validation and custom error recovery        | [`src/server.ts`](src/server.ts)                     |

---

## Architecture

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-diagram-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-diagram-light.svg" />
    <img alt="Project-Neura System Architecture and Prediction Pipeline" src="docs/assets/architecture-diagram-dark.svg" width="100%" />
  </picture>
</div>

<br />

### Tech Stack

| Layer                     | Technologies                                                                                                                                                                                          |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Framework & SSR**       | [TanStack Start](https://tanstack.com/start) `1.168`, [TanStack Router](https://tanstack.com/router) `1.170`, [TanStack Query](https://tanstack.com/query) `5.101`, [React](https://react.dev) `19.2` |
| **Language & Validation** | [TypeScript](https://www.typescriptlang.org) `5.8` (strict mode), [Zod](https://zod.dev) `4.6`                                                                                                        |
| **Styling & UI**          | [Tailwind CSS](https://tailwindcss.com) `4.2`, Lightning CSS, [Radix UI](https://www.radix-ui.com) / shadcn/ui, [Lucide Icons](https://lucide.dev), `tw-animate-css`                                  |
| **Build & Deployment**    | [Vite](https://vite.dev) `8.0`, [Nitro](https://nitro.build) `3.0` (`vercel` preset)                                                                                                                  |
| **Code Quality**          | [ESLint](https://eslint.org) `9`, [Prettier](https://prettier.io) `3.7`, GitHub Actions CI                                                                                                            |

For a deeper look at SSR middleware, error boundaries, and OKLCH design tokens, see [`docs/architecture.md`](docs/architecture.md).

---

## Quick Start

### Prerequisites

- **Node.js** `>= 20` (`24` recommended — defined in [`.nvmrc`](.nvmrc))
- **npm** `>= 10`

### Installation & Local Development

```bash
# 1. Clone the repository
git clone https://github.com/Harshit-888/Project-Neura.git
cd Project-Neura

# 2. Install dependencies
npm install

# 3. Start the development server (http://localhost:8080)
npm run dev
```

### Available Scripts

| Command                | Purpose                                                                     |
| ---------------------- | --------------------------------------------------------------------------- |
| `npm run dev`          | Start Vite + TanStack Start dev server on port `8080`                       |
| `npm run build`        | Build production client, SSR, and Nitro Vercel artifacts (`.vercel/output`) |
| `npm run build:dev`    | Build in development mode for bundle diagnostics                            |
| `npm run preview`      | Preview the built production application locally                            |
| `npm run typecheck`    | Run strict TypeScript validation (`tsc --noEmit`)                           |
| `npm run lint`         | Run ESLint across all TypeScript/TSX sources                                |
| `npm run format`       | Format all matched files using Prettier                                     |
| `npm run format:check` | Verify formatting without modifying files (used in CI)                      |

---

## Prediction Model

> [!NOTE]
> **Implementation Transparency:** While the system concept and dataset baseline reference a Random Forest pipeline trained on 10k Kaggle Student Performance records (~70% accuracy), the current web runtime executes a **deterministic client-side scoring function** in [`src/routes/predict.tsx`](src/routes/predict.tsx) for zero-latency interactive feedback. Server-side ML model inference is planned on the [Roadmap](#roadmap).

### Input Features & Grading Scale

| Feature                     | Range        | Default | Unit  |
| --------------------------- | ------------ | ------- | ----- |
| **Weekly Self-Study Hours** | `0` – `40`   | `15`    | `hrs` |
| **Attendance Percentage**   | `50` – `100` | `80`    | `%`   |
| **Class Participation**     | `0` – `10`   | `5`     | `/10` |

<details>
<summary><strong>View scoring formula, grade boundaries, and confidence calculation</strong></summary>

1. **Score Regression (`0–100`):**

   ```ts
   const raw = 20.0 + studyHours * 1.8 + attendance * 0.3 + participation * 1.5;
   const score = Math.max(0, Math.min(100, Math.round(raw)));
   ```

2. **Letter Grade Mapping:**

   | Score Range | Letter Grade | Recommendation Band                                       |
   | ----------- | :----------: | --------------------------------------------------------- |
   | `80 – 100`  |    **A**     | Challenge problems, peer teaching, related topics         |
   | `70 – 79`   |    **B**     | Weak-area focus, timed practice, active recall            |
   | `60 – 69`   |    **C**     | +5 hrs weekly study, tutoring, fundamentals review        |
   | `50 – 59`   |    **D**     | 25 min daily habit, study partner, attendance boost       |
   | `0 – 49`    |    **F**     | Instructor check-in, foundational rebuild, daily schedule |

3. **Confidence Heuristic (`70%–99%`):**
   Measured by minimum distance `minDist` from the predicted score to the nearest grade cutoff (`50, 60, 70, 80`):
   ```ts
   const confidence = Math.min(99, Math.round(70 + minDist * 1.5));
   ```

</details>

See [`docs/model-methodology.md`](docs/model-methodology.md) for the full specification.

---

## Project Structure

```text
Project-Neura/
├── .github/
│   ├── ISSUE_TEMPLATE/        # Structured YAML bug & feature forms
│   ├── workflows/ci.yml       # Automated typecheck, format, lint & build CI
│   ├── CODEOWNERS             # Repository review ownership
│   ├── dependabot.yml         # Automated npm & Actions updates
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── assets/                # Adaptive light/dark SVGs & live app previews
│   ├── architecture.md        # SSR, routing, error handling & design tokens
│   ├── deployment.md          # Vercel + Nitro deployment guide
│   └── model-methodology.md   # Feature spec, scoring formula & roadmap
├── public/
│   └── favicon.svg            # Brand icon
├── src/
│   ├── components/ui/         # Radix UI + Tailwind v4 accessible primitives
│   ├── hooks/                 # Shared React hooks (use-mobile)
│   ├── lib/                   # Error capture, reporting & class utilities
│   ├── routes/
│   │   ├── __root.tsx         # Document shell, fonts, error & 404 boundaries
│   │   ├── index.tsx          # Landing page (/)
│   │   ├── predict.tsx        # Interactive predictor & ML progress overlay (/predict)
│   │   └── recommendations.tsx # Zod-validated study coach (/recommendations)
│   ├── router.tsx             # TanStack Router + QueryClient initialization
│   ├── server.ts              # Custom SSR fetch handler & h3 500 normalization
│   ├── start.ts               # TanStack Start request error middleware
│   └── styles.css             # Tailwind v4 theme, OKLCH tokens & aurora keyframes
├── CONTRIBUTING.md            # Contributor workflow & commit conventions
├── CODE_OF_CONDUCT.md         # Contributor Covenant v2.1
├── SECURITY.md                # Private vulnerability disclosure policy
├── CHANGELOG.md               # Release & change history
├── LICENSE                    # MIT License
└── vercel.json                # Vercel build configuration
```

---

## Roadmap

- [x] Full-stack SSR application with TanStack Start, React 19, and Nitro (`vercel` preset)
- [x] Real-time 3-feature prediction studio with staged inference visualization
- [x] Zod-validated recommendations route with 5-tier personalized study coaching
- [x] Automated GitHub Actions CI (`typecheck`, `format:check`, `lint`, `build`)
- [ ] Server-side ML inference endpoint (trained Random Forest / ONNX or Python microservice)
- [ ] Interactive feature-importance & score-sensitivity charts (using Recharts)
- [ ] Prediction history comparison and exportable study action plans

---

## Documentation

- [**Architecture Guide**](docs/architecture.md) — Routing, SSR request flow, error recovery, and CSS token system
- [**Model Methodology**](docs/model-methodology.md) — Feature bounds, regression/classification logic, and ML backend roadmap
- [**Deployment Guide**](docs/deployment.md) — Building and deploying with Nitro and Vercel
- [**Changelog**](CHANGELOG.md) — Version history and notable updates

---

## Contributing

Contributions are warmly welcomed! Please review our [Contributing Guide](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) before opening a pull request.

1. Fork the repository and create your branch (`git checkout -b feat/amazing-improvement`)
2. Run `npm run typecheck && npm run format:check && npm run lint && npm run build`
3. Open a pull request using the [PR Template](.github/PULL_REQUEST_TEMPLATE.md)

<details>
<summary><strong>Security & Support</strong></summary>

- **Security Issues:** Do not file public issues for vulnerabilities. Follow [`SECURITY.md`](SECURITY.md) or submit a [GitHub Security Advisory](https://github.com/Harshit-888/Project-Neura/security/advisories/new).
- **Bugs & Ideas:** Use the structured [Issue Forms](https://github.com/Harshit-888/Project-Neura/issues/new/choose).

</details>

---

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for the full text.

<div align="center">
  <br />
  <sub>Built with care by <a href="https://github.com/Harshit-888">Harshit Tripathi</a> · Project-Neura</sub>
</div>
