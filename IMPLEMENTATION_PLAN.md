# Client Intake + Estimate Tool — Implementation Plan

## 1) Project Summary
Build a practical portfolio app for freelance discovery calls: collect project requirements, generate effort/cost ranges, and produce a clean client-ready summary.

## 2) Goals / Success Criteria
- Fast intake form for project scope, timeline, budget, priorities, and constraints.
- Automatic estimate range output (low/likely/high) based on configurable assumptions.
- Exportable summary (copy-ready and/or downloadable format).
- Deployed demo suitable for Upwork proposal links.

## 3) Stack Decisions
- Frontend: Vite + React + TypeScript
- Styling: custom CSS
- State: React state/reducer (no heavy framework required)
- Deploy: Vercel

## 4) v1 Feature Scope
- Multi-step intake form:
  - project type
  - feature complexity
  - integrations
  - timeline target
  - budget band
  - risks/unknowns
- Estimate engine:
  - weighted scoring
  - low/likely/high hours
  - cost range from hourly rate input
- Output:
  - summary card
  - copy-to-clipboard brief

## 5) Test Plan
- Unit tests for estimate calculation logic.
- Basic component flow test (form -> estimate output).
- Lint + typecheck pass.

## 6) Deliverables
- Public GitHub repo
- Live Vercel URL
- Case-study entry update on portfolio site
