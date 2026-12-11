# Deployment Guide

**Project-Neura** is preconfigured to build and deploy as a hybrid static + serverless SSR application on **Vercel** using Nitro's `vercel` preset.

## Build Configuration

Two files govern production packaging:

1. [`vite.config.ts`](../vite.config.ts) configures:
   - `tanstackStart({ server: { entry: "server" } })`
   - `nitro({ preset: "vercel" })`
   - `css: { transformer: "lightningcss" }`
2. [`vercel.json`](../vercel.json) specifies:
   ```json
   {
     "version": 2,
     "buildCommand": "npm run build",
     "framework": "vite"
   }
   ```

## Local Production Build & Verification

Run the complete build pipeline locally:

```bash
npm ci
npm run typecheck
npm run lint
npm run build
```

When `npm run build` completes, Vite + Nitro generate the Vercel Build Output API v3 directory at `.vercel/output/`:

- `.vercel/output/static/` — Pre-bundled CSS and client JS route chunks
- `.vercel/output/functions/__server.func/` — Serverless SSR handler (`nodejs24.x` runtime)
- `.vercel/output/nitro.json` — Nitro routing & preset metadata

To inspect the production build locally:

```bash
npm run preview
```

## Deploying to Vercel

### Option A: Git Integration (Recommended)

1. Push your repository to GitHub (`Harshit-888/Project-Neura`).
2. Import the repository in the [Vercel Dashboard](https://vercel.com/new).
3. Keep the default project settings detected from `vercel.json` (`Build Command: npm run build`).
4. Vercel automatically builds and deploys every push to `main` and generates Preview Deployments for pull requests.

### Option B: Vercel / Nitro CLI

Using Vercel CLI:

```bash
npx vercel deploy --prebuilt
```

Or using Nitro directly after `npm run build`:

```bash
npx nitro deploy --prebuilt
```

## Node.js Version

Ensure your CI and deployment environments use **Node.js 20+** (Node **22** is pinned in [`.nvmrc`](../.nvmrc)).
