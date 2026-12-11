# Architecture Guide

This document describes the technical architecture, routing model, server runtime, and design system of **Project-Neura**.

## System Overview

Project-Neura is built on **TanStack Start** (`@tanstack/react-start`) backed by **Vite 8** and **Nitro** (`vercel` preset). It combines file-based type-safe routing, server-side rendering (SSR), and Tailwind CSS v4 into a single TypeScript codebase.

```text
Browser Request
  │
  ▼
Nitro Runtime (src/server.ts)
  ├── Out-of-band error capture (src/lib/error-capture.ts)
  ├── h3 500 JSON-to-HTML normalization (src/lib/error-page.ts)
  └── TanStack Start Entry
        │
        ▼
      Request Middleware (src/start.ts)
        │
        ▼
      TanStack Router (src/router.tsx + src/routeTree.gen.ts)
        ├── __root.tsx        -> Document shell, QueryClientProvider, Error/404 boundaries
        ├── index.tsx         -> / (Landing overview & capabilities)
        ├── predict.tsx       -> /predict (Sliders, live preview & staged loader)
        └── recommendations.tsx -> /recommendations (Zod-validated results & study tips)
```

## Routing & State Flow

File-based routes live in `src/routes/` and are automatically compiled into `src/routeTree.gen.ts` by `@tanstack/router-plugin`:

| File                             | URL Path           | Responsibilities                                                                                                                                                                                   |
| -------------------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/routes/__root.tsx`          | All routes         | HTML `<head>` metadata, Google Fonts (`Space Grotesk`, `JetBrains Mono`), stylesheet import (`styles.css?url`), `.aurora-layer`, `QueryClientProvider`, `NotFoundComponent`, and `ErrorComponent`. |
| `src/routes/index.tsx`           | `/`                | Hero showcase, metric strip (`~70%` accuracy, `3` features, `10k` samples), 3 capability cards, shared `Nav` and `Footer` exports.                                                                 |
| `src/routes/predict.tsx`         | `/predict`         | Controlled slider state (`studyHours`, `attendance`, `participation`), live score/grade/confidence sidebar, 6-step `PredictionLoader` overlay, and typed navigation to `/recommendations`.         |
| `src/routes/recommendations.tsx` | `/recommendations` | Parses and validates `score`, `grade`, and `confidence` query parameters via Zod `v4` (`searchSchema`), and maps the score to a 5-tier coaching plan.                                              |

> [!IMPORTANT]
> `src/routeTree.gen.ts` is auto-generated during `vite dev` and `vite build`. Do not edit it manually.

## Server Runtime & Error Resilience

Project-Neura implements layered error handling across both server and client boundaries:

1. **Client Error Boundary (`src/routes/__root.tsx`):**
   Catches route-level React errors in `ErrorComponent`, forwards telemetry via `reportError()` (`src/lib/error-reporting.ts`) if `window.__appEvents?.captureException` is present, and offers in-place `router.invalidate()` + `reset()` recovery.
2. **Start Request Middleware (`src/start.ts`):**
   Wraps request execution in `errorMiddleware`. HTTP status errors (objects containing `statusCode`) propagate normally; unexpected throws render a clean HTML 500 fallback via `renderErrorPage()`.
3. **Server Fetch Wrapper (`src/server.ts`):**
   Registers global `error` and `unhandledrejection` listeners (`src/lib/error-capture.ts`) and inspects 5xx responses from h3 (`{"unhandled":true,"message":"HTTPError"}`), recovering the captured stack trace in server logs and returning a styled HTML error page.

## Design System & Styling

Styling is configured in `src/styles.css` using Tailwind CSS v4 (`@import "tailwindcss" source(none);`) and OKLCH perceptual color tokens:

| CSS Variable            | Intent                                                            |
| ----------------------- | ----------------------------------------------------------------- |
| `--background`          | Warm near-black canvas (`oklch(0.16 0.012 60)`)                   |
| `--foreground`          | Warm cream primary text (`oklch(0.96 0.015 85)`)                  |
| `--primary` / `--neon`  | Warm apricot highlight (`oklch(0.82 0.14 55)`)                    |
| `--accent` / `--neon-2` | Soft pistachio secondary highlight (`oklch(0.85 0.09 165)`)       |
| `--glow`                | Butter mid-stop for multi-point gradients (`oklch(0.88 0.11 80)`) |

### Visual Primitives

- **Aurora Backdrop:** Layered fixed gradients (`body::before`, `.aurora-layer`, `body::after`) animated with `aurora-flow` and `aurora-breathe` keyframes.
- **Glass Surfaces:** `.glass` and `.interactive` utility classes for translucent blurred cards with subtle borders and hover elevation.
- **UI Primitives (`src/components/ui/`):** Accessible Radix UI wrappers (`new-york` shadcn/ui style defined in `components.json`), ready for dashboards, charts (`recharts`), forms, and dialogs.
