## Overview

Global UI state is managed with a single [Zustand](https://zustand-demo.pmnd.rs/) store. There are no React context providers — components subscribe directly by calling `useUIStore()`.

**File**: [src/store/ui-store.ts](../src/store/ui-store.ts)

---

## Store shape

```ts
interface UIStates {
  lang: "DE" | "EN";
  setLang: (lang: "DE" | "EN") => void;

  theme: "light" | "dark";
  setTheme: (theme: "light" | "dark") => void;

  currentDemoTab: "introduction" | "demo-views";
  setCurrentDemoTab: (tab: "introduction" | "demo-views") => void;
}
```

### Initial values

| State | Default |
|-------|---------|
| `lang` | `"DE"` |
| `theme` | `"light"` |
| `currentDemoTab` | `"introduction"` |

---

## State descriptions

### `lang`
Controls the display language throughout the app. Used in:
- `Header` — nav item labels and language toggle button
- `Footer` — legal link labels
- `LandingPage` — hero sub-heading and card content
- `LandingCard` — CTA button text

Toggle it by calling `setLang("EN")` or `setLang("DE")`. The `Header` component exposes a `Globe` icon button that calls `setLang(lang === "DE" ? "EN" : "DE")`.

### `theme`
Intended to control light/dark mode. The value is stored but the dark mode class application is not yet wired to the DOM — hook this up in `manager.tsx` or `main.tsx` by adding/removing the `"dark"` class on `<html>` when `theme` changes. The CSS already includes a `.dark` class block in `src/index.css`.

### `currentDemoTab`
Controls which view is shown on the `/playground` route:

| Value | Renders |
|-------|---------|
| `"introduction"` | `<DeleteMe />` onboarding instructions |
| `"demo-views"` | Year filter + `<DemoTable />` + `<DemoCharts />` |

Set by the `DemoSidebar` navigation items and by the "View Demo" button inside `<DeleteMe />`.

---

## Usage pattern

```tsx
import { useUIStore } from "@/store/ui-store";

function MyComponent() {
  const { lang, setLang } = useUIStore();

  return (
    <button onClick={() => setLang("EN")}>
      {lang === "DE" ? "Sprache wechseln" : "Change language"}
    </button>
  );
}
```

---

## Extending the store

Add new state by extending the `UIStates` interface and the `create` call:

```ts
interface UIStates {
  // ... existing state ...
  sidebarOpen: boolean;
  setSidebarOpen: (open: boolean) => void;
}

export const useUIStore = create<UIStates>((set) => ({
  // ... existing defaults ...
  sidebarOpen: true,
  setSidebarOpen: (open) => set({ sidebarOpen: open }),
}));
```
