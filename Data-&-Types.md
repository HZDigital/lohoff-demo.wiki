## Demo dataset

The playground page loads business performance data from a static JSON file served from the `public/` directory.

| File | Format | Location |
|------|--------|----------|
| `demo-data-lohoff.json` | JSON array of objects | `public/demo-data-lohoff.json` |
| `demo-data-lohoff.csv` | CSV (source file) | `public/demo-data-lohoff.csv` |

The JSON file is the authoritative source used at runtime. The CSV is provided as a reference/editing convenience.

---

## `CsvRow` type

**File**: [src/types/csv-row.ts](../src/types/csv-row.ts)

```ts
export interface CsvRow {
  Quarter: string;
  Year: string;
  Revenue: string;
  Profit: string;
  Orders: string;
  "Customer Satisfaction (%)": string;
}
```

> All fields are `string` because they are parsed directly from JSON (originally from CSV). Components that need numeric values call `parseFloat()` or `parseInt()` at the point of use — for example in `DemoCharts`.

### Fields

| Field | Description | Example |
|-------|-------------|---------|
| `Quarter` | Quarter label | `"Q1"`, `"Q2"`, `"Q3"`, `"Q4"` |
| `Year` | Calendar year as string | `"2023"` |
| `Revenue` | Revenue figure (string) | `"1250000"` |
| `Profit` | Profit figure (string) | `"340000"` |
| `Orders` | Number of orders (string) | `"412"` |
| `Customer Satisfaction (%)` | Satisfaction score | `"87.5"` |

---

## Replacing the demo data

1. Replace `public/demo-data-lohoff.json` with your own JSON array.
2. Update the `CsvRow` interface in `src/types/csv-row.ts` to match your data shape.
3. Update `DemoTable` column definitions and `DemoCharts` data mapping accordingly.

**Example custom data shape:**

```json
[
  { "Quarter": "Q1", "Year": "2024", "Revenue": "980000", "Profit": "210000", "Orders": "310", "Customer Satisfaction (%)": "91" },
  { "Quarter": "Q2", "Year": "2024", "Revenue": "1100000", "Profit": "265000", "Orders": "388", "Customer Satisfaction (%)": "89" }
]
```

---

## Data flow in the Playground

```
public/demo-data-lohoff.json
        │
        │  fetch() on mount
        ▼
PlaygroundPage  (useState: data, selectedYear)
        │
        ├──► DemoTable  (filtered data)
        └──► DemoCharts (filtered data)
```

The `selectedYear` filter is applied in `PlaygroundPage` before passing `filteredData` down as props. Neither child component manages filtering internally.

---

## Adding more data fields to the charts

`DemoCharts` currently plots `revenue` and `profit`. To add `orders` as a third series:

1. Add `orders` to `chartConfig`:

```ts
const chartConfig = {
  revenue: { label: "Revenue", color: "hsl(var(--chart-1))" },
  profit:  { label: "Profit",  color: "hsl(var(--chart-2))" },
  orders:  { label: "Orders",  color: "hsl(var(--chart-3))" }, // already defined
};
```

2. Add a `<Bar>` or `<Line>` element for `dataKey="orders"` in both chart variants.

> Note: Orders are on a different scale to Revenue and Profit. Consider using a secondary Y-axis (`<YAxis yAxisId="right" orientation="right" />`).
