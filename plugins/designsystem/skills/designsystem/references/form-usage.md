# Bruk i HTML forms

Alle form-komponenter (fhi-button, fhi-text-input, fhi-date-input, fhi-checkbox, fhi-radio, fhi-select fra v0.41.0, fhi-text-area fra v0.45.0) deltar automatisk i native HTML `<form>` via ElementInternals API.

## FormData

```typescript
import '@folkehelseinstituttet/designsystem/fhi-text-input';
import '@folkehelseinstituttet/designsystem/fhi-date-input';
import '@folkehelseinstituttet/designsystem/fhi-checkbox';
import '@folkehelseinstituttet/designsystem/fhi-radio';
import '@folkehelseinstituttet/designsystem/fhi-select';
import '@folkehelseinstituttet/designsystem/fhi-select-item';
import '@folkehelseinstituttet/designsystem/fhi-button';
```

```html
<form id="myForm">
  <fhi-text-input label="Navn" name="name" value="Ola Nordmann"></fhi-text-input>
  <fhi-checkbox label="Aktiv" name="active" value="yes" checked></fhi-checkbox>
  <fhi-radio name="role" value="admin" label="Admin" checked></fhi-radio>
  <fhi-radio name="role" value="user" label="Bruker"></fhi-radio>
  <fhi-select label="Fylke" name="county">
    <fhi-select-item value="03" selected>Oslo</fhi-select-item>
    <fhi-select-item value="50">Trøndelag</fhi-select-item>
  </fhi-select>
  <fhi-button type="submit">Send inn</fhi-button>
</form>

<script>
  document.getElementById('myForm').addEventListener('submit', e => {
    e.preventDefault();
    const data = new FormData(e.target);
    console.log(Object.fromEntries(data));
    // { name: "Ola Nordmann", active: "yes", role: "admin", county: "03" }
  });
</script>
```

## Form reset

`<fhi-button type="reset">` utløser komponentenes reset-callbacker. Noen av dem
gjenoppretter ikke alltid opprinnelig tilstand:

- `fhi-checkbox` gjenoppretter `checked`-attributtet fra v0.47.1. I v0.47.0 og
  eldre setter reset alltid `checked=false`, også når boksen var
  forhåndsavkrysset.
- `fhi-radio` gjenoppretter gruppens forhåndsvalg når et alternativ hadde
  `checked`-attributtet. Uten forhåndsvalg avvelges gruppen fra v0.47.1; i
  v0.47.0 og eldre beholdes brukerens valg etter reset, også i FormData.
- `fhi-text-area` leser gjeldende `value`-attributt ved reset, eller bruker tom
  streng når attributtet mangler. En verdi satt bare via JavaScript-propertyen
  blir dermed ikke reset-verdien.
- `fhi-select` tilbakestiller til opprinnelig valgt alternativ (eller `''`).

Checkbox- og radio-avvikene i v0.47.0 og eldre er bekreftet i publiserte
pakker fra v0.41.2 til v0.43.5 og i v0.47.0; de ble rettet i v0.47.1.

## Programmatisk Select-verdi

Fra v0.50.0 oppdaterer en programmatisk endring av `fhi-select.value` også
FormData. I v0.49.0 og eldre kan den synlige verdien endres uten at FormData
oppdateres. For eksempel kan feltet vise `b` mens skjemaet fortsatt sender
`a`. Dette er bekreftet i v0.43.5 og v0.47.1–v0.49.0. Kontroller innsendt
verdi i slike forløp i disse versjonene. Se [Select](components/fhi-select.md)
for forskjellen mellom feltets `value` og endringer på alternativene.

## Programmatisk Checkbox-verdi

Programmatisk `fhi-checkbox.checked` endrer visningen uten å oppdatere
FormData. Se [Checkbox](components/fhi-checkbox.md#programmatisk-checked-og-formdata).

## Feilstatus

Fra v0.47.3 setter `status="error"` `aria-invalid="true"` på det indre feltet i
`fhi-text-input`, `fhi-text-area`, `fhi-date-input`, `fhi-select`,
`fhi-checkbox` og `fhi-radio`. I eldre versjoner er feilstatusen bare visuell.

## Disabled

Deaktiverte felt ekskluderes automatisk fra FormData.

## Enter-submit

Trykk Enter i `fhi-text-input` eller `fhi-date-input` sender automatisk inn skjemaet.

I `fhi-text-area` gir Enter linjeskift.

## Programmatisk Text Area-verdi

Programmatisk `fhi-text-area.value` oppdaterer FormData uten å sende
`input`/`change`; `readonly` beholdes i FormData. Se
[Text Area](components/fhi-text-area.md) for verdi- og event-atferd.
