## Overview

Components are organized into four directories under `src/components/`:

| Directory | Purpose |
|-----------|---------|
| `common/` | Brand-level shared components used across the app |
| `landing/` | Components specific to the landing page |
| `demo/` | Components specific to the playground / demo page |
| `ui/` | shadcn/ui primitives (generated — do not rename/move) |

---

## Common components

### `LohoffDot`

**File**: [src/components/common/lohoff-dot.tsx](../src/components/common/lohoff-dot.tsx)

A small filled circle in the primary brand colour, used as a visual punctuation mark after the Lohoff logo text.

**Props**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `size` | `"xs" \| "sm" \| "md" \| "lg" \| "xl"` | `"sm"` | Controls the diameter of the dot |

**Size map**

| Value | Tailwind class | Approx. size |
|-------|---------------|-------------|
| `xs` | `w-0.5 h-0.5` | 2 px |
| `sm` | `w-1 h-1` | 4 px |
| `md` | `w-2 h-2` | 8 px |
| `lg` | `w-3 h-3` | 12 px |
| `xl` | `w-4 h-4` | 16 px |

**Usage**

```tsx
// After a heading
<span>PENSION PIONEERS<LohoffDot size="lg" /></span>

// Inline in smaller text
<span>LOHOFF<LohoffDot size="sm" /></span>
```

---

## Landing components

### `LandingCard`

**File**: [src/components/landing/landing-card.tsx](../src/components/landing/landing-card.tsx)

A card used on the landing page to present a topic (Career, Solutions, About Us). Hovering applies a lift animation and a primary-coloured border accent.

**Props**

```ts
interface LandingCardProps {
  card: {
    title: string;
    description: string;
    link: string;
    badge?: string;   // Optional pill shown in the top-right corner
  };
}
```

**Features**
- Animated hover: card lifts (`mt-4 → mt-3 + mb-1`) and gains a subtle border.
- Optional `badge` prop renders a secondary-coloured pill (e.g. "5 NEW POSITIONS").
- A "MEHR ERFAHREN" / "LEARN MORE" CTA button (language-aware via `useUIStore`).
- Uses `LohoffDot` after the card title.

---

## Demo components

### `DemoTable`

**File**: [src/components/demo/demo-table.tsx](../src/components/demo/demo-table.tsx)

Renders a plain `<Table>` (shadcn) displaying the demo dataset.

**Props**

| Prop | Type | Description |
|------|------|-------------|
| `data` | `CsvRow[]` | Array of data rows to display |

**Columns displayed**: Quarter, Year, Revenue, Profit, Orders.

> The table is intentionally simple. Upgrade it with TanStack Table sorting/filtering if needed (the dependency is already installed).

---

### `DemoCharts`

**File**: [src/components/demo/demo-charts.tsx](../src/components/demo/demo-charts.tsx)

Renders a Recharts chart (bar or line) displaying Revenue and Profit over time. The chart type is toggled with a `ToggleGroup` button in the card header.

**Props**

| Prop | Type | Description |
|------|------|-------------|
| `data` | `CsvRow[]` | Array of data rows to visualize |

**Chart types**

| Toggle value | Chart | X-axis | Series |
|---|---|---|---|
| `"column"` | `BarChart` | `quarter` (e.g. "Q1 2023") | Revenue, Profit |
| `"line"` | `LineChart` | `quarter` | Revenue, Profit |

**Chart config** (for shadcn tooltip labels/colours):

```ts
const chartConfig = {
  revenue: { label: "Revenue", color: "hsl(var(--chart-1))" },
  profit:  { label: "Profit",  color: "hsl(var(--chart-2))" },
  orders:  { label: "Orders",  color: "hsl(var(--chart-3))" },
};
```

---

## Layout components

### `Header`

**File**: [src/layout/header.tsx](../src/layout/header.tsx)

The top navigation bar shown on non-playground routes.

**Props**

| Prop | Type | Description |
|------|------|-------------|
| `isPlayground` | `boolean` | When `true`, shows both Lohoff and HZ Digital logos side-by-side and hides the nav links |

**Features**
- Navigation items: Start, News/Aktuelles, About Us/Über uns, Solutions/Lösungen, Career/Karriere, Contact/Kontakt, Playground — all language-aware.
- Active item is tracked locally with `useState`.
- Language toggle button (`DE ↔ EN`) using the `Globe` icon from Lucide.

---

### `Footer`

**File**: [src/layout/footer.tsx](../src/layout/footer.tsx)

A slim 50 px footer bar with copyright text and legal links.

**Links** (language-aware): AGB / Terms and Conditions, Impressum / Imprint / Privacy Policy.

---

### `DemoSidebar`

**File**: [src/layout/demo-sidebar.tsx](../src/layout/demo-sidebar.tsx)

A `floating` shadcn sidebar used exclusively on the `/playground` route. It contains:

| Item | Tab value |
|------|-----------|
| Introduction | `"introduction"` |
| Demo Views | `"demo-views"` |

Clicking an item calls `setCurrentDemoTab()` from `useUIStore`. The active item is highlighted with `text-primary font-bold`.

---

## UI components (shadcn/ui)

All files in `src/components/ui/` are generated shadcn components. Key ones used by this project:

| Component | Used in |
|-----------|---------|
| `button` | `LandingCard`, `PlaygroundPage` |
| `card` | (available, not yet used) |
| `chart` | `DemoCharts` |
| `select` | `PlaygroundPage` year filter |
| `sidebar` | `DemoSidebar`, `Manager` |
| `table` | `DemoTable` |
| `toggle-group` | `DemoCharts` type switcher |

Refer to the [shadcn/ui docs](https://ui.shadcn.com) for the full API of each component. Since these files live in your repo, you can modify them freely.
