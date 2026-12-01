# AI Room Design (MVP)

**Live demo: https://ai-roomdesign-6ec4b.web.app/**

A browser app where homeowners and interior designers can start from a basic room, furnish it at real measurements in a 2D plan, see the same design in 3D, and share it as a file that anyone else can open and keep editing.

Behind the scenes a single **room JSON** holds the design at every step, so the 2D plan, the 3D view and the saved file always show the same thing.

## What the MVP includes

1. **New room** – enter the room's width and length in feet (fixed 10 ft walls) and see a live preview before creating it.
2. **Furniture catalog** – six fixed standard sizes (in feet) suited to typical Indian homes: bed (queen), sofa (3 seat), table (4 seat), chair, TV (on stand) and locker (steel almirah). Searchable by name.
3. **2D plan editor** – drag furniture into the room, rotate it with a rotation ring, delete it. A dotted grid (1 dot = 1 ft) is shown and moves snap to 0.25 ft, so measurements match real sizes.
4. **Clearance checks** – the gap between items is shown in feet, items that are closer than the recommended 1.5 ft are flagged, and overlaps are refused.
5. **3D preview** – the same design rendered in 3D (Three.js) and updated immediately after every edit. It is a preview, not photorealistic rendering.
6. **Download JSON** – save the design as a file (empty rooms are refused with a message).
7. **Upload JSON** – open a design from a file (1 MB max). The file is validated against the schema, an invalid file is rejected with a clear message, and you are asked to confirm before replacing a design that is already open.
8. **AI analyzer** – an AI-powered tool that analyzes the design and provides suggestions for improvement.

### Not in the MVP
Accounts or login, cloud storage (designs are shared only as files), AI analyzer, buying, pricing or checkout, and photorealistic rendering.

## Tech stack

| Area | Tech |
|---|---|
| Web app (`apps/web`) | React 18, TypeScript, Vite, Chakra UI, Zustand, React Router, Three.js |
| API (`apps/api`) | Node.js, Express, TypeScript |
| Hosting | Firebase Hosting (`firebase.json`), Firebase Functions (`functions/`) |
| Tests | Jest |

## Project structure

```
apps/web/      React front end (new-room, editor, 2D plan, 3D view, room JSON logic)
apps/api/      Express API
functions/     Firebase Functions
docs/          Requirements, mocks, work items, test plans and the room JSON schema
```

The room JSON format is described in [docs/project/room-plan-schema.md](docs/project/room-plan-schema.md) and the project's purpose and goals in [docs/project/intent.md](docs/project/intent.md).

## Run locally

Requires Node.js 18+.

```bash
npm run setup     # install dependencies for the root, api and web
npm run dev       # start the API and the web app together
npm test          # run the api and web tests
npm run build     # build both apps
```

## Deploy

The web app is hosted on Firebase Hosting. From the repo root:

```bash
cd apps/web
npm run deploy    # builds the app and runs: firebase deploy --only hosting
```

Requires the Firebase CLI and being logged in (`firebase login`). `.firebaserc` is not committed, so run `firebase use <your-project-id>` first.
