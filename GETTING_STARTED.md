# Getting Started

## Project links

- Live application: https://uefa-champions-league-2026-27-predictor.ai.studio/
- GitHub repository: https://github.com/divyansh1803/UEFA-Champions-League-2026-27-Predictor-Analytics

This project is presented in its README as a UEFA Champions League 2026/27 predictor and football analytics application.

## Explore the live application

Open the live application to inspect its current interface. The repository README describes a 36-club league-phase model, team and player analysis, standings, qualification scenarios, predictions and knockout-stage simulation.

The source files needed to verify the complete page-by-page navigation are not present in the current repository snapshot. For that reason, this guide does not invent button names or navigation steps.

## Run the repository locally

### Prerequisites
- Node.js and npm.
- Git.
- A code editor.

### Clone and install

```bash
git clone https://github.com/divyansh1803/UEFA-Champions-League-2026-27-Predictor-Analytics.git
cd UEFA-Champions-League-2026-27-Predictor-Analytics
npm install
```

### Environment configuration

The repository includes `.env.example` with:
- `GEMINI_API_KEY` — required by the Gemini API integration in `server.ts`.
- `APP_URL` — hosted application URL described in the example file.

Create a local `.env.local` file when needed and provide your own key. Never commit API keys or secrets.

### Start the development server

The `package.json` script is:

```bash
npm run dev
```

It runs `tsx server.ts`. The server listens on port 3000 and mounts Vite middleware in development.

### Build and type-check

```bash
npm run build
npm run lint
```

The build script runs Vite build and bundles `server.ts` with esbuild. The lint script runs `tsc --noEmit`.

## Important repository limitation

The current repository tree does not contain `src/main.tsx` or the `src/` directory, although `index.html` references `/src/main.tsx`. This means the checked-in snapshot is not sufficient by itself to reproduce the full frontend. The live app may be deployed from a different or more complete source state.

See the [Project Guide](USER_MANUAL.md) for the features currently described by the repository README.
