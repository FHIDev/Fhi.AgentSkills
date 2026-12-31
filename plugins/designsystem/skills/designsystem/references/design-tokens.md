# Design Tokens

FHI Designsystem bruker CSS custom properties (design tokens) for farger, typografi, spacing og mer. Tokenene er tilgjengelige når `theme/default.css` er importert.

**Bruk alltid semantiske fargetokens** — aldri hardkodede fargeverdier. For avstander brukes designsystemets spacing-tokens, som er primitive.

Ikke overskriv globale theme-tokens; bruk dem som verdier i egen CSS. Da følger
egne elementer med når designsystemets farger og størrelser oppdateres.

## Innhold

- [Farger](#farger) — Roller, bruksområder, eksempler
- [Typografi](#typografi) — Font, vekter, typografi-tokens
- [Spacing](#spacing) — Spacing-skala
- [Border radius](#border-radius)
- [Border width](#border-width)
- [Motion / animasjon](#motion--animasjon)
- [Opacity](#opacity)

---

## Farger

### To-lags-modellen

Farge-systemet har to lag:

1. **Primitive tokens** — globale fargeskalaer navngitt etter farge (`--fhi-{palett}-{stopp}`). Disse definerer selve fargeverdiene.
2. **Semantiske tokens** — navngitt etter bruksområde (`--fhi-color-{rolle}-{bruk}-{tilstand}`). Disse peker på primitive tokens.

**Bruk alltid semantiske tokens i egen CSS.** Primitive tokens forklarer hvilke farger som ligger bak, men skal ikke brukes direkte — de kan endre mapping mellom versjoner.

### Primitive fargepaletter

Mønster: `--fhi-{palett}-{stopp}`

| Palett | Eksempel | Merknad |
|--------|----------|---------|
| `red` | `--fhi-red-500` | Brukes av `danger` |
| `blue` | `--fhi-blue-500` | Brukes av `accent` og `info` |
| `green` | `--fhi-green-500` | Brukes av `success` |
| `yellow` | `--fhi-yellow-500` | Brukes av `warning` |
| `orange` | `--fhi-orange-500` | Brukes av `warning` (noen stopp) |
| `greyblue` | `--fhi-greyblue-500` | Brukes av `neutral` |
| `greybeige` | `--fhi-greybeige-500` | Ingen semantisk mapping |
| `teal` | `--fhi-teal-500` | Ingen semantisk mapping |
| `purple` | `--fhi-purple-500` | Ingen semantisk mapping |

Stopp-skala: `010`, `050`, `100`, `150`, `200`–`900` (i trinn på 100). Lavere tall = lysere, høyere = mørkere. `black` og `white` finnes som enkelt-tokens (`--fhi-black`, `--fhi-white`).

### Semantisk → primitiv mapping

| Semantisk rolle | Primær primitiv palett |
|-----------------|----------------------|
| `neutral` | `greyblue` |
| `accent` | `blue` |
| `info` | `blue` |
| `success` | `green` |
| `warning` | `yellow` / `orange` |
| `danger` | `red` |

`greybeige`, `teal` og `purple` har ingen semantiske tokens i v0.52.2.

### Semantiske tokens — navnemønster

```
--fhi-color-{rolle}-{bruk}-{tilstand}
```

### Roller

| Rolle | Bruk |
|-------|------|
| `neutral` | Standard/nøytral |
| `accent` | Primær/fremhevet |
| `info` | Informasjon |
| `success` | Suksess/bekreftet |
| `warning` | Advarsel |
| `danger` | Fare/feil |

### Bruksområder

| Bruk | Typisk bruk | Eksempel |
|------|-------------|----------|
| `background-default` | Sidebakgrunn og store flater, lysest. Også mindre statiske flater som kort og tekstfelt | `--fhi-color-neutral-background-default` |
| `background-subtle` | Lett tonet bakgrunn | `--fhi-color-neutral-background-subtle` |
| `surface-default` | Elementer oppå bakgrunnen som fremmer handling eller oppmerksomhet (knapper, tagger, meldinger) | `--fhi-color-neutral-surface-default` |
| `surface-hover` | Flater ved hover | `--fhi-color-neutral-surface-hover` |
| `surface-active` | Flater ved aktiv/trykk | `--fhi-color-neutral-surface-active` |
| `border-subtle` | Svak border | `--fhi-color-neutral-border-subtle` |
| `border-default` | Standard border | `--fhi-color-neutral-border-default` |
| `border-strong` | Sterk border | `--fhi-color-neutral-border-strong` |
| `base-default` | Basisfarge (knapper, checkboxer) | `--fhi-color-accent-base-default` |
| `base-hover` | Basisfarge ved hover | `--fhi-color-accent-base-hover` |
| `base-active` | Basisfarge ved aktiv | `--fhi-color-accent-base-active` |
| `text-subtle` | Svakere/sekundær tekst | `--fhi-color-neutral-text-subtle` |
| `text-default` | Standard tekst | `--fhi-color-neutral-text-default` |
| `text-inverted` | Tekst med kontrast mot rollens `base`-farger | `--fhi-color-neutral-text-inverted` |

`text-inverted` er ikke alltid lys: `--fhi-color-warning-text-inverted` peker
på mørk `--fhi-orange-900` for bruk mot warning-rollens lyse base-farger.

### Kontrast og tilstander

Innen samme fargeskala er `text-subtle` ment for `background`-fargene og
`surface-default`, mens `text-default` kan brukes mot alle `background`- og
`surface`-fargene. Bruk rollens `text-inverted` mot dens `base`-farger.

`border-subtle` har ikke tilstrekkelig kontrast til å være eneste signal om en
avgrensning eller interaksjon. Støtt den med tekst/ikon, eller bruk
`border-default`/`border-strong`. Formidle alltid feil og status med mer enn
farge, for eksempel forklarende tekst og eventuelt ikon.

Token-navn beskriver tiltenkt bruk, men komponenter kan bruke et annet trinn
for en roligere overgang: et element uten bakgrunn kan bruke `surface-default`
ved hover, og en ikke-interaktiv `bordered`-komponent kan bruke `surface-active`
som kantfarge.

### Eksempler på bruk i egen CSS

```css
.my-element {
  /* Tekstfarger */
  color: var(--fhi-color-neutral-text-default);        /* Standard tekst */
  color: var(--fhi-color-neutral-text-subtle);          /* Sekundær tekst */
  color: var(--fhi-color-accent-text-default);          /* Fremhevet tekst */
  color: var(--fhi-color-danger-text-default);          /* Feiltekst */
  color: var(--fhi-color-success-text-default);         /* Suksesstekst */

  /* Bakgrunner */
  background-color: var(--fhi-color-neutral-background-default);  /* Sidebakgrunn */
  background-color: var(--fhi-color-accent-background-subtle);    /* Fremhevet seksjon */
  background-color: var(--fhi-color-danger-background-default);   /* Feilfelt */

  /* Borders */
  border: var(--fhi-dimension-border-width) solid var(--fhi-color-neutral-border-default);  /* Standard border */
  border: var(--fhi-dimension-border-width) solid var(--fhi-color-danger-border-default);   /* Feilborder */
}

/* Interaktive elementer */
.my-interactive {
  background-color: var(--fhi-color-accent-base-default);
}
.my-interactive:hover {
  background-color: var(--fhi-color-accent-base-hover);
}
.my-interactive:active {
  background-color: var(--fhi-color-accent-base-active);
}
```

---

## Typografi

### Font

Fonten Roboto Flex lastes automatisk med `theme/default.css`.

Upstreams typografiveiledning sier at fonten kun er ment for interne løsninger hos FHI.
Ved allment åpne løsninger: konsulter [FHIs visuelle profil for fonter](https://www.fhi.no/om/fhi/visuell-profil/innhold/fonter/).
Dette er et bruksråd fra designsystemets dokumentasjon, ikke en påstand om fontlisensen.

```css
font-family: var(--fhi-font-family-default);
/* → 'Roboto Flex', system-ui, sans-serif */
```

### Font-vekter

| Token | Verdi | Bruk |
|-------|-------|------|
| `--fhi-font-weight-light` | 300 | Lett |
| `--fhi-font-weight-regular` | 400 | Normal tekst |
| `--fhi-font-weight-medium` | 500 | Labels, overskrifter |
| `--fhi-font-weight-bold` | 600 | Titler, uthevet |

### Fontstørrelsesskala

Bruk typografikomponentene som hovedregel; tokens er et supplement når
komponentene ikke kan brukes. De primitive størrelsene bak tekststilene er:

| Token | Verdi |
|-------|-------|
| `--fhi-font-size-1` | 0.625rem |
| `--fhi-font-size-2` | 0.75rem |
| `--fhi-font-size-3` | 0.875rem |
| `--fhi-font-size-4` | 1rem |
| `--fhi-font-size-5` | 1.125rem |
| `--fhi-font-size-6` | 1.25rem |
| `--fhi-font-size-7` | 1.5rem |
| `--fhi-font-size-8` | 1.75rem |
| `--fhi-font-size-9` | 2rem |
| `--fhi-font-size-10` | 2.25rem |
| `--fhi-font-size-11` | 2.625rem |
| `--fhi-font-size-12` | 3rem |
| `--fhi-font-size-13` | 3.375rem |
| `--fhi-font-size-14` | 3.75rem |

### Typografi-tokens

Mønster: `--fhi-typography-{kategori}-{størrelse}-{egenskap}`

**Kategorier:**

| Kategori | Bruk | Font-weight |
|----------|------|-------------|
| `label` | Knappetekst, labels | 500 (medium) |
| `body` | Brødtekst | 400 (regular) |
| `headline` | Overskrifter | 500 (medium) |
| `title` | Titler | 600 (bold) |
| `display` | Store display-tekster | 400 (regular) |

**Størrelser:** `small`, `medium`, `large`

**Egenskaper:** `font-size`, `font-weight`, `line-height`, `letter-spacing`

### Eksempel: bruk typografi-tokens i egen CSS

Typografi-tokenene setter ikke fontfamilie. Tekst utenfor komponentene får
bare Roboto Flex når `font-family: var(--fhi-font-family-default)` er satt på
elementet eller arves fra en forelder. Komponentene setter i tillegg
`-webkit-font-smoothing: antialiased`.

```css
.my-label {
  font-family: var(--fhi-font-family-default);
  -webkit-font-smoothing: antialiased;
  font-size: var(--fhi-typography-label-medium-font-size);
  font-weight: var(--fhi-typography-label-medium-font-weight);
  line-height: var(--fhi-typography-label-medium-line-height);
  letter-spacing: var(--fhi-typography-label-medium-letter-spacing);
}

.my-heading {
  font-family: var(--fhi-font-family-default);
  -webkit-font-smoothing: antialiased;
  font-size: var(--fhi-typography-headline-large-font-size);
  font-weight: var(--fhi-typography-headline-large-font-weight);
  line-height: var(--fhi-typography-headline-large-line-height);
  letter-spacing: var(--fhi-typography-headline-large-letter-spacing);
}
```

**Tips:** For brødtekst og overskrifter, bruk heller komponentene `<fhi-body>` og `<fhi-headline>` i stedet for å sette typografi-tokens manuelt.

---

## Spacing

Konsistent spacing-skala for padding, margin og gap:

| Token | Verdi | Piksel |
|-------|-------|--------|
| `--fhi-spacing-0` | 0rem | 0px |
| `--fhi-spacing-050` | 0.25rem | 4px |
| `--fhi-spacing-100` | 0.5rem | 8px |
| `--fhi-spacing-150` | 0.75rem | 12px |
| `--fhi-spacing-200` | 1rem | 16px |
| `--fhi-spacing-250` | 1.25rem | 20px |
| `--fhi-spacing-300` | 1.5rem | 24px |
| `--fhi-spacing-400` | 2rem | 32px |
| `--fhi-spacing-500` | 2.5rem | 40px |
| `--fhi-spacing-600` | 3rem | 48px |
| `--fhi-spacing-800` | 4rem | 64px |
| `--fhi-spacing-1000` | 5rem | 80px |

```css
padding: var(--fhi-spacing-200);                      /* 1rem */
gap: var(--fhi-spacing-100);                           /* 0.5rem */
margin-bottom: var(--fhi-spacing-300);                 /* 1.5rem */
```

---

## Border radius

| Token | Verdi | Piksel |
|-------|-------|--------|
| `--fhi-border-radius-050` | 0.25rem | 4px |
| `--fhi-border-radius-100` | 0.5rem | 8px |
| `--fhi-border-radius-150` | 0.75rem | 12px |
| `--fhi-border-radius-200` | 1rem | 16px |
| `--fhi-border-radius-250` | 1.25rem | 20px |
| `--fhi-border-radius-300` | 1.5rem | 24px |
| `--fhi-border-radius-full` | 999rem | Pille/sirkel |

```css
border-radius: var(--fhi-border-radius-100);           /* Standard avrunding */
border-radius: var(--fhi-border-radius-full);          /* Pilleform */
```

---

## Border width

| Token | Verdi | Bruk |
|-------|-------|------|
| `--fhi-dimension-border-width` | 0.0625rem (1px) | Standard border |
| `--fhi-dimension-border-width-active` | 0.125rem (2px) | Aktiv tilstand |
| `--fhi-dimension-border-width-focus` | 0.25rem (4px) | Fokus-tilstand |

---

## Motion / animasjon

| Token | Verdi |
|-------|-------|
| `--fhi-motion-ease-default` | `cubic-bezier(0.4, 0, 0.2, 1)` |
| `--fhi-motion-duration-quick` | 150ms |
| `--fhi-motion-duration-medium` | 250ms |
| `--fhi-motion-duration-slow` | 350ms |

```css
transition: background-color var(--fhi-motion-duration-quick) var(--fhi-motion-ease-default);
```

---

## Opacity

| Token | Verdi | Bruk |
|-------|-------|------|
| `--fhi-opacity-disabled` | 60% | Deaktiverte elementer |

```css
opacity: var(--fhi-opacity-disabled);
```
