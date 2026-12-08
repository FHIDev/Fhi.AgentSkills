# Implementeringsregler

## Innhold

- [Prinsipper for implementering (steg 8)](#prinsipper-for-implementering-steg-8)
- [Kildereferanse-format (differensiert)](#kildereferanse-format-differensiert)
- [MkDocs-syntakskonvertering](#mkdocs-syntakskonvertering)
- [Nye filer](#nye-filer)
- [Skybert-verdier i CLAUDE.md / AGENTS.md](#skybert-verdier-i-claudemd--agentsmd)
- [Kontrollpunkter etter implementering](#kontrollpunkter-etter-implementering)
- [Operasjonelle antakelser og fjernet innhold i UPDATE-PLAN.md](#operasjonelle-antakelser-og-fjernet-innhold-i-update-planmd)

---

## Prinsipper for implementering (steg 8)

- **Seksjonsbasert patching** — oppdater kun seksjoner med evidensbasert grunnlag, behold øvrige uendret.
- Endre kun innhold som er eksplisitt godkjent.
- Behold eksisterende tekst uendret hvis den er korrekt, Skybert-spesifikk og har Kilde eller Operasjonell antakelse-merke — selv om du ville formulert det annerledes. Regelen verner ikke generisk, duplisert eller umerket kildeløs tekst.
- Ikke omformuler/omstruktur avsnitt som er faktariktige.
- Alle endringer begrunnes med konkret observasjon fra kildene.
- Skill-innhold skrives for AI-agent — presis, unngå tvetydighet.
- Ett minimalt eksempel per Skybert-spesifikt konsept, i kanonisk fil. Eksempler som viser generisk K8s/Helm/CI-syntaks erstattes med prosa + lenke (hovedregel 8).

---

## Kildereferanse-format (differensiert)

| Kildetype | Format |
|-----------|--------|
| Docs-repo | `> Kilde: https://docs.sky.fhi.no/<sti>/` |
| Infra-repo (fil) | `> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/<filbane>` |
| Infra-repo (katalog) | `> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/<katalogbane>/` |
| Retningslinje-repo (sti på `main`) | `> Kilde: https://github.com/FHIDev/Fhi.Guidelines/blob/main/<filbane>` |
| Retningslinje-repo (sti ikke på `main` ennå) | `> Kilde: https://github.com/FHIDev/Fhi.Guidelines/pull/<nr> (<filbane>)` — skrives om til `blob/main`-formen i første kjøring der stien finnes på `main` |
| Kombinert | Én linje: `> Kilde: <docs-url> · <infra-url>` |
| Web-scraping | `> Kilde: https://docs.sky.fhi.no/<sti>/` |
| Ingen repo-kilde | `> **Operasjonell antakelse:** <én setning om hvorfor den er Skybert-spesifikk>` (se hovedprinsipper.md) |

Regler:
- Maks én `> Kilde:`-linje per seksjon (H2/H3), plassert sist i seksjonen.
- Aldri commit-SHA, tag eller dato i lenken. Verifiserings-SHA bor kun i `maintenance/skybert/.oppdater-state.json`.
- Migrering: eksisterende SHA-lenker (`blob/<sha>/`, `tree/<sha>/`) skrives om til `main`. Finnes ikke stien lenger på `main` → finn ny sti eller behandle påstanden som `utdatert`.
- Hvis en seksjon allerede har en kilde-referanse, oppdater URL-en hvis den har endret seg.

---

## MkDocs-syntakskonvertering

| MkDocs-syntaks | Konvertert til |
|----------------|---------------|
| `!!! note "Tittel"` | `> **Tittel:** ...` |
| `!!! warning` | `> **Advarsel:** ...` |
| `=== "Tab 1"` | Separate kodeblokker med overskrifter |
| Mermaid-diagrammer | Behold som mermaid-kodeblokker |

---

## Nye filer

Opprettes kun ved godkjente `ny-fil`-poster i endringsplanen. Krav:
- Standard overskrift med filnavn og emne
- Kildereferanser for alt innhold
- Legges til i forutsetninger-treet i `SKILL.md`
- Ny fil overtar temaet fullstendig: eksisterende omtaler i andre filer reduseres til kryssreferanse i samme kjøring (`OMSTRUKTURER` med `kanonisk:`-flagg), og routing-tabellen får raden pekt til den nye filen. En ny fil skal ikke sameksistere med en eldre fil om samme tema.

---

## Skybert-verdier i CLAUDE.md / AGENTS.md

Skybert-skillen (`plugins/skybert/skills/skybert/SKILL.md`) skal inneholde en seksjon som anbefaler brukere å legge inn prosjektspesifikke Skybert-verdier i sin `CLAUDE.md` eller `AGENTS.md`. Anbefalt tabell-format:

```markdown
## Skybert-verdier

| Noekkel | Verdi |
|---------|-------|
| Tenant | `<tenant-navn>` |
| Sikkerhetssone | Groenn / Gul / Roed |
| Namespace (alle miljøer) | `tn-<tenant>` |
| Test hostname | `<app>.skytest.fhi.no` |
| Prod hostname | `<app>.sky.fhi.no` |
| ACR image | `crfhiskybert.azurecr.io/<tenant>/<app>` |
| Azure tenant ID | `<azure-tenant-id>` |
```

Ved fullscan: sjekk om `plugins/skybert/skills/skybert/SKILL.md` inneholder en "Skybert-verdier i CLAUDE.md"-seksjon. Hvis den mangler → opprett som `NY`-post i planen.

---

## Kontrollpunkter etter implementering

Etter implementering, verifiser:

1. Alle docs-sider fra dekningsmatrisen er nå sporet til et sted i skillen.
2. Hver `FJERN` har oppgitt grunn; for `duplikat` er kanonisk plassering oppgitt og innholdet verifisert til stede der; for `feil`/`utdatert` er motsigende kilde oppgitt (sjekk seksjonen «Fjernet innhold» i UPDATE-PLAN.md).
3. Alle nye referansefiler som ble godkjent er opprettet.
4. Infra-funn som ikke passet eksisterende struktur er enten i ny fil eller eksplisitt droppet med begrunnelse.
5. Interne temaer er merket som interne.
6. Ingen sensitiv informasjon fra infra-repo er inkludert.
7. Alle `OMSTRUKTURER`-endringer har beholdt alle detaljer fra opprinnelig plassering.
8. Statiske kopier i `references/skybertapp/` er synkronisert hvis XRD/composition/functions ble endret; provenance er `github.infra.commit` i state-filen. `skybertapp-render.md` skal ikke inneholde SHA, dato eller refresh-prosedyre (gjelder kun GitHub-modus).
9. Routing-tabellen har rad(er) for alle nye målfiler som ble opprettet.
10. `openItems` i `maintenance/skybert/.oppdater-state.json` er ajourført: utsatte (`deferred`), delvis implementerte (`partial`) og verifikasjonsfeilede (`failed-verification`) poster lagt til/oppdatert, avklarte/fullførte fjernet. Se [analyseregler.md](analyseregler.md).
11. Ingen `> Kilde:`-lenke inneholder commit-SHA: `git grep -nE '^> Kilde:.*(blob|tree)/[0-9a-f]{7,40}/' -- plugins/skybert/skills/skybert/` gir null treff. SHA-lenke er bare tillatt i en `> **Operasjonell antakelse:**` som viser til en slettet normativ fil (se «Normativ fil 404» i `SKILL.md`). Ingen seksjon har mer enn én Kilde-linje.
12. Ingen datostempler/historikk i brødtekst: `git grep -nEi '(per |status per |sist oppdatert |verifisert (mot|per) )20[0-9]{2}|ikke lenger|tidligere var|under utrulling' -- plugins/skybert/skills/skybert/ ':!*.json'` gir kun treff på «Sist verifisert»-linjene i `plugins/skybert/skills/skybert/SKILL.md`.
    Kontroller også ISO-datoer utenom den genererte visningslinjen. Funksjonelle datoavhengigheter skal omskrives uten tap av atferdsforskjell, ikke slettes mekanisk. Valider alle `coveredIn`-ankre mot ferdig skill.
13. Alle avsnitt uten `> Kilde:` er merket `> **Operasjonell antakelse:**`.
14. Duplikatsøk: ingen YAML-blokk over 5 linjer og ingen nøkkelverdi-tabell finnes i mer enn én fil.
15. Retningslinje-lenker: for hver sti i `github.guidelines.paths` som finnes på `main`, peker alle `> Kilde:`-linjer for den stien på `blob/main/`, ikke på en PR-URL, og `branch` i state er `main`.
16. Innholdsfortegnelse: hver `.md`-fil under `plugins/skybert/skills/skybert/references/` med over 100 linjer har en `## Innhold`-seksjon mellom innledningen og første `##`-overskrift, med én lenke per `##`-overskrift i samme rekkefølge (GitHub-ankre, `---` etter listen). Legg den til når en fil passerer 100 linjer, og oppdater den når `##`-overskrifter legges til, fjernes eller får nytt navn.

---

## Operasjonelle antakelser og fjernet innhold i UPDATE-PLAN.md

UPDATE-PLAN.md skal inneholde en seksjon **Operasjonelle antakelser (bevart uten repo-kilde)** som dokumenterer alt skill-innhold som beholdes selv om det ikke finnes i repoene:

```markdown
## Operasjonelle antakelser (bevart uten repo-kilde)

| Skill-fil | Seksjon | Påstand | Hvorfor Skybert-spesifikk | Re-validert mot |
|-----------|---------|---------|---------------------------|-----------------|
| kubectl-access.md | ACR-pull lokalt | `az acr login` + `docker pull` mot `crfhiskybert` | Registry og tilgangsmodell er Skybert-spesifikk | `docs/build/index.md` |
```

Og en søsterseksjon **Fjernet innhold** som gjør hver `FJERN` sporbar:

```markdown
## Fjernet innhold

| Skill-fil | Seksjon | Grunn | Motsigende kilde eller kanonisk plassering |
|-----------|---------|-------|--------------------------------------------|
| security.md | Azure Subscriptions per sikkerhetssone | feil | `scripts/lib/clusters.sh` (navnene finnes ikke) |
| kubectl-access.md | k9s-tastetabell | generisk | — |
```

Seksjonene sikrer sporbarhet: det er dokumentert *hvorfor* innhold uten kilde beholdes, og *hvorfor* innhold ble fjernet.
