# Getting Started

## Prerequisites

| Tool | Minimum version |
|------|-----------------|
| Node.js | 18.x |
| npm | 9.x |

## Installation

```bash
# 1. Clone the repository (or use the GitHub template button)
git clone https://github.com/HZDigital/lohoff-demo.git
cd lohoff-demo

# 2. Install dependencies
npm install
```

## Development server

```bash
npm run dev
```

The app will be available at `http://localhost:5173` by default (Vite default port).

## Build for production

```bash
npm run build
```

Output is placed in the `dist/` folder. Preview the production build locally with:

```bash
npm run preview
```

## Linting

```bash
npm run lint
```

Uses ESLint with the configuration defined in `eslint.config.js`.

---

## Quickstart via GitHub Codespaces

1. Open the repository on GitHub.
2. Click **Use this template → Open in a codespace**.
3. Wait for the environment to initialize.
4. Run `npm run dev` inside the integrated terminal.
5. VS Code will forward port 5173 automatically.

---

## Path aliases

The `@` alias maps to `src/`. This is configured in both `vite.config.ts` and `tsconfig.app.json`:

```ts
// vite.config.ts
resolve: {
  alias: {
    "@": path.resolve(__dirname, "./src"),
  },
}
```

Use it in imports:

```ts
import { useUIStore } from "@/store/ui-store";
```

---

## Where to start editing

| File | Purpose |
|------|---------|
| [src/pages/landing-page.tsx](../src/pages/landing-page.tsx) | Marketing landing page content |
| [src/pages/playground-page.tsx](../src/pages/playground-page.tsx) | Interactive demo — **primary edit target** |
| [src/content/routes.tsx](../src/content/routes.tsx) | Add or remove application routes |
| [src/store/ui-store.ts](../src/store/ui-store.ts) | Global UI state (lang, theme, tab) |
| [public/demo-data-lohoff.json](../public/demo-data-lohoff.json) | Replace with your own demo data |
