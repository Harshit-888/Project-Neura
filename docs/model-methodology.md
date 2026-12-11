# Model Methodology & Specification

This document explains the input schema, scoring logic, grade classification rules, confidence heuristic, and study recommendation engine powering **Project-Neura**.

## Conceptual Baseline

Project-Neura is designed around student performance prediction workflows modeled on the **Kaggle Student Performance** schema (`10,000` records, `3` behavioral features, `~70%` baseline accuracy).

In the current web application, inference executes synchronously on the client inside [`src/routes/predict.tsx`](../src/routes/predict.tsx) to provide instantaneous slider responsiveness without network latency.

## Input Features

| Key             | UI Label                    |  Min |   Max | Default | Step |
| --------------- | --------------------------- | ---: | ----: | ------: | ---: |
| `studyHours`    | Weekly self-study hours     |  `0` |  `40` |    `15` |  `1` |
| `attendance`    | Attendance percentage       | `50` | `100` |    `80` |  `1` |
| `participation` | Class participation (`/10`) |  `0` |  `10` |     `5` |  `1` |

## Prediction Formulas

### 1. Score Regression (`0–100`)

The raw score combines weighted contributions from all three student inputs against an intercept of `20.0`, then rounds and clamps the output to `[0, 100]`:

$$\text{raw} = 20.0 + 1.8 \times \text{studyHours} + 0.3 \times \text{attendance} + 1.5 \times \text{participation}$$

$$\text{score} = \min(100,\ \max(0,\ \text{round}(\text{raw})))$$

For the default inputs (`studyHours = 15`, `attendance = 80`, `participation = 5`):

- `20.0 + (15 * 1.8) + (80 * 0.3) + (5 * 1.5) = 20 + 27 + 24 + 7.5 = 78.5` → rounded to **`79`**.

### 2. Grade Classification

Predicted scores map deterministically to five letter grades:

| Condition          | Grade |
| ------------------ | :---: |
| `score >= 80`      | **A** |
| `70 <= score < 80` | **B** |
| `60 <= score < 70` | **C** |
| `50 <= score < 60` | **D** |
| `score < 50`       | **F** |

### 3. Boundary Confidence (`70%–99%`)

Confidence reflects how far the predicted score sits from the nearest grade boundary (`50`, `60`, `70`, `80`):

```ts
const boundaries = [50, 60, 70, 80];
const minDist = Math.min(...boundaries.map((b) => Math.abs(score - b)));
const confidence = Math.min(99, Math.round(70 + minDist * 1.5));
```

- Scores right on a threshold (e.g., `70`, `80`) have `minDist = 0` → **`70%` confidence**.
- Scores well inside a grade band (e.g., `99` or `100`, where `minDist = 20`) saturate at **`99%` confidence**.

## Recommendation Engine

[`src/routes/recommendations.tsx`](../src/routes/recommendations.tsx) validates incoming URL search parameters via Zod (`score` default `75`, `grade` default `"C"`, `confidence` default `85`) and selects one of five coaching tiers based on `score`:

| Score Tier    | Headline                               | Focus Areas                                                                   |
| ------------- | -------------------------------------- | ----------------------------------------------------------------------------- |
| **`>= 80`**   | _Great job! You're doing really well._ | Advanced challenge problems, peer teaching, related topic exploration         |
| **`70 – 79`** | _Good performance overall._            | Targeted weak-area drills, timed mock exams, active recall flashcards         |
| **`60 – 69`** | _Average score — room to grow._        | +5 hrs/week structured study, weekly tutoring, foundational review            |
| **`50 – 59`** | _Needs improvement._                   | 25-minute daily habit, accountability partner, regular class attendance       |
| **`< 50`**    | _Score is very low — action needed._   | Teacher consultation, step-by-step fundamentals rebuild, fixed daily schedule |

## Future ML Integration Path

To upgrade from the client-side heuristic to a trained Random Forest backend without breaking the UI contract:

1. Introduce a TanStack Start server function (`createServerFn`) or external Python/FastAPI inference endpoint returning `{ score, grade, confidence, featureImportances }`.
2. Preserve live optimistic slider preview or debounce API calls on `/predict`.
3. Extend `PredictionLoader` to await the real inference promise while displaying progress states.
4. Surface per-feature SHAP / permutation importance breakdowns on `/recommendations` using the existing `recharts` chart components in `src/components/ui/chart.tsx`.
