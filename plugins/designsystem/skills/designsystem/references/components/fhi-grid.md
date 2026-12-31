# fhi-grid

CSS Grid layout-container.

```typescript
import '@folkehelseinstituttet/designsystem/fhi-grid';
```

## Properties

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `columns` | `columns` | `number` | `12` | Antall like `1fr`-kolonner |
| `rows` | `rows` | `number` | `1` | Antall like `1fr`-rader. Setter `grid-template-rows: repeat(N, 1fr)`. |
| `gap` | `gap` | `'small' \| 'medium' \| 'large' \| number \| '{tall}px' \| '{tall}rem'` | `'medium'` | Avstand mellom celler |

Hvert barn opptar én kolonne. Med standard 12 kolonner blir barna altså
smale: sett `columns` til antall like kolonner, eller la barna spenne over
flere kolonner med vanlig CSS (`grid-column: span 6`). Med `rows` kan barna
plasseres med `grid-row` og `grid-column`. Upstream anbefaler 12 kolonner,
eventuelt 2, 3, 4, 6 eller 16.

`gap`: `small`, `medium` og `large` gir `--fhi-spacing-100`, `-200` og
`-300` (0.5, 1 og 1.5rem). Et tall tolkes som px (`gap="8"` gir 8px). En
verdi med `px` eller `rem` brukes direkte (`gap="2rem"`). Foretrekk de
navngitte verdiene.

Sett `small`, `medium` og `large` som HTML-attributt. De virker gjennom
CSS-selektorer på attributtet, og `gap` reflekteres ikke: `grid.gap = 'large'`
fra kode endrer ikke attributtet. Avstanden følger fortsatt et navngitt
`gap`-attributt, og er `medium` når elementet ikke har et. Bruk
`setAttribute('gap', 'large')`.
Bekreftet i v0.52.2. For React, se
[React 19+](../framework-setup.md#react-19); for Angular-wrapperne, se
[Angular-wrappere](../framework-setup.md#angular-wrappere-fra-v0500).

Grid er ment for deler av en side, ikke hele sidelayouten.

## Eksempler

```html
<fhi-grid columns="3" gap="large">
  <div>Kolonne 1</div>
  <div>Kolonne 2</div>
  <div>Kolonne 3</div>
</fhi-grid>

<!-- Eksplisitte rader -->
<fhi-grid columns="2" rows="3" gap="medium">
  <div>Celle 1</div>
  <div>Celle 2</div>
  <div>Celle 3</div>
  <div>Celle 4</div>
  <div>Celle 5</div>
  <div>Celle 6</div>
</fhi-grid>

<!-- 12 kolonner (default): barna spenner over kolonner med CSS -->
<fhi-grid>
  <div style="grid-column: span 8;">Hovedinnhold</div>
  <div style="grid-column: span 4;">Sidefelt</div>
</fhi-grid>
```
