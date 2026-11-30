# Frequently Asked Questions

## Is this an official UEFA application?
No. It is an independent project. For official competition information, consult [UEFA.com](https://www.uefa.com/uefachampionsleague/).

## Where is the live application?
https://uefa-champions-league-2026-27-predictor.ai.studio/

## What does the repository README say the project does?
It describes a 36-club Champions League predictor and analytics experience covering league-phase standings, team comparisons, qualification scenarios, player information and knockout simulations.

## Why is this documentation cautious about the feature list?
The current repository snapshot does not contain the `src/` directory referenced by `index.html`. The feature list is therefore based on the README, not a full source-code audit of the deployed frontend.

## Can the project be run locally from this repository snapshot?
The package scripts and server are present, but the referenced `src/main.tsx` frontend entry point is absent from the checked-in tree. The repository snapshot may therefore be incomplete for a full local frontend build.

## What does the AI commentary endpoint do?
The checked-in `server.ts` defines `POST /api/commentary`. It sends match-event details to Gemini `gemini-2.5-flash` and returns generated commentary text. It requires `GEMINI_API_KEY`.

## Does the AI commentary endpoint prove that match predictions are AI-generated?
No. The commentary endpoint is separate from any match-prediction implementation. The prediction engine cannot be verified without the missing frontend/source modules.

## How do I install dependencies?
Run `npm install` in the repository directory.

## Which scripts are available?
- `npm run dev` — runs `tsx server.ts`.
- `npm run build` — runs Vite build and bundles the server.
- `npm start` — starts the bundled server.
- `npm run preview` — previews the frontend build.
- `npm run lint` — runs TypeScript checking.

## Which environment variable is required for AI commentary?
`GEMINI_API_KEY`. Keep the key private and do not commit it to GitHub.

## What is needed to complete the manual?
Add the actual `src/` frontend directory and imported application modules to the repository, then audit those files to document the deployed navigation and interactive controls accurately.
