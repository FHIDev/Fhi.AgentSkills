# fhi-radio

Radioknapp. Grupper radioer ved å gi dem samme `name`-attributt. Form-assosiert.

**Merk:** Det finnes ingen `fhi-radio-group`-komponent. Radioer med samme `name` håndterer automatisk gjensidig ekskludering og piltast-navigasjon. Sett `name` som HTML-attributt før radioene kobles til dokumentet: piltast-navigasjonen settes bare opp for radioer som har `name` ved tilkobling.

```typescript
import '@folkehelseinstituttet/designsystem/fhi-radio';
```

## Properties

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `label` | `label` | `string \| undefined` | `undefined` | Label ved siden av knappen |
| `name` | `name` | `string \| undefined` | `undefined` | Gruppenøkkel — radioer med samme name er en gruppe |
| `value` | `value` | `string` | `'on'` | Verdi sendt når valgt |
| `checked` | `checked` | `boolean` | `false` | Valgt tilstand |
| `status` | `status` | `'error' \| undefined` | `undefined` | Feilstatus |
| `disabled` | `disabled` | `boolean` | `false` | Deaktivert |
| `helpText` | `help-text` | `string \| undefined` | `undefined` | Hjelpetekst under label (fra v0.44.0) |

Når du bruker ikke-tom `help-text`, må du også sette `label`. Uten label logger
komponenten `console.error`, men viser fortsatt hjelpeteksten.

## Events

| Event | Beskrivelse |
|-------|-------------|
| `change` | Utløses når brukeren velger denne radioen med klikk eller mellomrom |
| `input` | Utløses når brukeren velger denne radioen med klikk eller mellomrom |

Bytter brukeren valg med piltastene i en gruppe med felles `name`, sendes
verken `change` eller `input`. `checked` og FormData oppdateres likevel. Kode
som bare lytter på `change`, får da ikke med seg valget. Bekreftet med
tastetrykk i Chromium i v0.47.1 og v0.52.2.

`input` sendes før `checked` er oppdatert; les tilstanden i `change`. I
`change`-lytteren kan `new FormData(form)` inneholde både forrige og nytt
valg for gruppen, fordi den forrige radioen tømmer sin skjemaverdi først i
neste oppdatering. Les `event.target.value`, eller vent på radioenes
`updateComplete` før skjemaet leses. Bekreftet i Chrome i v0.52.2.

**Deaktiverte alternativer:** Piltastene hopper ikke over en `disabled`
radio. Fra radioen foran flytter piltasten valget til den deaktiverte:
gruppen står da uten innsendt verdi, fokus blir stående, og neste piltast
gjør det samme. Unngå `disabled` på enkeltalternativer i en gruppe med
felles `name`, eller bruk native `<input type="radio">`. Bekreftet i Chrome
i v0.52.2.

## Form reset

Har gruppen et forhåndsvalgt alternativ via `checked`-attributtet,
gjenopprettes dette ved form-reset. Har flere radioer attributtet, vinner den
siste i gruppen.

Fra v0.47.1 avvelges hele gruppen ved reset når ingen radio har
`checked`-attributtet. Et valg satt bare via JavaScript-propertyen blir
dermed ikke reset-verdien.

I v0.47.0 og eldre beholdes brukerens valg etter reset, også i FormData, når
ingen radio har attributtet. Reset tømmer dermed ikke en gruppe som
opprinnelig var uten valg. Dette er bekreftet i prøvde versjoner fra v0.41.2
til v0.43.5 og i v0.47.0.

## Eksempler

```html
<fhi-radio label="Ta med vedlegg" name="attachments" value="yes"
  help-text="Legger ved underlagsfilene i eksporten."></fhi-radio>

<!-- Radiogruppe: samme name = gjensidig ekskluderende -->
<fhi-radio name="size" value="small" label="Liten"></fhi-radio>
<fhi-radio name="size" value="medium" label="Medium" checked></fhi-radio>
<fhi-radio name="size" value="large" label="Stor"></fhi-radio>

<script>
  document.querySelectorAll('fhi-radio[name="size"]').forEach(radio => {
    radio.addEventListener('change', e => {
      if (e.target.checked) console.log('Valgt:', e.target.value);
    });
  });
</script>
```
