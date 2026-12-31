# Rammeverk-oppsett

Oppsett av FHI Designsystem i ulike rammeverk. Forutsetter at pakken er installert:

```bash
npm install @folkehelseinstituttet/designsystem
```

---

## Innhold

- [IDE-støtte (intellisense og typesjekking)](#ide-støtte-intellisense-og-typesjekking)
- [React 19+](#react-19)
- [SSR (Next.js og andre server-rammeverk)](#ssr-nextjs-og-andre-server-rammeverk)
- [Angular](#angular)
- [Blazor](#blazor)

---

## IDE-støtte (intellisense og typesjekking)

Designsystemet leverer metadata for webkomponenter via `custom-elements.json` og
`web-types.json`. Fra **v0.34.0** publiseres i tillegg eksplisitte `exports`-entrier
og `.d.ts`-filer per komponent-entrypoint, som gir bedre subpath-import-gjenkjenning
i TypeScript-prosjekter.

### VS Code

1. Pek på `custom-elements.json` i `.vscode/settings.json`:

```json
{
  "html.customData": [
    "./node_modules/@folkehelseinstituttet/designsystem/custom-elements.json"
  ]
}
```

2. Installer utvidelsen [Web Component Language Server](https://wc-toolkit.com/integrations/web-components-language-server/).

Dette gir intellisense for attributter, events og slots i HTML-maler.

### WebStorm / JetBrains-IDE-er

`web-types.json` leses automatisk — ingen konfigurasjon nødvendig.

**Kjente begrensninger:** WebStorm har foreløpig ufullstendig støtte for
egendefinerte elementer; typesjekking og intellisense kan være upålitelig.
Funksjonaliteten i nettleseren påvirkes ikke. JetBrains forbedrer støtten i
nyere versjoner — se [WEB-49361](https://youtrack.jetbrains.com/issue/WEB-49361).

### Generelle begrensninger

- Komponentene er ikke fullt typesatt ennå. TypeScript-/JSX-kompilatorer
  typesjekker ikke attributter på `fhi-*`-elementer.
- `.d.ts`-filene per `fhi-*`-entrypoint er tomme (`export {};`). Importer
  komponentene som side-effect
  (`import '@folkehelseinstituttet/designsystem/fhi-modal-dialog'`). En
  navngitt import av klassen gir `TS2305` i TypeScript, selv om
  JavaScript-filen eksporterer den. Typ elementreferanser selv, og ta høyde
  for at elementet kan mangle:
  `document.querySelector<HTMLElement & { show(): void; close(): void }>('fhi-modal-dialog')?.show()`.
  Angular-wrapperne er TypeScript-kilde og har egne typer.
- Andre IDE-er er ikke dokumentert eller verifisert her.

---

## React 19+

```tsx
// main.tsx
import '@folkehelseinstituttet/designsystem/theme/default.css';
import '@folkehelseinstituttet/designsystem/fhi-button';

function App() {
  return <fhi-button onClick={() => alert('Klikk!')}>Lagre</fhi-button>;
}
```

React 19 støtter custom elements direkte i JSX. Eldre React-versjoner støttes
ikke — se [React sin dokumentasjon](https://react.dev/reference/react-dom/components#custom-html-elements).

**TypeScript:** Legg til global type-deklarasjon for å unngå JSX-feil:

```typescript
// global.d.ts
declare module "react" {
  namespace JSX {
    interface IntrinsicElements {
      [key: `fhi-${string}`]: { [attribute: string]: unknown; };
    }
  }
}
```

Dette er en midlertidig løsning inntil komponentene er fullt typesatt.

**Props som må være attributter.** React 19 setter en prop som property når
elementet har en property med det navnet. Tre steder virker komponentene
bare gjennom attributtet:

| Komponent | Prop i JSX | Resultat | Gjør i stedet |
|-----------|-----------|----------|---------------|
| `fhi-checkbox` | `name` | Feltet mangler i FormData | `ref={el => { el?.setAttribute('name', 'terms'); }}` |
| `fhi-flex` | `justify`, `align` | Ingen effekt | `style={{ justifyContent: 'center', alignItems: 'center' }}`, eller `setAttribute` i `ref` |
| `fhi-grid` | `gap="small"`, `"medium"`, `"large"` | Standardavstand (`medium`) | `setAttribute('gap', 'small')` i `ref`, eller en lengde (`gap="1.5rem"` tilsvarer `large`) |

`name` på de andre skjemakomponentene, og `gap` og `direction` på
`fhi-flex`, reflekteres og virker som vanlige props. Bekreftet med React
19.3.1 og v0.52.2, med komponentene importert før rendering.

I TypeScript må parameteren i `ref` ha en type. Deklarasjonen over gir alle
props typen `unknown`, så `el` uten type gir `TS7006` med `strict`:

```tsx
<fhi-checkbox
  ref={(el: HTMLElement | null) => { el?.setAttribute('name', 'terms'); }}
  value="accepted"
  label="Jeg godtar vilkårene"
/>
```

---

## SSR (Next.js og andre server-rammeverk)

Komponentene er web components og forventer et nettlesermiljø: modulene må
importeres/registreres på klienten, ikke på serveren. Upstream-docs
(`faq/server-side-rendering.mdx`) anbefaler derfor å la `fhi-*`-komponentene
lastes og rendres på klientsiden i SSR-rammeverk.

**Next.js:**

```tsx
// Last komponenten kun på klienten
import dynamic from 'next/dynamic';

// Alternativ 1: dynamic import med ssr: false
// './ClientButton' er en egen klientkomponent som importerer fhi-* (placeholder-sti)
const ClientOnlyButton = dynamic(() => import('./ClientButton'), { ssr: false });

// Alternativ 2: 'use client' øverst i komponentfilen som importerer fhi-*
```

For andre SSR-rammeverk: følg rammeverkets egen mekanisme for klient-only kode,
slik at `fhi-*`-komponentene rendres i nettleseren mens resten av appen beholder SSR.

---

## Angular

To veier:

- **Web components direkte:** virker i alle versjoner og er eneste vei i
  v0.49.x og eldre. Se [Oppsett uten wrappere](#oppsett-uten-wrappere).
- **Angular-wrappere (fra v0.50.0):** upstreams anbefaling for intellisense og
  typestøtte. Se [Angular-wrappere](#angular-wrappere-fra-v0500).

### Oppsett uten wrappere

1. Legg til `CUSTOM_ELEMENTS_SCHEMA` i komponenten (eller i `NgModule` ved gammel
   modulstruktur):

```typescript
import { CUSTOM_ELEMENTS_SCHEMA, Component } from '@angular/core';

@Component({
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  // ...
})
```

2. Legg til theme CSS i `angular.json`:

```json
{
  "styles": [
    "node_modules/@folkehelseinstituttet/designsystem/theme/default.css",
    "src/styles.css"
  ]
}
```

3. Importer komponenter i TypeScript:

```typescript
import '@folkehelseinstituttet/designsystem/fhi-button';
```

### Om `CUSTOM_ELEMENTS_SCHEMA`

Schemaet forteller Angular at ukjente element-tags er gyldige custom elements,
slik at Angular-kompilatoren ikke feiler. Bieffekter å være klar over:

- Angular-kompilatoren slutter å gi direkte advarsler for ukjente tags og
  skiller derfor ikke lenger mellom custom elements og feilstavede
  Angular-komponent-tags. Enkelte IDE-oppsett kan fortsatt indirekte varsle
  via intellisense, men dette er ikke garantert.
- Angulars støtte for custom elements er fortsatt under utvikling
  ([Angular issue 62484](https://github.com/angular/angular/issues/62484)).

### Angular-wrappere (fra v0.50.0)

Pakken inneholder Angular-wrappere under
`@folkehelseinstituttet/designsystem/angular-wrappers`: én standalone-komponent
per web component og ikon, med klassenavn `Fhi{Navn}AngularWrapper`
(`FhiButtonAngularWrapper`, `FhiIconSearchAngularWrapper`) og samme selector
som tag-navnet. Upstream anbefaler wrapperne for intellisense og typestøtte;
de vedlikeholdes av FHI Statistikk-teamet. Upstream beskriver API-et som
én-til-én med web componentene. Det gjelder attributter og events, så de delene
av komponentreferansene gjelder også for wrapperne. Wrapperne har ikke
komponentenes metoder, og noen inputs er påkrevde bare i wrapperen; se reglene
under.

Wrapperne publiseres som TypeScript-kilde og kompileres av prosjektets egen
Angular-kompilator. Pakken deklarerer ikke `@angular/core`/`@angular/forms` som
peerDependencies og oppgir ingen minste Angular-versjon; wrapperne bruker
signal-API-ene `input()` og `output()`. Oppsettet og reglene under er bekreftet
ved bygging og kjøring med Angular 22.3 (`@angular/build:application`) og v0.52.2.

1. Ta wrapperne med i kompileringen: legg `paths`-oppføringen og wrapper-stien
   til i `tsconfig.app.json`. Behold det som alt står i `include`
   (`src/**/*.ts` i et nytt prosjekt):

```json
{
  "compilerOptions": {
    "paths": {
      "@folkehelseinstituttet/designsystem/angular-wrappers/*": [
        "./node_modules/@folkehelseinstituttet/designsystem/angular-wrappers/*"
      ]
    }
  },
  "include": [
    "src/**/*.ts",
    "./node_modules/@folkehelseinstituttet/designsystem/angular-wrappers/*"
  ]
}
```

2. Med `@angular/build:application`: ekskluder wrapperne fra utviklingsserverens
   prebundling i `angular.json`:

```json
{
  "projects": {
    "<prosjekt>": {
      "architect": {
        "serve": {
          "options": {
            "prebundle": {
              "exclude": ["@folkehelseinstituttet/designsystem/angular-wrappers/*"]
            }
          }
        }
      }
    }
  }
}
```

3. Legg til theme CSS i `angular.json` som i steg 2 under
   [Oppsett uten wrappere](#oppsett-uten-wrappere).

4. Importer wrapperen i komponenten. Wrapperen importerer og registrerer web
   componenten selv, og `CUSTOM_ELEMENTS_SCHEMA` trengs ikke for elementer med
   importert wrapper:

```typescript
import { Component } from '@angular/core';
import { FhiButtonAngularWrapper } from '@folkehelseinstituttet/designsystem/angular-wrappers/fhi-button.component';
import { FhiIconPlusAngularWrapper } from '@folkehelseinstituttet/designsystem/angular-wrappers/fhi-icon-plus.component';

@Component({
  selector: 'app-eksempel',
  imports: [FhiButtonAngularWrapper, FhiIconPlusAngularWrapper],
  template: `<fhi-button (click)="leggTil()"><fhi-icon-plus></fhi-icon-plus> Legg til</fhi-button>`,
})
export class EksempelComponent {
  leggTil() {}
}
```

**Regler i maler med wrappere:**

- Et `fhi-*`-element uten importert wrapper gir `NG8001` (ukjent element) i
  komponenter uten `CUSTOM_ELEMENTS_SCHEMA`. Importer wrapperen for hvert
  element som brukes, også ikoner og `fhi-select-item`.
- Bind med attributtnavnet, ikke property-navnet: `[help-text]`,
  `[max-width]`, `[close-button-label]`, `[column-span]`. Property-navnet gir
  `NG8002` (bekreftet med `[iconOnly]` på `fhi-button`).
- Tall og boolske verdier må bindes som property når malene typesjekkes
  strengt, som i et nytt Angular 22-prosjekt: `[level]="1"`,
  `[column-span]="2"`, `[checked]="true"`, `[disabled]="true"`. De statiske
  formene `level="1"`, `checked` og `disabled` gir `TS2322`. Strengverdier kan
  stå som vanlige attributter (`size="small"`, `heading="Tittel"`).
- `justify` og `align` på `fhi-flex`, navngitt `gap` på `fhi-grid` og `name`
  på `fhi-checkbox` virker bare som attributter. Skriv dem som statiske
  attributter (`justify="center"`) eller med `[attr.justify]`. Wrapperne
  binder inputene som properties, så `[justify]="…"` alene gir ingen effekt.
  Bekreftet med Angular 22.3 og v0.52.2.
- Disse inputene er påkrevde i wrapperne og gir `NG8008` når de mangler:

  | Wrapper | Påkrevd | Merknad |
  |---------|---------|---------|
  | `fhi-data-table-cell` | `column-span` | Valgfri i web componenten. Sett `[column-span]="1"` på vanlige celler |
  | `fhi-segmented-control` | `value` | Valgfri i web componenten |
  | `fhi-modal-dialog` | `heading`, `close-button-label` | |
  | `fhi-display`, `fhi-title`, `fhi-headline` | `level` | |

**Metoder finnes ikke på wrapperne.** `show()` og `close()` på
`fhi-modal-dialog` ligger på DOM-elementet. En malreferanse (`#dlg`) peker på
wrapperen, så `dlg.show()` gir `TS2339`. Styr dialogen med `open` i stedet:

```typescript
import { Component, signal } from '@angular/core';
import { FhiButtonAngularWrapper } from '@folkehelseinstituttet/designsystem/angular-wrappers/fhi-button.component';
import { FhiModalDialogAngularWrapper } from '@folkehelseinstituttet/designsystem/angular-wrappers/fhi-modal-dialog.component';

@Component({
  selector: 'app-bekreft',
  imports: [FhiButtonAngularWrapper, FhiModalDialogAngularWrapper],
  template: `
    <fhi-button (click)="dialogApen.set(true)">Åpne</fhi-button>
    <fhi-modal-dialog heading="Bekreft" close-button-label="Lukk"
      [open]="dialogApen()" (close)="dialogApen.set(false)">
      <div slot="body">Innhold</div>
    </fhi-modal-dialog>
  `,
})
export class BekreftComponent {
  dialogApen = signal(false);
}
```

`close` sendes også ved første rendering og flere ganger per lukking; se
[Modal Dialog](components/fhi-modal-dialog.md#events). La handleren bare sette
tilstanden.

**Ikke bland wrappere og direkte komponentimport uten å ekskludere hele
pakken.** Brukes wrappere sammen med direkte import
(`import '@folkehelseinstituttet/designsystem/fhi-radio';`) i samme app, lastes
komponentene to ganger under `ng serve`, og appen stopper med
`NotSupportedError: … the name "fhi-…" has already been used with this registry`.
Ekskluder da hele pakken i steg 2:
`"exclude": ["@folkehelseinstituttet/designsystem"]`. `ng build` påvirkes ikke.

### Angular Forms

FHI sine form-komponenter deltar i native HTML `<form>` via `ElementInternals`,
men Angular Forms krever `ControlValueAccessor` for toveis databinding med
`ngModel`/`formControl`/`formControlName`.

**Modulkrav:** `ngModel` krever at `FormsModule` er importert; `[formGroup]` og
`formControlName` krever `ReactiveFormsModule`. Importer disse enten i modulen
(ved `NgModule`-struktur) eller i `imports`-listen på standalone-komponenten.

**Valg 1 — `ngDefaultControl`-direktiv (enkleste løsning for tekstfelt):**

```html
<fhi-text-input ngDefaultControl name="myInput" [(ngModel)]="myModel" />
```

Krever `FormsModule`. Fungerer bra for tekst-lignende komponenter
(`fhi-text-input`). For ikke-tekst-komponenter (`fhi-radio`, `fhi-checkbox`),
bruk valg 2.

**Valg 2 — gjenbruk Angulars `ControlValueAccessor`-klasser som direktiver
(anbefalt for alle form-komponenter):**

```typescript
import { Directive, forwardRef } from '@angular/core';
import {
  NG_VALUE_ACCESSOR,
  DefaultValueAccessor,
  CheckboxControlValueAccessor,
  RadioControlValueAccessor,
} from '@angular/forms';

@Directive({
  selector: 'fhi-radio[formControlName],fhi-radio[formControl],fhi-radio[ngModel]',
  standalone: true,
  providers: [{
    provide: NG_VALUE_ACCESSOR,
    useExisting: forwardRef(() => FHIRadioValueAccessor),
    multi: true,
  }],
})
export class FHIRadioValueAccessor extends RadioControlValueAccessor {}

@Directive({
  selector: 'fhi-checkbox[formControlName],fhi-checkbox[formControl],fhi-checkbox[ngModel]',
  standalone: true,
  providers: [{
    provide: NG_VALUE_ACCESSOR,
    useExisting: forwardRef(() => FHICheckboxValueAccessor),
    multi: true,
  }],
})
export class FHICheckboxValueAccessor extends CheckboxControlValueAccessor {}

@Directive({
  selector: 'fhi-text-input[formControlName],fhi-text-input[formControl],fhi-text-input[ngModel]',
  standalone: true,
  providers: [{
    provide: NG_VALUE_ACCESSOR,
    useExisting: forwardRef(() => FHITextInputValueAccessor),
    multi: true,
  }],
})
export class FHITextInputValueAccessor extends DefaultValueAccessor {}
```

Importer direktivene og `ReactiveFormsModule` i Angular-komponenten:

```typescript
import { CUSTOM_ELEMENTS_SCHEMA, Component } from '@angular/core';
import { ReactiveFormsModule, FormGroup, FormControl } from '@angular/forms';

@Component({
  standalone: true,
  imports: [
    ReactiveFormsModule,
    FHITextInputValueAccessor,
    FHICheckboxValueAccessor,
    FHIRadioValueAccessor,
    // ...
  ],
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  // ...
})
export class AppComponent {
  myForm = new FormGroup({
    myTextInput: new FormControl(''),
    myRadio: new FormControl(''),
    myCheckbox: new FormControl(false),
  });
}
```

```html
<form [formGroup]="myForm">
  <fhi-text-input formControlName="myTextInput" label="Tekstfelt"></fhi-text-input>
  <fhi-radio formControlName="myRadio" value="option1" label="Alternativ 1"></fhi-radio>
  <fhi-radio formControlName="myRadio" value="option2" label="Alternativ 2"></fhi-radio>
  <fhi-checkbox formControlName="myCheckbox" label="Avkrysningsboks"></fhi-checkbox>
</form>
```

**Radiogrupper med valg 2 og tastatur:** Direktivet gir riktig kontrollverdi
ved startverdi, `setValue` og klikk. Piltastene dekkes ikke:

- Uten `name` på radioene, som i eksempelet over, bytter ikke piltastene valg.
  Hver radio nås med Tab og velges med mellomrom, og kontrollen oppdateres.
- Med felles `name` (prøvd med samme verdi som `formControlName`) bytter
  piltastene valg, og FormData følger med, men kontrollen beholder den gamle
  verdien. `fhi-radio` sender ikke `change` ved piltastvalg; se
  [Radio](components/fhi-radio.md#events).

Må gruppen ha både piltaster og riktig kontrollverdi, gir native
`<input type="radio">` med felles `name` og `formControlName` det, uten
designsystemets utseende. Bekreftet med tastetrykk i Chromium, Angular 22.3 og
v0.52.2.

**Valg 3 — accessorene i Angular-wrapperne (fra v0.50.0):**

Wrapperfilene for skjemakomponentene eksporterer en `ControlValueAccessor` ved
siden av wrapperen: `FhiTextInputValueAccessor`, `FhiTextAreaValueAccessor`,
`FhiDateInputValueAccessor`, `FhiSelectValueAccessor`,
`FhiCheckboxValueAccessor` og `FhiRadioValueAccessor`.

```typescript
import { Component } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import {
  FhiTextInputAngularWrapper,
  FhiTextInputValueAccessor,
} from '@folkehelseinstituttet/designsystem/angular-wrappers/fhi-text-input.component';

@Component({
  selector: 'app-skjema',
  imports: [ReactiveFormsModule, FhiTextInputAngularWrapper, FhiTextInputValueAccessor],
  template: `
    <form [formGroup]="skjema">
      <fhi-text-input formControlName="navn" label="Navn"></fhi-text-input>
    </form>
  `,
})
export class SkjemaComponent {
  skjema = new FormGroup({ navn: new FormControl('') });
}
```

Atferd per accessor, kjørt med Angular 22.3 og v0.52.2 der ikke annet står:

| Accessor | Atferd |
|----------|--------|
| `FhiTextInputValueAccessor` | Startverdi, `setValue` og brukerens endringer synkroniseres begge veier |
| `FhiSelectValueAccessor` | Startverdi og `setValue` synkroniseres, og kontrollen ender på brukerens valg. Ved hvert brukervalg får `valueChanges` først den gamle verdien to ganger og deretter den nye (`a`, `a`, `b`) |
| `FhiTextAreaValueAccessor`, `FhiDateInputValueAccessor` | Samme accessor-kode som for `fhi-text-input` (ikke kjørt) |
| `FhiCheckboxValueAccessor` | Avkrysningen følger kontrollverdien. Når brukeren krysser av, får kontrollen komponentens `value`-streng, og `null` når krysset fjernes — ikke `true`/`false` |
| `FhiRadioValueAccessor` | Brukerens klikk gir riktig kontrollverdi, men startverdi og `setValue` krysser av feil radio: accessoren setter `checked` etter om kontrollverdien er sann (`!!value`) og sammenligner den ikke med radioens `value` |

Skal noe kjøres én gang per brukervalg i `fhi-select`, for eksempel å laste
data, lytt på elementets `change` og les `event.target.value` i stedet for
`valueChanges`:

```typescript
// I malen: <fhi-select formControlName="format" label="Format" (change)="onValg($event)">
onValg(event: Event) {
  const format = (event.target as HTMLSelectElement).value;
  // Kjøres én gang per brukervalg, med den nye verdien
}
```

**Radiogrupper, og avkrysningsbokser som skal gi `true`/`false`:** bruk web
componenten direkte med direktivet fra valg 2 i stedet for wrapperens accessor.
For radiogrupper gjelder tastaturbegrensningene under valg 2 også her.

- Ta ikke `FhiRadioAngularWrapper` eller `FhiRadioValueAccessor` (eller
  checkbox-variantene) med i komponentens `imports`.
- Legg til `CUSTOM_ELEMENTS_SCHEMA` og direktivet fra valg 2.
- Registrer elementet med
  `import '@folkehelseinstituttet/designsystem/fhi-radio';` og ekskluder hele
  pakken fra prebundling (se [Angular-wrappere](#angular-wrappere-fra-v0500)).

Andre elementer i samme komponent kan fortsatt bruke wrappere.

**Ikke kombiner wrapper og valg 2-direktiv på samme element.** Med
`FhiRadioAngularWrapper` eller `FhiCheckboxAngularWrapper` i `imports` sammen
med et direktiv fra valg 2 vises ikke kontrollens startverdi i komponenten.
Senere `setValue` og brukerens klikk virker.

**Kontrollverdi og FormData kan avvike** i skjema som styres av Angular Forms:

- `fhi-checkbox`: med startverdi `true` i kontrollen vises boksen avkrysset,
  mens feltet mangler i FormData. Det gjelder både valg 2 og valg 3, fordi
  programmatisk `checked` ikke oppdaterer FormData; se
  [Checkbox](components/fhi-checkbox.md#programmatisk-checked-og-formdata).
- `fhi-radio` med felles `name`: etter et piltastvalg har FormData den nye
  verdien og kontrollen den gamle.

Uten Angular Forms (vanlig HTML-form, JS-event-håndtering) trengs ingen av disse
direktivene — komponentene fungerer direkte.

---

## Blazor

Kopier designsystem-filene fra `node_modules` til `wwwroot` (f.eks. via MSBuild-target eller manuelt), og legg til CSS og script i appens hoved-HTML-fil: `App.razor`, `index.html` eller `_Host.cshtml`.

**Font-fil (fra v0.40.2):** `theme/default.css` refererer fonten som egen fil
(`url('../fonts/RobotoFlex.ttf')`) i stedet for å ha den innbakt. Kopier derfor også
`fonts/`-mappen fra pakken, slik at den ligger som søskenmappe til `theme/`
(f.eks. `wwwroot/designsystem/theme/default.css` + `wwwroot/designsystem/fonts/RobotoFlex.ttf`).
Uten font-filen faller tekst tilbake til systemfont.

**Velg én av to strategier — ikke begge:**

**Alternativ A: Last alle komponenter (enkelt, større bundle)**

```html
<link rel="stylesheet" href="designsystem/theme/default.css">
<script type="module" src="designsystem/index.js"></script>
```

**Alternativ B: Last kun komponentene du bruker (mindre bundle)**

```html
<link rel="stylesheet" href="designsystem/theme/default.css">
<script type="module" src="designsystem/fhi-button.js"></script>
<script type="module" src="designsystem/fhi-text-input.js"></script>
```

Kopier hele pakkekatalogen også med alternativ B. Komponentfilene importerer
delte filer og andre komponenter med relative stier, så filene må ligge samlet
med samme struktur.

**Merk:** Bruk `@onfocusin`/`@onfocusout` i stedet for `@onfocus`/`@onblur` for korrekt event-bubbling.
