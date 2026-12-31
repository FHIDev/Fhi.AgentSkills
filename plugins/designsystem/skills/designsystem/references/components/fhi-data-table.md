# fhi-data-table

Tabell for strukturert visning av data. Innført i v0.37.0.

Komponentgruppen består av tre elementer som alltid brukes sammen:

- `fhi-data-table` — tabell-container
- `fhi-data-table-row` — rad
- `fhi-data-table-cell` — celle

```typescript
import '@folkehelseinstituttet/designsystem/fhi-data-table';
import '@folkehelseinstituttet/designsystem/fhi-data-table-row';
import '@folkehelseinstituttet/designsystem/fhi-data-table-cell';
```

## Innhold

- [Viktig: ikke native HTML-tabell](#viktig-ikke-native-html-tabell)
- [fhi-data-table](#fhi-data-table-1)
- [fhi-data-table-row](#fhi-data-table-row)
- [fhi-data-table-cell](#fhi-data-table-cell)
- [Eksempler](#eksempler)

---

## Viktig: ikke native HTML-tabell

Komponentene bruker **ikke** native `<table>`/`<tr>`/`<td>`/`<th>`. De rendres med CSS
grid (rader med subgrid) fra v0.49.0 — i eldre versjoner med `display: table` /
`table-row` / `table-cell` — og setter ARIA-roller for å bevare semantikk:

| Element | Rolle |
|---------|-------|
| `fhi-data-table` | `role="table"` |
| `fhi-data-table-row` | `role="row"` |
| `fhi-data-table-cell` (body) | `role="cell"` |
| `fhi-data-table-cell` (header) | `role="columnheader"` |

For tilgjengelighet: sett alltid `caption` på tabellen (gir både synlig bildetekst og
`aria-label`), og marker overskriftsrader med `variant="header"`.

## fhi-data-table

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `caption` | `caption` | `string` | — | Tabelltekst. Settes som synlig caption og som `aria-label` på tabellen |
| `striped` | `striped` | `boolean \| undefined` | `undefined` | Vekslende radfarger for bedre lesbarhet |

Slot: `fhi-data-table-row`-elementer.

## fhi-data-table-row

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `variant` | `variant` | `'header' \| 'body'` | `'body'` | Radtype. `header` setter automatisk `variant="header"` på alle child-celler |

Slot: `fhi-data-table-cell`-elementer.

## fhi-data-table-cell

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `variant` | `variant` | `'header' \| 'body'` | `'body'` | Celletype. Styres normalt av forelderraden — sett sjelden manuelt |
| `columnSpan` | `column-span` | `number \| undefined` | `undefined` | Antall kolonner cellen fyller (fra v0.49.0). Verdi over 1 setter også `aria-colspan` |

Slot: vilkårlig innhold (tekst, `fhi-tag`, `fhi-checkbox`, osv.).

Innholdet i en celle justeres med `--fhi-data-table-cell-justify-content`
(default `start`), for eksempel `end` for tallkolonner. `text-align` på
cellen har ingen effekt, fordi innholdet ligger i en flex-container i
shadow DOM (bekreftet i Chrome i v0.52.2). Upstreams Storybook-eksempel
bruker variabelen, men den står ikke i manifestets `cssProperties` eller i
MDX-en: verifisert atferd i publisert CSS, ikke en dokumentert stabil
stylingkontrakt.

```html
<fhi-data-table-cell style="--fhi-data-table-cell-justify-content: end">392 106</fhi-data-table-cell>
```

## Eksempler

```html
<fhi-data-table caption="Ansatte" striped>
  <fhi-data-table-row variant="header">
    <fhi-data-table-cell>Navn</fhi-data-table-cell>
    <fhi-data-table-cell>Avdeling</fhi-data-table-cell>
    <fhi-data-table-cell>Status</fhi-data-table-cell>
  </fhi-data-table-row>
  <fhi-data-table-row>
    <fhi-data-table-cell>Rad 1</fhi-data-table-cell>
    <fhi-data-table-cell>Smittevern</fhi-data-table-cell>
    <fhi-data-table-cell><fhi-tag color="success">Aktiv</fhi-tag></fhi-data-table-cell>
  </fhi-data-table-row>
</fhi-data-table>
```

Cellene kan inneholde andre komponenter (krever egen import, f.eks. `fhi-tag`).

En celle kan fylle flere kolonner, eller hele raden, med `column-span` (fra v0.49.0).
Tabellens kolonnetall er den høyeste summen av cellenes `column-span` i en rad:

```html
<fhi-data-table caption="Priser">
  <fhi-data-table-row variant="header">
    <fhi-data-table-cell>Vare</fhi-data-table-cell>
    <fhi-data-table-cell column-span="2">Pris</fhi-data-table-cell>
  </fhi-data-table-row>
  <fhi-data-table-row>
    <fhi-data-table-cell>Rad 1</fhi-data-table-cell>
    <fhi-data-table-cell>Uten mva.</fhi-data-table-cell>
    <fhi-data-table-cell>Med mva.</fhi-data-table-cell>
  </fhi-data-table-row>
</fhi-data-table>
```
