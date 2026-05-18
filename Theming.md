## Design system

The project uses Tailwind CSS v4 with a fully CSS-variable-based design token system. All tokens are defined in [src/index.css](../src/index.css) and exposed to Tailwind via the `@theme inline` block.

---

## Brand colours

| Token | OKLCH value | Role |
|-------|------------|------|
| `--primary` | `oklch(0.8066 0.145782 218.9141)` | Lohoff blue — buttons, active states, dots |
| `--primary-hover` | `oklch(0.750 0.145782 218.9141)` | Hover variant of primary |
| `--primary-foreground` | `oklch(0.985 0 0)` | Text on primary background (near-white) |
| `--secondary` | `oklch(0.7303 0.1689 35.88)` | Lohoff orange — badges, accents |
| `--secondary-foreground` | `oklch(1 0 0)` | Text on secondary background (white) |

---

## Semantic tokens

| Token | Light mode | Dark mode | Role |
|-------|-----------|-----------|------|
| `--background` | `oklch(1 0 0)` (white) | `oklch(0.145 0 0)` (near-black) | Page background |
| `--foreground` | `oklch(0.145 0 0)` | `oklch(0.985 0 0)` | Default text |
| `--muted` | `oklch(0.8452 0 0)` | `oklch(0.269 0 0)` | Subtle backgrounds |
| `--muted-foreground` | `oklch(0.556 0 0)` | `oklch(0.708 0 0)` | Placeholder / subdued text |
| `--accent` | `oklch(0 0 0 / 3%)` | — | Hover backgrounds |
| `--border` | `oklch(0.922 0 0)` | — | Borders |
| `--radius` | `0.625rem` | — | Base border-radius |

---

## Dark mode

Dark mode tokens are declared in the `.dark` selector block in `src/index.css`. Apply dark mode by adding the `dark` class to the `<html>` element.

The `useUIStore` store holds a `theme` state (`"light" | "dark"`). To wire it up:

```tsx
// In src/main.tsx or src/content/manager.tsx
import { useUIStore } from "@/store/ui-store";
import { useEffect } from "react";

function ThemeSync() {
  const { theme } = useUIStore();
  useEffect(() => {
    document.documentElement.classList.toggle("dark", theme === "dark");
  }, [theme]);
  return null;
}
```

---

## Radius scale

| Tailwind token | Value |
|----------------|-------|
| `rounded-sm` | `calc(0.625rem - 4px)` ≈ 6px |
| `rounded-md` | `calc(0.625rem - 2px)` ≈ 8px |
| `rounded-lg` | `0.625rem` = 10px |
| `rounded-xl` | `calc(0.625rem + 4px)` ≈ 14px |

---

## Chart colours

Recharts charts reference CSS variables for their series colours:

| Variable | Used for |
|----------|---------|
| `--chart-1` | Revenue series |
| `--chart-2` | Profit series |
| `--chart-3` | Orders series (reserved) |

These are defined in `src/index.css` and passed through `chartConfig` in `DemoCharts`.

---

## Typography

The project uses the `font-roboto` utility class. The Roboto font is not bundled — it should be loaded via a `<link>` tag or `@font-face` rule if needed in production. Currently the app inherits the browser's default sans-serif as a fallback.

---

## Customising the theme

To change the primary brand colour, update `--primary` (and optionally `--primary-hover`) in `src/index.css`:

```css
:root {
  --primary: oklch(0.70 0.18 260); /* example: a different blue */
  --primary-hover: oklch(0.65 0.18 260);
}
```

The change propagates automatically to all Tailwind utilities that use `text-primary`, `bg-primary`, `border-primary`, etc.
