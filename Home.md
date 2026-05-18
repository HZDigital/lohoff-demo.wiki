# Lohoff Demo — Wiki

This wiki documents the **lohoff-demo** project: a React/TypeScript showcase application built by [HZ Digital](https://hz.digital) for [Lohoff](https://www.lohoff.com), demonstrating a branded landing page and an interactive data playground.

---

## Contents

| Page | Description |
|------|-------------|
| [Getting Started](./getting-started.md) | Prerequisites, installation, and local development |
| [Architecture](./architecture.md) | Tech stack, project structure, and design decisions |
| [Pages & Routing](./pages-and-routing.md) | Route definitions and page-level behaviour |
| [Components](./components.md) | Breakdown of all custom components |
| [State Management](./state-management.md) | Zustand store — language, theme, and demo tab state |
| [Data & Types](./data-and-types.md) | Demo data format, CSV/JSON source, and TypeScript types |
| [Theming](./theming.md) | Design system, CSS variables, and dark mode |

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
