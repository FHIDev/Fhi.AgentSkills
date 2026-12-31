# Bruk i HTML forms

Alle form-komponenter (fhi-button, fhi-text-input, fhi-date-input, fhi-checkbox, fhi-radio, fhi-select fra v0.41.0, fhi-text-area fra v0.45.0) deltar automatisk i native HTML `<form>` via ElementInternals API.

## Innhold

- [FormData](#formdata)
- [Form reset](#form-reset)
- [Programmatisk Select-verdi](#programmatisk-select-verdi)
- [Programmatisk Checkbox-verdi](#programmatisk-checkbox-verdi)
- [Feilstatus](#feilstatus)
- [Validering](#validering)
- [Tilgjengelig navn](#tilgjengelig-navn)
- [Disabled](#disabled)
- [Enter-submit](#enter-submit)
- [Programmatisk Text Area-verdi](#programmatisk-text-area-verdi)

---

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

En `fhi-button` uten `type` sender inn skjemaet. Sett `type="button"` på andre
knapper i skjemaet; se [Button](components/fhi-button.md#klikk-og-skjema).

## Form reset

`<fhi-button type="reset">` utløser komponentenes reset-callbacker. Noen av dem
gjenoppretter ikke alltid opprinnelig tilstand:

- `fhi-checkbox` gjenoppretter `checked`-attributtet fra v0.47.1. I v0.47.0 og
  eldre setter reset alltid `checked=false`, også når boksen var
  forhåndsavkrysset.
- `fhi-radio` gjenoppretter gruppens forhåndsvalg når et alternativ hadde
  `checked`-attributtet. Uten forhåndsvalg avvelges gruppen fra v0.47.1; i
  v0.47.0 og eldre beholdes brukerens valg etter reset, også i FormData.
- `fhi-text-input`, `fhi-text-area` og `fhi-date-input` leser gjeldende
  `value`-attributt ved reset, eller bruker tom streng når attributtet mangler. En verdi satt bare via JavaScript-propertyen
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
Verdien kontrolleres ikke mot alternativene; se Kjente begrensninger i
[Select](components/fhi-select.md).

## Programmatisk Checkbox-verdi

Programmatisk `fhi-checkbox.checked` og `value` endrer ikke FormData etter at
elementet er koblet til, og `name` må være et HTML-attributt. Se
[Checkbox](components/fhi-checkbox.md#programmatisk-checked-og-formdata).

## Feilstatus

Fra v0.47.3 setter `status="error"` `aria-invalid="true"` på det indre feltet i
`fhi-text-input`, `fhi-text-area`, `fhi-date-input`, `fhi-select`,
`fhi-checkbox` og `fhi-radio`. I eldre versjoner er feilstatusen bare visuell.

## Validering

FHI-feltene validerer ikke selv. `required`, `pattern` og lignende på en
FHI-komponent har ingen effekt, og et FHI-felt gjør aldri skjemaet ugyldig:
med bare FHI-felt er `form.checkValidity()` `true`, og skjemaet sendes også
med tomme felt og med `status="error"`. Native felt i samme skjema valideres
som vanlig, og et tomt native `required`-felt stopper innsending fra
`fhi-button`. Bekreftet i v0.52.2.

Valider FHI-feltene i egen kode, og vis resultatet med `status="error"` og
en forklarende melding. Farge alene er ikke nok. Felt med `message` viser
meldingen under feltet. `fhi-checkbox` og `fhi-radio` har ikke `message`:
vis meldingen selv etter valgene.

## Tilgjengelig navn

Gi skjemafelt navn med `label`. Labelen rendres som `<label for>` koblet til
det indre feltet.

`aria-label` og `aria-labelledby` på vertselementet når ikke det indre
feltet i v0.52.2: uten `label` står feltet som får fokus, uten navn.
Bekreftet i Chromes tilgjengelighetstre med `aria-label` på alle seks
feltkomponentene, og med `aria-labelledby` på `fhi-text-input`, `fhi-select`
og `fhi-checkbox`. Ikke prøvd med skjermleser eller i andre nettlesere.

Upstream-docs anbefaler `aria-label` eller `aria-labelledby` for felt uten
synlig label, f.eks. i tabeller. Bruk `label` når det er mulig. Må labelen
utelates, kontroller feltets navn i løsningens målnettlesere og hjelpemidler.

`fhi-chip` og `fhi-segmented-control` setter rollen på vertselementet. Der
virker `aria-label`.

## Disabled

Deaktiverte felt ekskluderes automatisk fra FormData.

## Enter-submit

Trykk Enter i `fhi-text-input` eller `fhi-date-input` sender automatisk inn skjemaet.

I `fhi-text-area` gir Enter linjeskift.

## Programmatisk Text Area-verdi

Programmatisk `fhi-text-area.value` oppdaterer FormData uten å sende
`input`/`change`; `readonly` beholdes i FormData. Se
[Text Area](components/fhi-text-area.md) for verdi- og event-atferd.
Det samme gjelder `fhi-text-input` og `fhi-date-input`.
