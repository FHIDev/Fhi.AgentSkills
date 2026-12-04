# Versjonsindeks

Baseline er alltid SKILL.md (latest v0.52.2).
Støttepolicy: Latest + 9 tidligere minor (totalt 10 minor).

| Versjon | Status      | Nøkkelavvik vs latest                             | Delta-fil       |
|---------|-------------|---------------------------------------------------|-----------------|
| 0.52.x  | Latest      | Ingen delta. På en eldre patch i minoren: bruk referansefilene og se FEATURES.md for det som er innført etter din patch | — |
| 0.51.x  | Supported   | `fhi-radio` uten `delegatesFocus` (fra 0.52.0); eldre `fhi-label`-styling (endret i 0.52.2) (se FEATURES.md) | [v0.51.x.md](v0.51.x.md) |
| 0.50.x  | Supported   | Mangler ikonet `home` (se FEATURES.md) | [v0.50.x.md](v0.50.x.md) |
| 0.49.x  | Supported   | Mangler Angular-wrappere; programmatisk `fhi-select.value` oppdaterer ikke FormData (se FEATURES.md) | [v0.49.x.md](v0.49.x.md) |
| 0.48.x  | Supported   | Mangler `column-span`; data-table rendres med `display: table`; ikon-`aria-hidden` fra 0.48.1 (se FEATURES.md) | [v0.48.x.md](v0.48.x.md) |
| 0.47.x  | Supported   | Mangler `fhi-chip`; `aria-invalid` fra 0.47.3, null-verdier fra 0.47.2, reset-rettelser fra 0.47.1 (se FEATURES.md) | [v0.47.x.md](v0.47.x.md) |
| 0.46.x  | Supported   | Mangler `fhi-segmented-control` (se FEATURES.md) | [v0.46.x.md](v0.46.x.md) |
| 0.45.x  | Supported   | Mangler `fhi-body` `strong`/`emphasized`; `fhi-tag` icon-slot fra 0.45.2, ikonoffset fra 0.45.4 (se FEATURES.md) | [v0.45.x.md](v0.45.x.md) |
| 0.44.x  | Supported   | Mangler `fhi-text-area` (se FEATURES.md) | [v0.44.x.md](v0.44.x.md) |
| 0.43.x  | Supported   | Mangler checkbox-/radio-hjelpetekst og `fhi-text-area`; Select-patchavvik før 0.43.3 | [v0.43.x.md](v0.43.x.md) |
| < 0.43  | Ikke støttet | Best effort, anbefal oppgradering                | —               |

Matching- og patch-regler: se [GUIDE.md](GUIDE.md).
Innføringsversjoner for nye features (fra og med v0.41): se [FEATURES.md](FEATURES.md).

## Kilder

Release notes finnes på GitHub: https://github.com/FHIDev/Fhi.Designsystem/releases
npm tarball brukes som fasit for faktisk publisert innhold dersom det er mismatch.
