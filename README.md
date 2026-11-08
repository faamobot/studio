# Zombie Rampage

A browser-based 3D wave-survival shooter built with Next.js, React, TypeScript, and Three.js. Fight through increasingly difficult zombie waves, manage health and ammunition, and try to survive.

## Features

- First-person movement and shooting in a 3D arena
- Multiple zombie types and escalating waves
- Health, ammunition, score, and wave HUD
- Start, pause, and game-over screens
- Dark visual style with hit and damage feedback

## Requirements

- Node.js 20 or newer
- npm

## Run locally

```bash
git clone https://github.com/faamobot/studio.git
cd studio
npm install
npm run dev
```

Open [http://localhost:9002](http://localhost:9002). The development script starts Next.js on port 9002.

Useful commands:

```bash
npm run build
npm run start
npm run typecheck
```

## Project structure

- `src/app/` — application route, global styles, and metadata
- `src/components/game/` — gameplay, HUD, menus, and effects
- `src/ai/` — Genkit setup and wave-generation logic

The project includes Google AI / Genkit dependencies; the core wave configuration currently uses deterministic logic. Configure provider credentials before adding or enabling features that call a hosted model.

## License

No license file is currently included. Contact the repository owner before reusing this project.
