# fhi-text-input

Tekstfelt med label, hjelpetekst og feilstatus. Form-assosiert.

```typescript
import '@folkehelseinstituttet/designsystem/fhi-text-input';
```

## Innhold

- [Properties](#properties)
- [Events](#events)
- [Slots (fra v0.35.0)](#slots-fra-v0350)
- [Eksempler](#eksempler)

---

## Properties

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `label` | `label` | `string \| undefined` | `undefined` | Label over feltet (anbefalt for tilgjengelighet) |
| `value` | `value` | `string` | `''` | Feltets verdi |
| `name` | `name` | `string` | `''` | Form-nøkkel for FormData |
| `placeholder` | `placeholder` | `string \| undefined` | `undefined` | Plassholdertekst |
| `message` | `message` | `string \| undefined` | `undefined` | Melding under feltet (f.eks. feilmelding) |
| `helpText` | `help-text` | `string \| undefined` | `undefined` | Hjelpetekst mellom label og felt |
| `status` | `status` | `'error' \| undefined` | `undefined` | Feilstatus — farger label, border og melding rødt |
| `readonly` | `readonly` | `boolean` | `false` | Skrivebeskyttet (sendes med i FormData) |
| `disabled` | `disabled` | `boolean` | `false` | Deaktivert (ekskluderes fra FormData) |

Komponenten har ingen `type`-attributt: det indre feltet er alltid et vanlig
tekstfelt. `type="password"` på `fhi-text-input` har ingen effekt, og
passordet vises i klartekst. `type="email"` og `type="number"` gir heller
ikke nettleserens tastatur eller kontroll av format og tall. `required`,
`maxlength`, `pattern`, `autocomplete` og `inputmode` videreføres ikke til
det indre feltet. `status="error"` viser feil visuelt, men validerer ikke
innholdet og blokkerer ikke innsending; se
[Validering](../form-usage.md#validering).

Bruk native `<input>` med `<label for>` og design tokens til passord, og
ellers når en bestemt `type` eller et native attributt trengs. E-post og
telefonnummer som vanlig tekst passer i `fhi-text-input`.

## Events

| Event | Beskrivelse |
|-------|-------------|
| `input` | Utløses ved brukerens redigering (tasting, innliming, sletting) |
| `change` | Utløses når feltet mister fokus etter verdiendring |

Programmatisk `element.value = '…'` oppdaterer visning og FormData, men sender
ikke `input` eller `change`. Form reset leser det gjeldende `value`-attributtet,
ellers tom streng; en verdi satt bare via JavaScript-propertyen blir ikke
reset-verdien.

> Fokusrelaterte hendelser håndteres som native DOM-events og kan variere mellom rammeverk. I Blazor: bruk `@onfocusin`/`@onfocusout`.

## Slots (fra v0.35.0)

| Slot | Beskrivelse |
|------|-------------|
| `start` | Ikon på venstre side i inputfeltet |
| `end` | Ikon på høyre side i inputfeltet |

**Begrensninger og runtime-atferd:**

- Slottene aksepterer **kun FHI-ikoner** (`fhi-icon-*`). Komponenten sjekker første assigned node i slotten og krever en tag som starter med `fhi-icon`. Ugyldig innhold gir `console.error` ved runtime. Slottene er deklarert i `custom-elements.json`/`web-types.json` fra v0.50.0; i eldre versjoner mangler de der (bekreftet i v0.35.0 og v0.49.0).
- Ikonet får automatisk `size="1.5rem"` satt som attributt; egne `size`-verdier overstyres.
- Input får `padding-{left|right}: var(--fhi-spacing-500)` for å gi plass til ikonet.
- Slottene er **visuelle, ikke interaktive**: slot-elementene har `pointer-events: none`. Ikon kan ikke være en klikkbar handling i denne implementasjonen.
- Ikon-fargen følger input-tilstanden automatisk for `start`-slotten:
  - Standard: `--fhi-color-neutral-text-subtle`
  - Hover: `--fhi-color-accent-text-subtle`
  - Focus/active: `--fhi-color-accent-text-default`
  - Error (`status="error"`): `--fhi-color-danger-text-subtle`
- `end`-slotten har konstant `--fhi-color-neutral-text-subtle` og endrer seg **ikke** med hover, focus eller error-status. Hvis du trenger statusfarge på et høyre-ikon, må du style det selv via tokens — komponenten gir det ikke automatisk.
- Fjernes ikonet fra et felt som har hatt ikon, slik at slotten blir tom, kaster komponenten `TypeError` i slot-håndteringen og beholder innrykket. Unngå å fjerne ikonet dynamisk. Bekreftet i Chrome i v0.52.2.

**Retningslinjer fra docs:**

- Venstre (`start`): visuell kontekst om hva feltet ber om (mail, lock, user).
- Høyre (`end`): docs tiltenker ikon knyttet til en handling (nullstille feltet, vise og skjule passord) eller en valideringsindikasjon. Slotten er likevel ikke klikkbar (se over): legg en handling i en egen knapp utenfor feltet. `end` får heller ikke automatisk error-farge — ikke bruk slotten alene som valideringsindikator; bruk `status="error"` + `message` for det.
- Hvert ikon legger til kognitiv last — bruk kun når det gir reell verdi.

```html
<!-- Ikon på venstre -->
<fhi-text-input label="Brukernavn" name="username">
  <fhi-icon-user slot="start"></fhi-icon-user>
</fhi-text-input>

<!-- Ikon på høyre -->
<fhi-text-input label="Søk" name="q">
  <fhi-icon-search slot="end"></fhi-icon-search>
</fhi-text-input>
```

> Husk å importere ikon-komponentene: `import '@folkehelseinstituttet/designsystem/fhi-icon-user';` og `import '@folkehelseinstituttet/designsystem/fhi-icon-search';`

## Eksempler

```html
<fhi-text-input
  label="E-postadresse"
  name="email"
  placeholder="navn@example.com"
  help-text="Vi deler aldri e-posten din">
</fhi-text-input>

<!-- Feilvisning -->
<fhi-text-input
  label="Brukernavn"
  name="username"
  status="error"
  message="Brukernavnet er allerede i bruk">
</fhi-text-input>

<!-- Skrivebeskyttet -->
<fhi-text-input
  label="Kontonummer"
  value="NO12 3456 7890"
  readonly>
</fhi-text-input>

<script>
  const input = document.querySelector('fhi-text-input');
  input.addEventListener('input', e => console.log(e.target.value));
</script>
```

```html
<!-- Passordfelt: native input. CSS-en under gir samme utseende i hviletilstand som fhi-text-input -->
<div class="felt">
  <label for="passord">Passord</label>
  <input id="passord" name="password" type="password" autocomplete="current-password">
</div>
```

```css
.felt {
  display: flex;
  flex-direction: column;
  font-family: var(--fhi-font-family-default);
  -webkit-font-smoothing: antialiased;
}
.felt label {
  padding-bottom: var(--fhi-spacing-050);
  color: var(--fhi-color-neutral-text-default);
  font-size: var(--fhi-typography-label-small-font-size);
  font-weight: var(--fhi-typography-label-small-font-weight);
  line-height: var(--fhi-typography-label-small-line-height);
  letter-spacing: var(--fhi-typography-label-small-letter-spacing);
}
.felt input {
  box-sizing: border-box;
  height: var(--fhi-spacing-500);
  padding: 0 var(--fhi-spacing-150);
  border: var(--fhi-dimension-border-width) solid var(--fhi-color-neutral-border-default);
  border-radius: var(--fhi-border-radius-050);
  background-color: var(--fhi-color-neutral-background-default);
  color: var(--fhi-color-neutral-text-default);
  font-family: inherit;
  font-size: var(--fhi-typography-body-medium-font-size);
  font-weight: var(--fhi-typography-body-medium-font-weight);
  line-height: var(--fhi-typography-body-medium-line-height);
  letter-spacing: var(--fhi-typography-body-medium-letter-spacing);
}
```

Dette er egen CSS med designsystemets tokens, ikke en FHI-komponent. Hover-,
fokus- og feilfarger må legges til selv.
