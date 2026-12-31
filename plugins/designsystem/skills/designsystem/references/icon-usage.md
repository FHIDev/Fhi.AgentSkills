# Ikonbruk

Veiledning for å bruke ikoner fra FHI Designsystem. Alle ikoner er basert på [Lucide Icons](https://lucide.dev/icons/).

---

## Innhold

- [Importere ikoner](#importere-ikoner)
- [Bruk i HTML](#bruk-i-html)
- [Properties](#properties)
- [Bruk med andre komponenter](#bruk-med-andre-komponenter)
- [Tilgjengelige ikoner](#tilgjengelige-ikoner)

---

## Importere ikoner

Hvert ikon er en egen web component og importeres individuelt:

```typescript
import '@folkehelseinstituttet/designsystem/fhi-icon-search';
import '@folkehelseinstituttet/designsystem/fhi-icon-check';
import '@folkehelseinstituttet/designsystem/fhi-icon-plus';
import '@folkehelseinstituttet/designsystem/fhi-icon-trash';
```

## Bruk i HTML

```html
<fhi-icon-search></fhi-icon-search>
<fhi-icon-check color="var(--fhi-color-success-text-default)"></fhi-icon-check>
<fhi-icon-trash size="large"></fhi-icon-trash>
```

---

## Properties

| Property | Type | Default | Beskrivelse |
|----------|------|---------|-------------|
| `color` | `string` | `'currentcolor'` | Ikonfarge (bruk design tokens) |
| `size` | `'xsmall' \| 'small' \| 'medium' \| 'large' \| number \| string` | `'medium'` | Ikonstørrelse |

### Størrelsestabell

| Verdi | Størrelse |
|-------|----------|
| `xsmall` | 1rem (16px) |
| `small` | 1.25rem (20px) |
| `medium` | 1.5rem (24px) |
| `large` | 2rem (32px) |
| Tall (f.eks. `48`) | px-verdi |
| Streng som slutter på `px` eller `rem` (f.eks. `'3rem'`) | Brukes direkte |
| Annen streng (f.eks. `'2em'`) | `console.warn` og fallback til 1.5rem |

Fra v0.48.1 har den indre `<svg>`-en `aria-hidden="true"`, så ikonet er skjult
for hjelpemidler.

---

## Bruk med andre komponenter

### I fhi-button

```typescript
// Husk å importere komponenten:
import '@folkehelseinstituttet/designsystem/fhi-button';
```

Ikoner inne i `fhi-button` dimensjoneres automatisk:

```html
<fhi-button><fhi-icon-plus></fhi-icon-plus> Legg til</fhi-button>

<!-- Kun ikon — knappen oppdager automatisk at den kun inneholder et ikon (siden v0.31.0). Gi ikonet role="img" og aria-label, se fhi-button -->
<fhi-button variant="subtle" color="neutral">
  <fhi-icon-search role="img" aria-label="Søk"></fhi-icon-search>
</fhi-button>
```

### I fhi-tag

```typescript
// Husk å importere komponenten:
import '@folkehelseinstituttet/designsystem/fhi-tag';
```

```html
<!-- v0.45.2+: ikon i egen slot. Før v0.45.2: ikonet først i default slot uten slot-attributt (slot="icon" vises ikke). -->
<fhi-tag color="success">
  <fhi-icon-check slot="icon"></fhi-icon-check>
  Fullført
</fhi-tag>
```

### I fhi-text-input (fra v0.35.0)

`fhi-text-input` har slottene `start` og `end` for ikon-plassering. Ikonet får automatisk `size="1.5rem"` og er visuelt (ikke klikkbart — slottene har `pointer-events: none`).

```typescript
import '@folkehelseinstituttet/designsystem/fhi-text-input';
import '@folkehelseinstituttet/designsystem/fhi-icon-user';
import '@folkehelseinstituttet/designsystem/fhi-icon-search';
```

```html
<fhi-text-input label="Brukernavn" name="username">
  <fhi-icon-user slot="start"></fhi-icon-user>
</fhi-text-input>

<fhi-text-input label="Søk" name="q">
  <fhi-icon-search slot="end"></fhi-icon-search>
</fhi-text-input>
```

Se [`fhi-text-input`](components/fhi-text-input.md) for runtime-validering og fargeoppførsel per tilstand.

---

## Tilgjengelige ikoner

> Ikonlisten nedenfor er verifisert mot `@folkehelseinstituttet/designsystem@0.52.2`
> (`file-text` lagt til i v0.38.0 og `home` i v0.51.0; ellers uendret fra v0.34.0).

Alle importeres som `@folkehelseinstituttet/designsystem/fhi-icon-{navn}` og brukes som `<fhi-icon-{navn}>`.

### Piler og navigasjon
`arrow-down` `arrow-down-left` `arrow-down-right` `arrow-left` `arrow-right` `arrow-right-left` `arrow-up` `arrow-up-down` `arrow-up-left` `arrow-up-right` `chevron-down` `chevron-left` `chevron-right` `chevron-up` `chevrons-down` `chevrons-left` `chevrons-right` `chevrons-up` `circle-arrow-down` `circle-arrow-left` `circle-arrow-right` `circle-arrow-up` `circle-chevron-down` `circle-chevron-left` `circle-chevron-right` `circle-chevron-up` `expand` `external-link`

### Status og varsler
`check` `circle-check` `circle-check-big` `circle-exclamation` `circle-info` `circle-minus` `circle-plus` `circle-question` `circle-x` `exclamation` `info` `octagon-alert` `question` `square-check` `square-check-big` `triangle-alert`

### Handling og redigering
`copy` `download` `filter` `grip-horizontal` `grip-vertical` `link` `link-2` `link-2-off` `lock` `lock-open` `log-in` `log-out` `minus` `paperclip` `pencil` `pin` `pin-off` `plus` `refresh` `rotate-left` `rotate-right` `search` `send` `share` `square-pen` `square-x` `trash` `upload` `x`

### Grafer og data
`chart-bar` `chart-bar-stacked` `chart-column` `chart-column-stacked` `chart-line` `chart-no-axes-combined` `chart-pie` `sheet`

### Kommunikasjon
`bell` `mail` `message` `phone` `printer`

### Objekter og figurer
`calendar` `calendar-clock` `clock` `circle` `ellipsis` `ellipsis-vertical` `eye` `eye-off` `file` `file-text` `folder` `gear` `grid-9-dots` `history` `home` `map-pin` `menu` `square` `user`

> `file-text` ble lagt til i v0.38.0. I v0.35.0–v0.37.0 finnes kun `file`.
> `home` ble lagt til i v0.51.0.
