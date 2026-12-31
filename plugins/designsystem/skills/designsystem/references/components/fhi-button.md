# fhi-button

Knapp med farger, varianter og størrelser. Form-assosiert — default `type="submit"`.

```typescript
import '@folkehelseinstituttet/designsystem/fhi-button';
```

## Innhold

- [Properties](#properties)
- [Events](#events)
- [Klikk og skjema](#klikk-og-skjema)
- [Bruk](#bruk)
- [Knapp med kun ikon](#knapp-med-kun-ikon)
- [Slot](#slot)
- [Eksempler](#eksempler)

---

## Properties

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `color` | `color` | `'accent' \| 'neutral' \| 'danger'` | `'accent'` | Fargepalett |
| `variant` | `variant` | `'strong' \| 'subtle' \| 'outlined' \| 'text'` | `'strong'` | Visuell stil |
| `size` | `size` | `'large' \| 'medium' \| 'small'` | `'medium'` | Størrelse |
| `disabled` | `disabled` | `boolean` | `false` | Deaktiverer knappen |
| `iconOnly` | `icon-only` | `boolean` | `false` | **Deprecated siden v0.31.0** — Knappen detekterer automatisk om den kun inneholder et ikon. Vil fjernes i en fremtidig versjon. I v0.22–v0.30 var attributtet støttet (ikke deprecated) — se `versions/`. |
| `type` | `type` | `'button' \| 'submit' \| 'reset'` | `'submit'` | HTML button-type; styrer form-oppførsel |

## Events

| Event | Beskrivelse |
|-------|-------------|
| `click` | Utløses ved klikk, tastatur (Enter/Space) og `click()` fra kode |

## Klikk og skjema

Inne i et `<form>` sender en `fhi-button` uten `type` inn skjemaet, siden
default er `type="submit"`. Det gjelder museklikk, Enter, mellomrom og
`click()` fra kode. Sett `type="button"` på knapper som åpner hjelp eller en
dialog, avbryter eller gjør noe annet enn å sende inn. Det gjelder også
knapper i `fhi-tooltip` og `fhi-modal-dialog` som ligger inne i skjemaet.

`preventDefault()` i en `click`-lytter stopper ikke innsendingen:
`click`-hendelsen fra `fhi-button` kan ikke avbrytes. Stopp innsendingen i
skjemaets `submit`-lytter.

Bekreftet i Chrome i v0.52.2.

## Bruk

- `variant` styrer vekten: `strong` for hovedhandlingen, `outlined` for
  sekundære handlinger, `subtle` for sekundære handlinger som trenger mer
  vekt enn `outlined`, og `text` for laveste prioritet.
- `color`: `accent` står mest ut og passer for bekreftende handlinger i en
  flyt, `neutral` for handlinger som ikke trenger mye oppmerksomhet, og
  `danger` for destruktive handlinger. I løsninger med mange handlinger:
  start med `neutral`, og løft til `accent` ved behov.
- Sikt mot høyst én synlig `strong`-knapp om gangen. En side trenger ikke
  alltid en `strong`-knapp.
- Knapper i samme gruppe bør ha samme størrelse og farge. Unntaket for
  farge er en handling som ikke kan angres, som «Slett».
- Ikon står normalt foran teksten. Sett det etter teksten når handlingen
  peker fremover eller nedover, som «Neste» eller en nedtrekksmeny.
- Upstream unngår `disabled`, fordi brukeren ikke får vite hvorfor knappen
  ikke virker. Én mulig strategi i skjema er å la knappen være aktiv og
  vise feilmeldinger som hjelper brukeren videre.
- Knappeteksten sier kort hva som skjer: «Slett» og «Avbryt», ikke «Ja»,
  «Nei» eller «Klikk her».

## Knapp med kun ikon

Bruk synlig tekst når det er plass. Knapp med bare ikon passer når ikonet
er godt kjent uten forklaring.

En ikonknapp må ha et tilgjengelig navn. Ikonets `<svg>` er `aria-hidden`,
så knappen har ikke noe navn av seg selv. Sett `role="img"` og `aria-label`
på ikonet. Da får den indre `<button>` navnet, og knappen oppdages fortsatt
som ikonknapp.

Upstreams eksempel setter `aria-label` på `<fhi-button>`. I v0.52.2 blir
attributtet stående på vertselementet, og den indre `<button>`, som får
fokus, står uten navn. Det samme gjelder `title` på `<fhi-button>` og
`fhi-tooltip` rundt knappen. Bekreftet i Chromes tilgjengelighetstre i
v0.52.2. Ikke prøvd med skjermleser eller i andre nettlesere: kontroller
navnet i løsningens egne målnettlesere.

## Slot

Default slot — tekst, ikon, eller tekst + ikon. Ikoner auto-dimensjoneres.

### Nødvendige importer for eksemplene

```typescript
// Ikoner brukt i eksemplene under:
import '@folkehelseinstituttet/designsystem/fhi-icon-plus';
import '@folkehelseinstituttet/designsystem/fhi-icon-search';
```

## Eksempler

```html
<fhi-button>Lagre</fhi-button>
<fhi-button color="neutral" variant="outlined" size="large">Avbryt</fhi-button>
<fhi-button color="danger" variant="subtle">Slett</fhi-button>
<fhi-button variant="text">Les mer</fhi-button>

<!-- Med ikon -->
<fhi-button><fhi-icon-plus></fhi-icon-plus> Legg til</fhi-button>

<!-- Kun ikon (icon-only oppdages automatisk). Navnet settes på ikonet, se «Knapp med kun ikon» -->
<fhi-button variant="subtle" color="neutral">
  <fhi-icon-search role="img" aria-label="Søk"></fhi-icon-search>
</fhi-button>

<!-- Deprecated i v0.31+ (ikke bruk): -->
<fhi-button icon-only variant="subtle" color="neutral">
  <fhi-icon-search></fhi-icon-search>
</fhi-button>

<!-- Form-knapper -->
<form>
  <fhi-button type="submit">Send inn</fhi-button>
  <fhi-button type="reset" variant="text">Nullstill</fhi-button>
  <fhi-button type="button">Egendefinert</fhi-button>
</form>
```
