This wiki documents the **lohoff-demo** project: a React/TypeScript showcase application built by [HZ Digital](https://hz.digital) for [Lohoff](https://www.lohoff.com), demonstrating a branded landing page and an interactive data playground.

---

## Contents

| Page | Description |
|------|-------------|
| [Getting Started](./Getting-Started) | Prerequisites, installation, and local development |
| [Architecture](./Architecture) | Tech stack, project structure, and design decisions |
| [Pages & Routing](./Pages-&-Routing) | Route definitions and page-level behaviour |
| [Components](./Components) | Breakdown of all custom components |
| [State Management](./State-Management) | Zustand store — language, theme, and demo tab state |
| [Data & Types](./Data-&-Types) | Demo data format, CSV/JSON source, and TypeScript types |
| [Theming](./Theming) | Design system, CSS variables, and dark mode |
| [Features](./Features) | Feature-Log mit Anforderungen und Umsetzungsdetails |
| [Bugs](./Bugs) | Bug-Tracker mit Status und Lösungsbeschreibungen |


---

## Project at a glance

- **Framework**: React 19 + TypeScript, bundled with Vite
- **Styling**: Tailwind CSS v4 with CSS custom properties
- **UI library**: shadcn/ui (New York style) + Radix UI primitives
- **Charts**: Recharts (via shadcn chart wrapper)
- **Tables**: TanStack Table v8
- **Routing**: React Router v7
- **State**: Zustand v5
- **Language toggle**: German / English (DE/EN)
- **Theme**: Light / Dark mode support

The app has two main routes:

| Route | Page |
|-------|------|
| `/` | `LandingPage` — brand hero with navigation cards |
| `/playground` | `PlaygroundPage` — interactive data table and charts |
