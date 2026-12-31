---
name: designsystem
description: Ekspert på FHI Designsystem (@folkehelseinstituttet/designsystem, designsystem.fhi.no). Bruk ved installasjon eller oppsett av designsystemet, bruk av FHI-komponenter (fhi-button, fhi-text-input, fhi-checkbox, etc.), bruk av FHI design tokens (farger, typografi, spacing), ikoner, rammeverk-integrasjon (React, Angular, Blazor), eller spørsmål om komponenter brukeren har sett i designsystemets Storybook. Gjelder også når brukeren sier «FHI-komponent» eller bygger skjema/UI i en FHI-app uten å nevne designsystemet eksplisitt.
---
<!-- Basert på @folkehelseinstituttet/designsystem v0.52.2 -->

# FHI Designsystem — Brukerveiledning

Bruk FHI Designsystem i egne prosjekter. Designsystemet er basert på standard web components og fungerer i alle rammeverk.

> **Pakke:** `@folkehelseinstituttet/designsystem` (v0.52.2 — latest)
> **Dokumentasjon:** https://designsystem.fhi.no/
> **GitHub:** https://github.com/FHIDev/Fhi.Designsystem
> **Figma:** https://www.figma.com/design/VgQG6XeEbFOmHIrxyAOACR/FHI-Designsystem
> **Verifisert mot:** `@folkehelseinstituttet/designsystem@0.52.2` (2026-12-04)
> **Støttepolicy:** Latest + 9 tidligere minor (totalt 10 minor). Se [`versions/INDEX.md`](versions/INDEX.md) for støttede versjoner.
>
> **Versjonsbehandling:**
> - **Sjekk alltid prosjektets `package.json` for `@folkehelseinstituttet/designsystem` FØR du svarer.** Gi ikke detaljert API-råd før versjon er fastslått. Kun hvis `package.json` ikke er tilgjengelig → be brukeren oppgi versjon.
> - **Fast path (latest):** Hvis versjonen matcher versjonen i `<!-- Basert på ... -->` øverst → svar direkte fra dette dokumentet og referansefilene. Ikke les `versions/`. Unntak: spørsmål som eksplisitt gjelder migrering, eldre versjoner eller støttepolicy — da leses [`versions/INDEX.md`](versions/INDEX.md) og [`versions/GUIDE.md`](versions/GUIDE.md) uansett.
> - **Eldre versjon:** Les [`versions/INDEX.md`](versions/INDEX.md) og [`versions/FEATURES.md`](versions/FEATURES.md), og delta-filen for minoren når den finnes (en eldre patch i samme minor som latest har ingen). Delta-fil overstyrer motstridende informasjon i dette dokumentet.
> - **Versjon utenfor support window:** Best effort, anbefal oppgradering.
> - Se [`versions/GUIDE.md`](versions/GUIDE.md) for fullstendig beslutningsflyt og svarformat.

---

## Installasjon

```bash
npm install @folkehelseinstituttet/designsystem
```

Pakken har peerDependency `lit ~3.2.0`. Komponentenes publiserte JavaScript
har Lit bundlet og importerer ikke prosjektets `lit`. Bruker prosjektet
selv en annen `lit`-versjon (f.eks. 3.3.0), kan `npm install` likevel
stoppe med `ERESOLVE` på peer-kravet.

### Theme CSS (påkrevd)

Theme-filen inneholder alle design tokens (farger, typografi, spacing) og fonten Roboto Flex. Den **må** importeres før komponentene brukes.

For allment åpne løsninger: se [font-rådet](references/design-tokens.md#font) om FHIs visuelle profil.

```typescript
// I hovedfilen (main.ts, app.ts, e.l.)
import '@folkehelseinstituttet/designsystem/theme/default.css';
```

### Importere komponenter

Importer hver komponent individuelt:

```typescript
import '@folkehelseinstituttet/designsystem/fhi-button';
import '@folkehelseinstituttet/designsystem/fhi-text-input';
import '@folkehelseinstituttet/designsystem/fhi-icon-search';
```

Etter import er komponentene tilgjengelige som HTML-elementer:

```html
<fhi-button>Lagre</fhi-button>
<fhi-text-input label="Navn" name="name"></fhi-text-input>
```

### CDN (kun prototyping — ikke anbefalt for produksjon)

```html
<link rel="stylesheet" href="https://cdn.designsystem.fhi.no/theme/default.css">
<script type="module" src="https://cdn.designsystem.fhi.no/fhi-designsystem.js" crossorigin="anonymous"></script>
```

CDN laster **hele** biblioteket. For produksjon, bruk npm for tree-shaking.

For React, Angular eller Blazor, se [Rammeverk-oppsett](references/framework-setup.md).

---

## Kritiske regler

**KRITISK**: Importer alltid `theme/default.css` **før** komponentene brukes. Uten theme-filen mangler alle design tokens, og komponentene rendres uten styling.

**KRITISK**: Bruk alltid **semantiske fargetokens** i egen CSS. Aldri bruk hardkodede farge- eller størrelsesverdier. Bruk `var(--fhi-color-accent-base-default)`, ikke `#2a76c6`. For avstander brukes designsystemets spacing-tokens, selv om disse er primitive.

**KRITISK**: Form-komponenter (fhi-text-area, fhi-text-input, fhi-checkbox, fhi-radio, fhi-date-input, fhi-select) deltar automatisk i native HTML `<form>` via ElementInternals. Sett `name`-attributt for FormData-deltakelse.

**VIKTIG**: Ikoner importeres som egne komponenter: `import '.../fhi-icon-search'`, ikke som en samlet ikonpakke.

**DEPRECATED (v0.31.0)**: `icon-only`-attributtet på `fhi-button` er deprecated — knappen detekterer automatisk om den kun inneholder et ikon. Se [`fhi-button`](references/components/fhi-button.md) for anbefalt mønster og versjonsinfo.

---

## Komponenter og referanser

| Kategori | Komponent | Beskrivelse |
|----------|-----------|-------------|
| Form | [`fhi-button`](references/components/fhi-button.md) | Knapp med farger, varianter og størrelser |
| Form | [`fhi-text-input`](references/components/fhi-text-input.md) | Tekstfelt med label, hjelpetekst, feilstatus og ikon-slots (`start`/`end`, fra v0.35.0) |
| Form | [`fhi-text-area`](references/components/fhi-text-area.md) | Tekstområde for flere linjer — fra v0.45.0 |
| Form | [`fhi-date-input`](references/components/fhi-date-input.md) | Datofelt med kalender (YYYY-MM-DD) |
| Form | [`fhi-checkbox`](references/components/fhi-checkbox.md) | Avkrysningsboks |
| Form | [`fhi-radio`](references/components/fhi-radio.md) | Radioknapp (grupper med felles `name`) |
| Form | [`fhi-select`](references/components/fhi-select.md) | Nedtrekksliste — fra v0.41.0 |
| Form | [`fhi-select-item`](references/components/fhi-select.md) | Alternativ i `fhi-select` |
| Navigasjon | [`fhi-link`](references/components/fhi-link.md) | Lenke med `href` og `target` — fra v0.43.0 |
| Visuell | [`fhi-callout`](references/components/fhi-callout.md) | Fremhevet beskjed med valgfri tittel og ikon — fra v0.42.0 |
| Visuell | [`fhi-tag`](references/components/fhi-tag.md) | Status-/kategorimerke |
| Visuell | [`fhi-tooltip`](references/components/fhi-tooltip.md) | Tooltip med auto-posisjonering |
| Visuell | [`fhi-modal-dialog`](references/components/fhi-modal-dialog.md) | Modal dialog |
| Visning | [`fhi-segmented-control`](references/components/fhi-segmented-control.md) | Ett valg som filtrerer eller bytter visning; ikke skjemafelt — fra v0.47.0 |
| Visning | [`fhi-segmented-control-item`](references/components/fhi-segmented-control.md) | Alternativ i `fhi-segmented-control` |
| Visning | [`fhi-chip`](references/components/fhi-chip.md) | Valgt verdi som kan klikkes for å fjernes, f.eks. aktive filtre — fra v0.48.0 |
| Data | [`fhi-data-table`](references/components/fhi-data-table.md) | Tabell-container (caption, striped) — fra v0.37.0 |
| Data | [`fhi-data-table-row`](references/components/fhi-data-table.md) | Tabellrad (`variant` header/body) |
| Data | [`fhi-data-table-cell`](references/components/fhi-data-table.md) | Tabellcelle (`column-span` fra v0.49.0) |
| Typografi | [`fhi-display`](references/components/typography.md) | Display-tekst (stor, fremtredende) |
| Typografi | [`fhi-title`](references/components/typography.md) | Tittel-tekst |
| Typografi | [`fhi-headline`](references/components/typography.md) | Overskrift (h1-h6) |
| Typografi | [`fhi-body`](references/components/typography.md) | Brødtekst; `strong`/`emphasized` fra v0.46.0 |
| Typografi | [`fhi-label`](references/components/typography.md) | Label-tekst |
| Layout | [`fhi-flex`](references/components/fhi-flex.md) | Flexbox-container |
| Layout | [`fhi-grid`](references/components/fhi-grid.md) | CSS Grid-container |
| Ikoner | [`fhi-icon-{navn}`](references/icon-usage.md) | Ikoner basert på Lucide Icons (se [ikonlisten](references/icon-usage.md)) |

### Øvrige referanser

| Dokument | Innhold |
|----------|---------|
| [Rammeverk-oppsett](references/framework-setup.md) | React, Angular (også Angular-wrappere fra v0.50.0), Blazor |
| [Form-bruk](references/form-usage.md) | FormData, reset, submit |
| [Design tokens](references/design-tokens.md) | Farger, typografi, spacing, border, motion |
| [Versjonsindeks](versions/INDEX.md) | Støttede versjoner og nøkkelavvik vs latest |
| [Feature-historikk](versions/FEATURES.md) | Når public features ble innført (fra og med v0.41) |
| [Versjonsguide](versions/GUIDE.md) | Beslutningsflyt og svarformat for versjonsspørsmål |

---

## Instruksjoner for Claude

1. **Versjon**: Følg **Versjonsbehandling** øverst i dokumentet (fast path for latest; `FEATURES.md` og eventuell delta-fil for eldre versjoner).
2. **Komponent**: Les referansefilen under `references/components/` for den aktuelle komponenten.
3. **Forms**: Les [Form-bruk](references/form-usage.md) for FormData-integrasjon.
4. **Design tokens**: Les [Design tokens](references/design-tokens.md) for riktige token-navn.
5. **Ikoner**: Les [Ikonbruk](references/icon-usage.md) for import-mønster og tilgjengelige ikoner.
6. **Kildeoppslag**: Ved mangler i lokale referanser, les komponentens `fhi-*.manifest.json` eller `custom-elements.json` i den installerte pakken. Verifiser runtime-atferd og begrensninger i kildekode/docs fra tilhørende publiserte git-tag, ikke `main`.
7. **Svar**: Ta med relevant dokumentasjonslenke når den hjelper brukeren. Utelat unødvendige default-attributter i nye eksempler, med mindre de forklarer en bestemt variant eller oppførsel.

> Vedlikehold av denne skillen gjøres med `oppdater-designsystem`-skillen i dette repoet.
