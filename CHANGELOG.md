# Changelog

All notable changes to **Project-Neura** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Comprehensive repository documentation (`README.md`, `docs/architecture.md`, `docs/model-methodology.md`, `docs/deployment.md`).
- Adaptive light/dark SVG hero banners, system architecture diagrams, and live application previews in `docs/assets/`.
- Open-source community governance files (`LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`).
- GitHub Actions CI workflow (`.github/workflows/ci.yml`), YAML issue forms, PR template, Dependabot configuration, and `CODEOWNERS`.
- Cross-platform `.editorconfig`, `.gitattributes`, `.nvmrc`, `typecheck`, and `format:check` scripts.

### Fixed

- Resolved TypeScript `ErrorComponentProps` type mismatch in `src/routes/__root.tsx`.
- Normalized Prettier formatting and LF line endings across route and configuration files.
- Ignored `.vercel` build output directory in `.gitignore` and `.prettierignore`.

## [0.1.0] - 2026-07-19

### Added

- Initial full-stack TanStack Start + React 19 + Tailwind CSS v4 application.
- Landing page (`/`) with animated aurora backdrop, hero showcase, stat strip, and capability cards.
- Interactive prediction studio (`/predict`) with real-time sliders for weekly self-study hours, attendance percentage, and class participation, plus staged ML progress loader.
- Personalized recommendation results route (`/recommendations`) with Zod-validated search parameters and 5-tier study guidance.
- Production SSR configuration with Nitro `vercel` preset (`vercel.json`) and out-of-band server error recovery (`src/server.ts`, `src/start.ts`).
