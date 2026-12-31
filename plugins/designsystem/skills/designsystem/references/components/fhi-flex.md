# fhi-flex

Flexbox layout-container.

```typescript
import '@folkehelseinstituttet/designsystem/fhi-flex';
```

## Properties

| Property | Attributt | Type | Default | Beskrivelse |
|----------|-----------|------|---------|-------------|
| `direction` | `direction` | `'row' \| 'column'` | `'row'` | Hovedakse |
| `gap` | `gap` | `'small' \| 'medium' \| 'large' \| number \| '{tall}px' \| '{tall}rem'` | `'medium'` | Avstand mellom elementer. `small`/`medium`/`large` gir `--fhi-spacing-100`/`-200`/`-300`. Tall tolkes som px, verdi med `px` eller `rem` brukes direkte |
| `wrap` | `wrap` | `boolean` | `false` | Tillat linjebryting |
| `justify` | `justify` | `'start' \| 'center' \| 'end'` | `'start'` | Justering langs hovedaksen |
| `align` | `align` | `'stretch' \| 'start' \| 'center' \| 'end' \| 'baseline'` | `'stretch'` | Justering langs kryssaksen |

`justify` og `align` virker bare som HTML-attributter: de reflekteres ikke, og
komponentens CSS velger på attributtet. `flex.justify = 'center'` fra kode har
ingen effekt; bruk `setAttribute`. Bekreftet i v0.52.2. For React, se
[React 19+](../framework-setup.md#react-19); for Angular-wrapperne, se
[Angular-wrappere](../framework-setup.md#angular-wrappere-fra-v0500).

### Nødvendige importer for eksemplene

```typescript
// Komponenter brukt i eksemplene under:
import '@folkehelseinstituttet/designsystem/fhi-button';
import '@folkehelseinstituttet/designsystem/fhi-text-input';
```

## Eksempler

```html
<fhi-flex direction="row" gap="small" align="center">
  <fhi-button>Lagre</fhi-button>
  <fhi-button variant="outlined" color="neutral">Avbryt</fhi-button>
</fhi-flex>

<fhi-flex direction="column" gap="medium">
  <fhi-text-input label="Fornavn" name="firstName"></fhi-text-input>
  <fhi-text-input label="Etternavn" name="lastName"></fhi-text-input>
</fhi-flex>
```
