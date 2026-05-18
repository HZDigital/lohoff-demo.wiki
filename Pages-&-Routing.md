## Route definitions

Routes are declared in [src/content/routes.tsx](../src/content/routes.tsx) as a plain array and consumed by `<Manager />`:

```ts
export const routes = [
  { path: "/",            element: LandingPage },
  { path: "/playground",  element: PlaygroundPage },
];
```

To add a new route, import your page component and append an entry to the array.

---

## `/` — Landing Page

**File**: [src/pages/landing-page.tsx](../src/pages/landing-page.tsx)

### Purpose
A branded hero page that introduces Lohoff as "PENSION PIONEERS". It mirrors the look of the Lohoff corporate website with a full-bleed background image, the main headline, and three navigation cards.

### Layout
Uses the standard `Header` + scrollable content + `Footer` shell (the `isPlayground` flag is `false`).

### Content
| Section | Description |
|---------|-------------|
| Background | Full-cover image from `https://www.lohoff.com/acapsy/img/bg-image.jpg` |
| Headline | "PENSION PIONEERS" with a branded `LohoffDot` |
| Sub-headline | "LOHOFF STELLT SICH VOR" / "LOHOFF INTRODUCES ITSELF" |
| Cards | Three `LandingCard` components (Career, Solutions, About Us) |

### Language support
All card titles, descriptions, and the sub-headline are sourced from `useUIStore().lang`. Switching between `"DE"` and `"EN"` in the header re-renders all text.

### Cards data

| Key | Title (DE) | Title (EN) | Badge |
|-----|-----------|-----------|-------|
| Karriere | Karriere | Career | "5 neue Stellen" / "5 new positions" |
| Lösungen | Lösungen | Solutions | — |
| Über uns | Über uns | About Us | — |

---

## `/playground` — Playground Page

**File**: [src/pages/playground-page.tsx](../src/pages/playground-page.tsx)

### Purpose
An interactive demo environment showing business data (revenue, profit, orders) loaded from a JSON file. Intended as a starting point for developers customizing the template.

### Layout
Uses the `DemoSidebar` + `SidebarInset` layout (no header/footer).

### Tab-based navigation
The playground has two tabs controlled by `useUIStore().currentDemoTab`:

| Tab | Value | What renders |
|-----|-------|-------------|
| Introduction | `"introduction"` | `<DeleteMe />` — setup instructions for new developers |
| Demo Views | `"demo-views"` | Year filter + `<DemoTable />` + `<DemoCharts />` |

The active tab is persisted in the Zustand store so that navigating away and back retains the state.

### Data loading
On mount, the page fetches `/demo-data-lohoff.json` from the `public/` folder:

```ts
useEffect(() => {
  fetch("/demo-data-lohoff.json")
    .then(res => res.json())
    .then((data: CsvRow[]) => setData(data));
}, []);
```

### Year filter
A `<Select>` component lets users filter the table and chart data by year. The available year options are derived dynamically from the loaded dataset.

### `DeleteMe` component
A temporary helper component that displays onboarding instructions (clone repo, run dev server, navigate to the playground file). **It is designed to be deleted** once the developer has customized the page.

---

## Layout switcher

**File**: [src/layout/page.tsx](../src/layout/page.tsx)

`<Page>` checks `useLocation().pathname` and renders one of two shell layouts:

```tsx
const isPlayground = useLocation().pathname === "/playground";

return isPlayground
  ? <DemoSidebar /> + <SidebarInset>{children}</SidebarInset>
  : <Header /> + <div>{children}</div> + <Footer />;
```
