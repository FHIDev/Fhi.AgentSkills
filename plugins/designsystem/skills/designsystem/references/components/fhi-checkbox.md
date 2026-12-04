# fhi-checkbox

Avkrysningsboks. Form-assosiert — sender `name=value` når avkrysset, ingenting når ikke avkrysset.

```typescript
import '@folkehelseinstituttet/designsystem/fhi-checkbox';
```

## Properties

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `label` | `label` | `string \| undefined` | `undefined` | Label ved siden av boksen |
| `name` | `name` | `string \| undefined` | `undefined` | Form-nøkkel |
| `value` | `value` | `string` | `'on'` | Verdi sendt når avkrysset |
| `checked` | `checked` | `boolean` | `false` | Avkrysset tilstand |
| `status` | `status` | `'error' \| undefined` | `undefined` | Feilstatus |
| `disabled` | `disabled` | `boolean` | `false` | Deaktivert |
| `helpText` | `help-text` | `string \| undefined` | `undefined` | Hjelpetekst under label (fra v0.44.0) |

Når du bruker ikke-tom `help-text`, må du også sette `label`. Uten label logger
komponenten `console.error`, men viser fortsatt hjelpeteksten.

## Events

| Event | Beskrivelse |
|-------|-------------|
| `change` | Utløses når tilstand endres |
| `input` | Utløses når tilstand endres |

## Form reset

Fra v0.47.1 gjenoppretter reset avkrysningen fra `checked`-attributtet:
boksen blir avkrysset hvis attributtet finnes, ellers ikke. En avkrysning satt
bare via JavaScript-propertyen blir dermed ikke reset-verdien.

I v0.47.0 og eldre setter reset alltid `checked=false`, også når boksen
opprinnelig hadde `checked`-attributtet. Den opprinnelige avkrysningen
gjenopprettes ikke. Dette er bekreftet i v0.41.2, v0.43.5 og v0.47.0.

## Programmatisk `checked` og FormData

Å sette `checked` fra kode endrer visningen, men ikke FormData:

```html
<form id="skjema">
  <fhi-checkbox id="vilkar" label="Godta vilkårene" name="terms" value="accepted"></fhi-checkbox>
</form>

<script>
  const boks = document.getElementById('vilkar');
  boks.checked = true;
  // Boksen vises avkrysset, men new FormData(skjema) har ikke 'terms'.
</script>
```

Det gjelder også motsatt vei: krysser brukeren av og koden deretter setter
`checked = false`, vises boksen tom mens FormData fortsatt har verdien.
`checked`-attributtet ved innlasting, brukerens egne klikk og form reset gir
riktig FormData. Bekreftet i v0.47.1 og v0.52.2. `fhi-radio` oppdaterer
FormData ved programmatisk `checked`.

## Eksempler

```html
<fhi-checkbox label="Ta med vedlegg" name="attachments" value="yes"
  help-text="Legger ved underlagsfilene i eksporten."></fhi-checkbox>

<fhi-checkbox label="Godta vilkårene" name="terms" value="accepted"></fhi-checkbox>

<fhi-checkbox label="Nyhetsbrev" name="newsletter" checked></fhi-checkbox>

<fhi-checkbox label="Påkrevd felt" name="required" status="error"></fhi-checkbox>

<script>
  document.querySelector('fhi-checkbox')
    .addEventListener('change', e => console.log(e.target.checked));
</script>
```
