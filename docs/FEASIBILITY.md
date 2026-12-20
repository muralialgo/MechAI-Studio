# MechAI Studio - Feasibility Report

## 1. Goal
AI-powered mechanical CAD, drawing, GD&T and standards app (Android-first).

## 2. Android feasibility
- Build as a React + Vite PWA, installable on Android from Chrome.
- Develop on the phone using GitHub Codespaces in the mobile browser (free hours are limited per month).
- Works offline for core drawing and calculators. AI features need internet.
- Low-end phones: keep 3D optional and lightweight.
- A native Android app (Capacitor wrapper) can come later.

## 3. CAD engine options (2D sketch, 3D, free/open source)
- 2D sketch and drawing: SVG/Canvas. Fully feasible.
- 3D display: Three.js. Feasible.
- 3D solid modeling and STEP: OpenCascade.js (WASM). Feasible but heavy (large download, slow on weak phones).
- DXF export: open-source DXF libraries. Feasible.
- Sketch constraints: full parametric solver is hard. Start with simple dimension-driven sketches.

## 4. GD&T / ISO GPS / ASME Y14.5 implementation
- Feasible: GD&T symbol library, feature control frame rendering, datum symbols, data model for tolerances.
- Feasible: limits and fits (ISO 286) from published formulas and tables, plus IS/BIS equivalents where data is available.
- Partial: automatic checking of drawings against standards (rules for common mistakes only).
- Not possible: embedding standards text. ISO, ASME and BIS documents are copyrighted. The app can explain concepts in original wording and link to the source standards.

## 5. AI features and cost (free/low-cost)
- Use cases: explain a GD&T callout, suggest tolerances and fits, draft a drawing note, generate simple sketches from text.
- Needs a hosted model API. Cost per use or free-tier limits apply.
- Keep AI optional so the app works without it.
- Add a daily usage cap to control cost.

## 6. Tamil / English / Tanglish UI
- Tamil and English: standard i18n with Unicode fonts. Feasible.
- Tanglish input: a transliteration layer for typing, and the AI model for understanding mixed text. Feasible with some errors.
- Engineering terms may need a Tamil glossary that you review.

## 7. Technical gaps and risks
- Constraint solver complexity.
- OpenCascade.js performance and size on phones.
- Free Codespaces hours may run out.
- Standards copyright limits.
- AI cost and accuracy: GD&T answers must be verified by an engineer.
- Coding on a phone is slow. Work in small steps.

## 8. First milestone proposal
Milestone 1 (2D only):
1. Project setup, PWA, English/Tamil toggle.
2. 2D sketch: line, circle, arc, with dimensions.
3. GD&T feature control frame builder.
4. Limits and fits calculator (ISO 286).
5. Export to PNG/PDF.
Deferred: 3D, STEP, full constraints, AI drawing checks.
