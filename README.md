# React + TypeScript + Vite + Hono (Cloudflare Workers)

A minimal full-stack starter template combining a **React 19 + TypeScript + Vite 6** frontend with a **Hono** API worker deployed on **Cloudflare Workers**.

## Tech Stack

- **Frontend:** React 19, TypeScript 5.8, Vite 6
- **Backend / Edge API:** Hono 4 (`src/worker/index.ts`)
- **Edge Platform:** Cloudflare Workers & Wrangler 4 (`@cloudflare/vite-plugin`)
- **Linting:** ESLint 9 with React Hooks & TypeScript ESLint

## Project Structure

```text
vite-react-template/
├── index.html                  # HTML shell mounting src/react-app/main.tsx
├── src/
│   ├── react-app/              # React client application & static assets
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   └── App.css / index.css
│   └── worker/
│       └── index.ts            # Hono Cloudflare Worker API entry point
├── wrangler.json               # Cloudflare Worker & SPA asset configuration
├── vite.config.ts              # Vite + Cloudflare plugin configuration
├── eslint.config.js            # ESLint flat config
└── package.json
```

## Getting Started

### Prerequisites
- Node.js 18+
- npm

### Installation

```bash
git clone https://github.com/wvwt9I0J/vite-react-template.git
cd vite-react-template
npm install
```

### Development

Start the Vite dev server (with Worker integration and HMR):

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start local development server with HMR |
| `npm run build` | Type-check (`tsc -b`) and build client & worker bundles |
| `npm run preview` | Build and preview the production output locally |
| `npm run lint` | Run ESLint across the repository |
| `npm run cf-typegen` | Generate Cloudflare Worker binding types via Wrangler |
| `npm run check` | Type-check, build, and run `wrangler deploy --dry-run` |
| `npm run deploy` | Deploy to Cloudflare Workers (`wrangler deploy`) |

## Deployment

```bash
npm run build && npm run deploy
```

Monitor live Worker logs with:

```bash
npx wrangler tail
```
