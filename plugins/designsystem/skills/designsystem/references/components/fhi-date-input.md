# fhi-date-input

Datofelt med kalendervelger. Verdier i `YYYY-MM-DD`-format. Form-assosiert.

```typescript
import '@folkehelseinstituttet/designsystem/fhi-date-input';
```

## Properties

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `label` | `label` | `string \| undefined` | `undefined` | Label over feltet |
| `value` | `value` | `string` | `''` | Dato i `YYYY-MM-DD`-format |
| `name` | `name` | `string \| undefined` | `''` | Form-nøkkel |
| `min` | `min` | `string \| undefined` | `undefined` | Tidligste dato i datovelgeren (`YYYY-MM-DD`) |
| `max` | `max` | `string \| undefined` | `undefined` | Seneste dato i datovelgeren (`YYYY-MM-DD`) |
| `message` | `message` | `string \| undefined` | `undefined` | Melding under feltet |
| `helpText` | `help-text` | `string \| undefined` | `undefined` | Hjelpetekst |
| `status` | `status` | `'error' \| undefined` | `undefined` | Feilstatus |
| `readonly` | `readonly` | `boolean` | `false` | Skrivebeskyttet |
| `disabled` | `disabled` | `boolean` | `false` | Deaktivert |

`min` og `max` settes på det indre datofeltet og styrer datovelgeren. De
hindrer ikke at en dato utenfor grensene skrives inn med tastaturet eller
settes fra kode: verdien blir stående og sendes med skjemaet. En verdi satt
fra kode kontrolleres heller ikke mot datoformatet: en ugyldig streng sendes
med skjemaet mens feltet vises tomt. Valider dato og område i egen kode; se
[Validering](../form-usage.md#validering). Bekreftet i Chrome i v0.52.2.

## Events

| Event | Beskrivelse |
|-------|-------------|
| `input` | Utløses når datoen endres |
| `change` | Utløses ved verdiendring |

Programmatisk `element.value = '…'` oppdaterer FormData, og visningen når
verdien er en gyldig dato, men sender ikke `input` eller `change`. Form
reset leser det gjeldende `value`-attributtet,
ellers tom streng; en verdi satt bare via JavaScript-propertyen blir ikke
reset-verdien.

> Fokusrelaterte hendelser håndteres som native DOM-events og kan variere mellom rammeverk. I Blazor: bruk `@onfocusin`/`@onfocusout`.

## Nettleser- og OS-variasjon

Komponenten bygger på native `<input type="date">`. Atferd og utseende — inkludert kalendervelgerens design og tastaturnavigasjon — varierer mellom nettlesere og operativsystemer.

## Eksempler

```html
<fhi-date-input
  label="Fødselsdato"
  name="dob"
  min="1900-01-01"
  max="2025-12-31">
</fhi-date-input>

<!-- Med feil -->
<fhi-date-input
  label="Startdato"
  name="startDate"
  status="error"
  message="Startdato kan ikke være i fortiden">
</fhi-date-input>

<script>
  document.querySelector('fhi-date-input')
    .addEventListener('change', e => console.log(e.target.value)); // "2024-06-15"
</script>
```
