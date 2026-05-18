This page tracks all features added to the project, including requirements, implementation details, and affected files.

---

## Feature log

| # | Feature | Status | Datum |
|---|---------|--------|-------|
| [F-001](#f-001-französische-übersetzung-fr) | Französische Übersetzung (FR) | ✅ Umgesetzt | 18.05.2026 |

---

## F-001 Französische Übersetzung (FR)

**Status**: ✅ Umgesetzt  
**Datum**: 18.05.2026

### Ziel

Die Anwendung soll neben Deutsch (DE) und Englisch (EN) auch auf **Französisch (FR)** verfügbar sein. Alle sichtbaren Texte – Navigation, Landing Page, Footer und die Playground-Seite – müssen in der jeweiligen Sprache ausgegeben werden.

### Anforderung

| Eigenschaft | Wert |
|-------------|------|
| Sprache | Französisch (FR) |
| Sprachcode | `"FR"` |
| Umschaltmechanismus | Globaler Zustand (Zustand-Store), Schaltfläche im Header |
| Zyklusreihenfolge | DE → EN → FR → DE |
| Standardsprache | DE (unverändert) |

**Betroffene Bereiche:**

- **Header** — Navigationspunkte und Sprachumschalter
- **Footer** — Rechtliche Links (AGB, Impressum)
- **Landing Page** — Unterüberschrift, alle drei Inhaltskarten (Titel, Beschreibung, Badge)
- **Landing Card** — CTA-Button-Beschriftung
- **Playground Page** — Jahresfilter-Beschriftung

### Technische Umsetzung

#### Store — `src/store/ui-store.ts`

Der `lang`-Typ wurde erweitert:

```ts
// Vorher
lang: "DE" | "EN";
setLang: (lang: "DE" | "EN") => void;

// Nachher
lang: "DE" | "EN" | "FR";
setLang: (lang: "DE" | "EN" | "FR") => void;
```

#### Header — `src/layout/header.tsx`

Alle Navigationspunkte wurden auf dreistufige Ausdrücke umgestellt. Beispiel:

```tsx
// Vorher
label: lang === "DE" ? "Aktuelles" : "News"

// Nachher
label: lang === "FR" ? "Actualités" : lang === "DE" ? "Aktuelles" : "News"
```

Der Sprachumschalter zykliert jetzt durch alle drei Sprachen:

```tsx
// Vorher
onClick={() => setLang(lang === "DE" ? "EN" : "DE")}

// Nachher
onClick={() => setLang(lang === "DE" ? "EN" : lang === "EN" ? "FR" : "DE")}
```

Die Anzeige des aktuellen Sprachcodes wurde vereinfacht:

```tsx
// Vorher
{lang === "DE" ? "DE" : "EN"}

// Nachher
{lang}
```

#### Footer — `src/layout/footer.tsx`

| Schlüssel | DE | EN | FR |
|-----------|----|----|-----|
| AGB | AGB | Terms and Conditions | CGV |
| Impressum | Impressum / Datenschutz | Imprint / Privacy Policy | Mentions légales / Confidentialité |

#### Landing Page — `src/pages/landing-page.tsx`

**Unterüberschrift**

| DE | EN | FR |
|----|----|----|
| STELLT SICH VOR | INTRODUCES ITSELF | SE PRÉSENTE |

**Karte: Karriere / Career / Carrière**

| Feld | DE | EN | FR |
|------|----|----|-----|
| Titel | Karriere | Career | Carrière |
| Beschreibung | Wir stellen erfahrene Fachkräfte ein … | We hire experienced professionals … | Nous recrutons des professionnels expérimentés … |
| Badge | 5 neue Stellen | 5 new positions | 5 nouveaux postes |

**Karte: Lösungen / Solutions / Solutions**

| Feld | DE | EN | FR |
|------|----|----|-----|
| Titel | Lösungen | Solutions | Solutions |
| Beschreibung | Unser Angebot ist so vielseitig … | Our offer is as versatile … | Notre offre est aussi polyvalente … |

**Karte: Über uns / About Us / À propos**

| Feld | DE | EN | FR |
|------|----|----|-----|
| Titel | Über uns | About Us | À propos |
| Beschreibung | Wer wir sind: PENSION PIONEERS … | Who we are: PENSION PIONEERS … | Qui nous sommes : PENSION PIONEERS … |

#### Landing Card — `src/components/landing/landing-card.tsx`

| DE | EN | FR |
|----|----|----|
| MEHR ERFAHREN | LEARN MORE | EN SAVOIR PLUS |

#### Playground Page — `src/pages/playground-page.tsx`

`lang` wurde aus dem Store destrukturiert und der Jahresfilter übersetzt:

| DE | EN | FR |
|----|----|----|
| Nach Jahr filtern: | Filter by Year: | Filtrer par année : |

### Verwendetes Muster

Sämtliche Übersetzungen folgen dem bestehenden Inline-Muster des Projekts. Ternäre Ausdrücke wurden von zweistufig auf dreistufig erweitert:

```tsx
// Zweistufig (alt)
lang === "DE" ? <DE-Text> : <EN-Text>

// Dreistufig (neu)
lang === "FR" ? <FR-Text> : lang === "DE" ? <DE-Text> : <EN-Text>
```

Es wurde bewusst auf eine externe i18n-Bibliothek verzichtet, um Konsistenz mit dem bestehenden Code zu wahren.

### Geänderte Dateien

| Datei | Art der Änderung |
|-------|-----------------|
| [src/store/ui-store.ts](../src/store/ui-store.ts) | Typerweiterung `lang` |
| [src/layout/header.tsx](../src/layout/header.tsx) | Navigationstexte + Sprachumschalter |
| [src/layout/footer.tsx](../src/layout/footer.tsx) | Rechtliche Links |
| [src/pages/landing-page.tsx](../src/pages/landing-page.tsx) | Unterüberschrift + alle drei Karten |
| [src/components/landing/landing-card.tsx](../src/components/landing/landing-card.tsx) | CTA-Button |
| [src/pages/playground-page.tsx](../src/pages/playground-page.tsx) | Jahresfilter-Beschriftung |

### Weitere Sprachen hinzufügen

Das gleiche Muster gilt für jede weitere Sprache (z. B. Spanisch `"ES"`):

1. Typ in `ui-store.ts` erweitern: `"DE" | "EN" | "FR" | "ES"`
2. Zyklusreihenfolge im Header-Toggle anpassen
3. Jeden Ternär-Ausdruck um einen weiteren Zweig ergänzen
