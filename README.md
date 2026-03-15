# SpendLens

**Tagline:** Zoom into your finances.

SpendLens is a privacy-first AI financial analyzer that helps users upload statements, get instant spending insights, and auto-delete their data after processing.

## Core USPs

- No login required
- No credit card required
- No bank account linking
- Auto-delete after analysis
- Instant AI-powered financial insights

## Current Project Status

This repository currently includes:

- Landing page: [index.html](./index.html)
- Styling: [styles.css](./styles.css)
- Product requirements: [Requirement.md](./Requirement.md)

## Run locally

From the project folder, serve it as a static site. Example:

- `npx serve -l 4173 .`

Then open:

- `http://localhost:4173`

## Planned next steps

- Add upload experience behind the **TRY NOW** CTA
- Connect frontend to FastAPI backend
- Add document parsing + AI analysis pipeline
- Add privacy/deletion status indicators in UI
