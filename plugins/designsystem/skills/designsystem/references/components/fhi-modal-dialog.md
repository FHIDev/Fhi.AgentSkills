# fhi-modal-dialog

Modal dialog med fokus-fangst, bakgrunnsklikk-lukking og Escape-lukking.

**Påkrevd:** Både `heading` og `close-button-label` MÅ settes (tilgjengelighet).

```typescript
import '@folkehelseinstituttet/designsystem/fhi-modal-dialog';
```

## Innhold

- [Properties](#properties)
- [Egendefinert bredde (fra v0.42.2)](#egendefinert-bredde-fra-v0422)
- [Metoder](#metoder)
- [Events](#events)
- [Slots](#slots)
- [Bruk](#bruk)
- [Eksempler](#eksempler)
- [Kjente problemer](#kjente-problemer)

---

## Properties

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `open` | `open` | `boolean` | `false` | Synlighet |
| `heading` | `heading` | `string` | `undefined` | **Påkrevd.** Dialogtittel. Rendres som `<h1>`; bruk `level="2"` og nedover for overskrifter i `body`. |
| `closeButtonLabel` | `close-button-label` | `string` | `undefined` | **Påkrevd.** Tekst på lukkeknappen: vises foran X-ikonet og er knappens tilgjengelige navn. «Lukk» passer i de fleste tilfeller. |
| `size` | `size` | `'small' \| 'medium'` | `'medium'` | Maks bredde: `small` = 28rem, `medium` = 40rem |

Mangler en av de påkrevde ved første rendering, eller tømmes
`close-button-label` senere, kaster komponenten `TypeError` i
oppdateringssyklusen. Feilen vises i konsollen; dialogen rendres og kan
fortsatt åpnes. Fra v0.50.0 gjelder det også når `heading` tømmes senere.
I v0.49.0 og eldre er defaulten `''` for begge.

## Egendefinert bredde (fra v0.42.2)

Sett `--fhi-modal-dialog-width` på vertselementet for å overstyre bredden fra
`size`, for eksempel med en prosjektspesifikk bredde beregnet fra spacing:

```css
fhi-modal-dialog {
  --fhi-modal-dialog-width: calc(8 * var(--fhi-spacing-800));
}
```

Dette gir 32rem med gjeldende tokens. Det er verifisert atferd i publisert
CSS, ikke en dokumentert stabil stylingkontrakt. Variabelen er ikke et
globalt theme-token og er ikke beskrevet i manifestets `cssProperties`
eller komponentens MDX.

Eldre overstyringer av `--dimension-dialog-width-small/medium` og øvrige
`--dimension-dialog-*` virker ikke fra v0.42.2. Flytt egendefinert bredde
til `--fhi-modal-dialog-width`; andre gamle overstyringer har ikke
nødvendigvis en direkte erstatning.

## Metoder

| Metode | Beskrivelse |
|--------|-------------|
| `show()` | Åpner dialogen |
| `close()` | Lukker dialogen |

Fra v0.42.1 gjenoppretter `show()` etterfulgt av `close()` sidens scrolling.
I eldre versjoner kan dette forløpet etterlate `body.style.overflow='hidden'`.

## Events

| Event | Beskrivelse |
|-------|-------------|
| `toggle` | Utløses ved åpning og lukking. `event.newState` er `'open'` eller `'closed'`. |
| `close` | Utløses ved lukking |

Begge sendes også én gang ved første rendering av en lukket dialog (`toggle`
med `newState` `'closed'`). Åpning og lukking med metodene og fra brukeren
gir mer enn én hendelse: `toggle` to ganger ved `show()`, og både `toggle`
og `close` to ganger ved `close()` og lukkeknappen og flere ganger ved
Escape. Lyttere må tåle gjentatte kall. Bekreftet i v0.47.1 og v0.52.2.

En dialog som starter med `open`, sender bare `toggle` med `'open'` ved
første rendering. Styres dialogen med `open`-propertyen, sendes hendelsene
én gang per endring. Bekreftet i v0.52.2.

## Slots

| Slot | Beskrivelse |
|------|-------------|
| `body` | Hovedinnhold |
| `footer` | Handlingsknapper (skjules automatisk om tom) |

### Nødvendige importer for eksemplene

```typescript
// Komponenter brukt i eksemplene under:
import '@folkehelseinstituttet/designsystem/fhi-button';
```

## Bruk

Hold dialogens innhold avgrenset og formålet tydelig. Vurder om innholdet
heller passer på hovedsiden eller en egen side. Unngå flere dialoger oppå
hverandre; modal-dialogen avbryter arbeidet og krever brukerens oppmerksomhet.

Ligger dialogen inne i et `<form>`, sender knapper uten `type` inn skjemaet.
Sett `type="button"` på knapper som bare åpner eller lukker dialogen.

## Eksempler

```html
<fhi-button id="open-btn" type="button">Åpne dialog</fhi-button>

<fhi-modal-dialog
  id="dialog"
  heading="Bekreft sletting"
  close-button-label="Lukk dialog"
  size="small">

  <div slot="body">
    <p>Er du sikker på at du vil slette denne posten?</p>
  </div>

  <div slot="footer">
    <fhi-button color="danger">Slett</fhi-button>
    <fhi-button color="neutral" variant="outlined" id="cancel" type="button">Avbryt</fhi-button>
  </div>
</fhi-modal-dialog>

<script>
  const dialog = document.getElementById('dialog');
  document.getElementById('open-btn').addEventListener('click', () => dialog.show());
  document.getElementById('cancel').addEventListener('click', () => dialog.close());
</script>
```

## Kjente problemer

**Safari: tekst fjernes ved dialoglukking**
I Safari kan tekst i andre komponenter bli fjernet når dialogen lukkes. Workaround: wrap berørt tekst i `<span>` eller en annen HTML-tag.

```html
<!-- Workaround for Safari-bug -->
<p><span>Tekst som kan forsvinne</span></p>
```
