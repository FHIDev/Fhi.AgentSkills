# GitHub-modus — kildetilgang via GitHub API / lokal clone

Denne modusen brukes når agenten har tilgang til kilderepoene via `gh api`, `curl` med `gh auth token`, eller lokal `git clone`.

## Innhold

- [Kildetilgang](#kildetilgang)
- [Discovery pass (obligatorisk ved FULL modus)](#discovery-pass-obligatorisk-ved-full-modus)
- [Detaljert leserekkefølge — Docs-repo](#detaljert-leserekkefølge--docs-repo)
- [Detaljert leserekkefølge — Infra-repo](#detaljert-leserekkefølge--infra-repo)
- [Detaljert leserekkefølge — Retningslinje-repo](#detaljert-leserekkefølge--retningslinje-repo)
- [Seleksjonsregler](#seleksjonsregler)
- [Sikkerhetsfiltreringsregler](#sikkerhetsfiltreringsregler)
- [Inkrementell vs FULL modus](#inkrementell-vs-full-modus)
- [CRD-versjonssporing](#crd-versjonssporing)
- [Dekningsanalyse (3 obligatoriske matriser)](#dekningsanalyse-3-obligatoriske-matriser)

---

## Kildetilgang

### Docs-repo

Kildeprioritet for docs (sjekkes i rekkefølge):

1. **Lokal klon via `$LOCAL_SKYBERT_DOC_CLONE`** — Hvis miljøvariabelen er satt og katalogen eksisterer, les filer direkte fra `$LOCAL_SKYBERT_DOC_CLONE/docs/`. Hent commit SHA med `git -C "$LOCAL_SKYBERT_DOC_CLONE" rev-parse HEAD` og commit-dato med `git -C "$LOCAL_SKYBERT_DOC_CLONE" log -1 --format=%cI`. Raskest og fungerer offline.
2. **`gh api`** — `gh api repos/FHISkybert/Fhi.Skybert.Docs/...` (standard ved GitHub-tilgang uten lokal klon).
3. **Temporær clone** — `git clone https://github.com/FHISkybert/Fhi.Skybert.Docs ".tmp/oppdater-skybert/docs-repo"` (siste utvei, tregest).

### Infra-repo

Infra-repo hentes alltid via GitHub API (ingen lokal klon-støtte):
```bash
gh api repos/FHISkybert/Fhi.Skybert.Infra/commits/main --jq '.sha'
```

Alternativ: `git clone https://github.com/FHISkybert/Fhi.Skybert.Infra ".tmp/oppdater-skybert/infra-repo"`

### Retningslinje-repo (Fhi.Guidelines)

`FHIDev/Fhi.Guidelines` er FHIs MkDocs-site for retningslinjer (privat repo; bygget pushes som image til ACR,
ingen bekreftet offentlig URL). Bare stiene i `github.guidelines.paths` i state-filen er i scope — repoet
dekker langt mer enn Skybert, og skal ikke rutes i sin helhet.

```bash
gh api repos/FHIDev/Fhi.Guidelines/commits/<branch> --jq '.sha'
gh api "repos/FHIDev/Fhi.Guidelines/contents/<sti>?ref=<branch>" --jq '.content' | base64 -d
```

**Retningslinjer i PR-branch.** En retningslinje kan tas inn i skillen mens den fortsatt ligger i en åpen
PR (status «Utkast»/«Forslag»). Da står PR-branchen i `github.guidelines.branch`, og Kilde-linjene i
skillen peker på PR-URL-en (se Kildereferanse-format i [implementeringsregler.md](implementeringsregler.md)).
Ved hver kjøring, før compare:

1. Sjekk om hver sti i `paths` finnes på `main`:
   `gh api "repos/FHIDev/Fhi.Guidelines/contents/<sti>?ref=main" --jq '.sha'`.
2. Finnes stien på `main` → les filen derfra, sett `branch: "main"` i state ved Apply, og opprett
   endringspost (`KORRIGER`) som skriver om Kilde-linjene til `blob/main/<sti>` og oppdaterer
   statusomtalen i målfilen (tabellen øverst i retningslinjen: Utkast / Forslag / Godkjent).
3. Finnes stien verken på `main` eller på branchen i state → `VURDER` (PR lukket uten merge?). Ikke `FJERN`
   før brukeren har avgjort.
4. Endres bare status-tabellen (f.eks. Utkast → Godkjent, dokumenteier fylt inn) → `KORRIGER` av
   statusomtalen i målfilen; det er en reell endring for brukeren, ikke `meta`.

Compare etter squash-merge viser stien som `added` selv om innholdet er kjent — les den på nytt og
diff mot målfilen, det er ikke en feil.

**Hente commit SHA:**
```bash
gh api repos/FHISkybert/Fhi.Skybert.Docs/commits/main --jq '.sha'
gh api repos/FHISkybert/Fhi.Skybert.Infra/commits/main --jq '.sha'
gh api repos/FHIDev/Fhi.Guidelines/commits/<github.guidelines.branch> --jq '.sha'
```

**Hente commit-dato:**
```bash
gh api repos/FHISkybert/Fhi.Skybert.Docs/commits/main --jq '.commit.committer.date'
gh api repos/FHISkybert/Fhi.Skybert.Infra/commits/main --jq '.commit.committer.date'
gh api repos/FHIDev/Fhi.Guidelines/commits/<github.guidelines.branch> --jq '.commit.committer.date'
```

**Hente filtree:**
```bash
gh api repos/FHISkybert/Fhi.Skybert.Docs/git/trees/main?recursive=1 --jq '.tree[] | select(.type=="blob") | .path'
gh api repos/FHISkybert/Fhi.Skybert.Infra/git/trees/main?recursive=1 --jq '.tree[] | select(.type=="blob") | .path'
```

**Lese enkeltfil:**
```bash
curl -sH "Authorization: token $(gh auth token)" \
  "https://raw.githubusercontent.com/FHISkybert/Fhi.Skybert.Docs/main/<filsti>"
```

**Sammenligne commits (inkrementell):**
```bash
gh api repos/FHISkybert/Fhi.Skybert.Docs/compare/<old_sha>...<new_sha> --jq '.files[] | {filename, status}'
gh api repos/FHISkybert/Fhi.Skybert.Infra/compare/<old_sha>...<new_sha> --jq '.files[] | {filename, status}'
# Guidelines: bare treff på stier i github.guidelines.paths er relevante
gh api repos/FHIDev/Fhi.Guidelines/compare/<old_sha>...<new_sha> --jq '.files[] | {filename, status}'
```

**Fullstendig endringsliste:** Når `compare.files` når 300, eller fullstendighet er usikker,
sammenlign rekursive git-trær for begge commits etter blob-SHA. Kontroller `truncated=false`;
ved avkorting hent undertrær. Bruk komplett added/removed/modified-liste til discovery,
også ved inkrementell kjøring.

**Retry-policy:** 3 forsøk med eksponentiell backoff (1s, 3s, 9s). Ved vedvarende feil på normativ fil (XRD, compositions): stopp kjøring med feilrapport. Ved feil på ikke-kritisk fil: logg som manglende og fortsett.

---

## Discovery pass (obligatorisk ved FULL modus)

Før detaljert lesing: oppdage hva som faktisk finnes.

### Docs-repo discovery

1. List komplett mappestruktur.
2. Les `mkdocs.yml` for å forstå navigasjon og informasjonsarkitektur.
3. Identifiser alle docs-sider (fullstendig liste).
4. Noter eventuelle nye mapper, filtyper eller dokumentasjonsformer som ikke var forventet.

### Infra-repo discovery

1. List komplett mappestruktur (toppnivå + relevante undermapper).
2. Les `README.md` for repoets formål.
3. Identifiser alle filtyper og mapper som kan inneholde dokumenterende verdi:
   - Markdown/docs-mapper, ADR-er, examples/, templates/
   - Scripts av alle typer (sh, py, ps1, bash, etc.)
   - Workflows med alle filendelser (.yaml, .yml)
   - Helm charts, JSON/YAML-skjemaer, policyfiler
   - CUE, Jsonnet, Rego eller andre policy/config-språk
   - CRD-er og API-definisjoner utover de forventede stiene
4. Lag et **signal inventory**: Hvilke filer/mønstre inneholder agentnyttig kunnskap, og hvilke er støy?
5. Sammenlign `infra/flux-system/<prod-kluster>/kustomization.yaml` med `infra/flux-system/base/kustomizations-infra/` og noter komponenter som mangler på prod-klustrene (prod-overlayene lister infra-Kustomizations eksplisitt). Påstander som «på alle klustere» verifiseres mot dette.

### Retningslinje-repo discovery

1. Les `mkdocs.yml` (nav) og list `docs/**/*.md` på `main` — og på branchen i state hvis den ikke er `main`.
2. Bekreft at alle stier i `github.guidelines.paths` finnes (se «Retningslinjer i PR-branch»).
3. Retningslinjer utenfor `paths` med Skybert-relevans (container images, Kubernetes, CI/CD, registry,
   secrets, nettverk) → selvoppdaterings-post av typen `scope` (`VURDER`), ikke automatisk routing.
4. Les `docs/om/slik-leser-du-dokumentene.md` én gang for semantikken i 🛑 KRAV / 💡 VEILEDNING og
   statusverdiene Utkast / Forslag / Godkjent. Siden rutes ikke til noen målfil.

**Output fra discovery:** En oversikt over alle kilderepoers faktiske innhold, ikke bare det som var forventet.

---

## Detaljert leserekkefølge — Docs-repo

1. `mkdocs.yml` — navigasjonsstruktur
2. Alle `docs/**/*.md` i rekkefølge fra navigasjonsstrukturen
3. `README.md`
4. `.github/workflows/*.yml` — publiseringskontekst
5. Eventuelle andre filer oppdaget i discovery som har dokumentasjonsverdi

**Nedprioritert:** `site/**` (generert output), `overrides/`, CSS/HTML, `pyproject.toml`, `Makefile`, `Dockerfile`

**Adaptiv:** Hvis discovery avdekket nye relevante filer — les dem. Ikke ignorer noe bare fordi det ikke var forventet.

## Detaljert leserekkefølge — Infra-repo

1. `README.md`
2. `.github/workflows/*` (alle endelser)
3. `scripts/*` (alle scripttyper)
4. `infra/flux-system/base/*.yaml`
5. `**/kustomization.yaml`
6. `infra/*/base/*-values.yaml`, `infra/*/base/*-helm.yaml`
7. `tenants/*/base/*.yaml`
8. `infra/crossplane/base/xrds/*.yaml`, `infra/crossplane/base/compositions/*.yaml`
9. `crds/base/*.yaml` og andre CRD-/API-definisjoner
10. Alle filer identifisert i signal inventory som "agentnyttig kunnskap"

**Nedprioritert:** Trivielle cluster-overlays som bare peker til base, vendor CRD-dumps uten forklaringsverdi, repo-hygiene, gjentatt YAML der mønsteret allerede er forklart.

## Detaljert leserekkefølge — Retningslinje-repo

1. Hver sti i `github.guidelines.paths`, fra `main` når den finnes der, ellers fra branchen i state
2. `docs/om/slik-leser-du-dokumentene.md` (KRAV/VEILEDNING-semantikk, status-tagger)
3. `mkdocs.yml` — kun for discovery av nye Skybert-relevante retningslinjer (FULL)

**Alt annet i repoet er utenfor scope.** Kategori-landingssider (`docs/<Kategori>/index.md`) er navigasjon
uten faktainnhold.

---

## Seleksjonsregler

### Docs-repo

**Alltid i scope:** `docs/**/*.md` (unntatt `docs/internal/`)

**`docs/internal/**` — selektiv inkludering:**
Inkluder filer med utvikler-impact (tenant/runtime/policy/CI-CD/feilsøking). Ekskluder drift/runbooks uten tenant-impact.

Eksempler:
- Inkluder: `docs/internal/flux.md` (rekonsiliering påvirker utviklere), `docs/internal/service-mesh.md` (nettverkstopologi)
- Ekskluder: `docs/internal/upgrade-component.md` (plattformdrift), `docs/internal/managing-tenants.md` (admin-operasjon)

### Retningslinje-repo

**I scope:** nøyaktig stiene i `github.guidelines.paths`. Utvidelse av listen skjer bare via godkjent
selvoppdaterings-post (type `scope`) — da legges stien til både i state-filen og i routing-tabellen i samme
kjøring.

### Infra-repo — Sti-baserte filtermønstre

```
# XRD-spesifikasjon (SkybertApp beta)
infra/crossplane/base/xrds/skybertapp-beta.yaml

# Crossplane compositions
infra/crossplane/base/compositions/skybertapp-beta.yaml

# Crossplane kluster-overlays — XRD-/composition-varianter som IKKE ligger i base.
# Her kan nye API-versjoner rulles ut på ett kluster før de kommer i base. Uten
# disse mønstrene fanges de kun i FULL-modus, aldri i INKREMENTELL.
infra/crossplane/*/xrds/*.yaml
infra/crossplane/*/compositions/*.yaml

# Kyverno-policier som påvirker tenanter
infra/kyverno-policies/base/policies-*/**/*.yaml
# PolicyExceptions (tenant-rettede og operator-unntak som berører tenant-workloads)
infra/kyverno-policies/base/policy-exceptions/*.yaml
# + relevante overlays per kluster der de avviker fra base

# Tenant-admin RBAC (aggregerte ClusterRole-fragmenter — hva tenanter kan administrere)
infra/skybert-system/base/tenant-admin-clusterroles/*.yaml

# GlobalNetworkPolicies (rød sone tenant-regler)
infra/globalnetworkpolicies/base/policies-red/*.yaml

# Tenant-bootstrap (normativ struktur)
tenants/*/base/{namespace,rolebinding,serviceaccount*,flux-kustomization}.yaml
# Ved endret tenant-struktur, sjekk også om basen eller kluster-overlayet
# laster CTP-filen, og hva scripts/tenant--bootstrap--yaml.sh genererer.
tenants/*/base/ctp-gateway-fhinett.yaml

# ResourceSet-basert tenant-bootstrap
infra/tenant-bootstrap/base/*.yaml
infra/tenant-bootstrap/base/tenants/*.yaml

# Flux Operator og FluxInstance
infra/flux-operator/base/*.yaml
infra/flux-system/*/flux-instance.yaml
# Flux Web UI per kluster (ListenerSet, OIDC-baseURL)
infra/flux-operator/*/kustomization.yaml
# Utrulling per kluster: prod-overlayene lister infra-Kustomizations eksplisitt
infra/flux-system/*/kustomization.yaml
# Delt komponentliste (kustomization.yaml) og én fil per komponent. En ny
# <komponent>.yaml er signal om ny plattformkomponent: les infra/<komponent>/
# (mini-discovery). En endring i den delte listen utløser ny vurdering, men
# avgjør ikke utrulling alene. Kontroller per kluster i
# infra/flux-system/<kluster>/kustomization.yaml (delt liste, eksplisitt
# liste, tillegg, $patch: delete) før dekning og tilgjengelighet fastslås.
infra/flux-system/base/kustomizations-infra/*.yaml

# Grafana-URL per kluster (GF_SERVER_ROOT_URL, ListenerSet-hostname); patch-orgs.yaml er ny-tenant-støy
infra/grafana/*/patch-env.yaml
infra/grafana/*/kustomization.yaml

# Envoy Gateway / Gateway API (ingress-migrering)
infra/envoy/base/**/*.yaml
infra/envoy/*/kustomization.yaml

# Tenant-scripts (normativ bootstrap-logikk)
scripts/tenant--*.sh
# Hjelpebibliotek sourcet av tenant-scriptene — bærer avledede fakta (f.eks.
# X-Scope-OrgID, org_mapping) etter refaktorering. Følg disse når en provenance-
# referanse peker på et tenant-script og logikken er flyttet hit.
scripts/lib/grafana/*.sh
# Sonetabell for .skybert-navn (fhinett)
scripts/lib/fhinett.sh
# Andre scripts/lib/*.sh leses selektivt bare når de sources av en endret
# tenant-scriptflyt og inneholder dokumentasjonsrelevant logikk.

# Sammenlign klusterregisteret med docs/sk8/clusters.json og tenant-overlayene.
scripts/lib/clusters.sh

# sk8 Go-CLI (docs/get-started/sk8-cli.md). Ved endret VERSION eller cluster.go,
# kontroller berørte brukerflagg mot kildekoden for publisert sk8/v*-tag.
# (Script-dispatcheren scripts/ska er et separat verktøy, dokumentert i docs/internal/ska-cli.md.)
utils/coraza-proxy-wasm/**
utils/sk8/README.md
utils/sk8/VERSION
utils/sk8/cmd/cluster.go
utils/sk8/data/clusters.json

# Grafana-dashboards, varsling, målinger og feilhendelser. Sjekk image
# i base og eventuelle avvik i kluster-overlayene mot dokumentert oppførsel.
utils/grafana-syncer/README.md
utils/grafana-syncer/internal/grafana/dashboards.go
infra/grafana/base/grafana-syncer.yaml
scripts/lib/grafana-default-dashboard.json

# Alloy: Følg fragmentene som faktisk lastes, og kontroller labels og
# mottakere for tenant-data. Utelat ren plattformdrift. Udokumenterte
# enkeltforsøk føres som VURDER inntil tenant-støtte er avklart.
# Overlayene laster enten ../base (fragmentene i base/config/) eller
# ../base/legacy (den rendrerte Helm-filen; values-filen har samme
# konfigurasjon i lesbar form). Les begge og beskriv forskjeller per
# klustergruppe.
infra/alloy/*/config/*.alloy
infra/alloy/*/kustomization.yaml
infra/alloy/base/legacy/*.yaml

# CloudNativePG — støttet tenant-komponent (operator, values, plugin-versjoner)
infra/cloudnative-pg/**

# Blob CSI — blob-fuse-klassen og hvilke klustere som har den
infra/blob-csi-driver/**

# Trivy Operator — hvilke klustere som har den (container-images.md); values er drift
infra/trivy/*/kustomization.yaml

# KubeVirt — smoke test på et utvalg klustere (hvilke klustere har operator/CRD-er); tenant-tilgang
# styres av skybert:tenant-admin:kubevirt i infra/skybert-system/base/tenant-admin-clusterroles/
# (ikke aggregert; bindes med RoleBinding i tenants/<tenant>/base/kubevirt-*rolebinding.yaml — en ny
# binding i en tenant-base følger dette mønsteret og gir normalt ingen skill-endring)
infra/kubevirt/**

# kube-state-metrics — CustomResourceState-metrics (VPA-gauges, PolicyReport) er
# tenant-synlige i Grafana; values-filen er signal, resten er drift
infra/kube-state-metrics/base/*-values.yaml

# konmon — plattformens skann etter eierløse ressurser i tn-*; metrics i tenantens
# Mimir-org. Metric-navn og labels står i README. Hvilke klustere som laster den,
# avgjøres i infra/flux-system/<kluster>/kustomization.yaml.
infra/konmon/*/kustomization.yaml
infra/konmon/base/cronjob.yaml
utils/konmon-orphaned/README.md

# Skybert-system base — tenant-påvirkende mekanismer utover tenant-admin-clusterroles
# (sa-patcher-policy/es-imagepullsecret → acr-pull-secret, pc-infra-critical)
infra/skybert-system/base/*.yaml
```

**Lavprioritet i infra (ikke hardt ekskludert):** `crds/`, `infra/alloy/` (utover filene i Alloy-mønsteret over), `infra/loki/`, `infra/mimir/`, `infra/grafana/` (utover `patch-env.yaml`, `kustomization.yaml` og `base/grafana-syncer.yaml` i mønsteret over), `infra/cert-manager/`, `infra/external-secrets/`, `infra/ingress-nginx/`, øvrige drifts-scripts, `scripts/FLOWS.md` og `scripts/skatlas/**` (intern script-dokumentasjon/SKAtlas-tooling — `FLOWS.md` kan konsulteres ved script-provenance, ikke dyplesing), samt `utils/**` utover Coraza-, sk8-, grafana-syncer- og konmon-filene i mønsteret over (øvrig Go-kildekode, `utils/version-checker/`, `utils/grafana-airgapped/`) og `.github/workflows/utils-sk8-*.yaml` og `.github/workflows/utils-konmon-orphaned.yaml`, samt `infra/gha-runner-system/`, `infra/gha-runners/` og `.github/workflows/test-arc-runners.yaml` (plattformens ARC-runnere; ingen tenant-docs), samt `talos/**`, `scripts/talos--apply.sh`, `.github/workflows/talos.yaml`, `**/aks-potet-01/**` og `**/aks-mgmt-01/**` (Talos-konfigurasjon og plattformklustere uten tenanter; `aks-mgmt-01` leses likevel der skillen omtaler klusteret, f.eks. Gateway-status under `infra/envoy/`, og begge kontrolleres mot generelle påstander om «hvert kluster» og «alle klustere»), samt `infra/cilium/` og `infra/cilium-config/` (Cilium, bare lastet av PoC-klusteret; revurder når et tenant-kluster får overlay), `scripts/alloy--validate.sh` og `.github/workflows/pr-alloy-validate.yaml` (validering av Alloy-konfigurasjon i PR).

**PoC-klustere har lav prioritet.** Dette gjelder `crds/tosl-k8s-poc-*/**`, `infra/*/tosl-k8s-poc-*/**` og `tenants/*/tosl-k8s-poc-*/**` også når stiene matcher et filter over. Vurder dem ved FULL eller ved relevante treff i en inkrementell diff. Unngå egne oppslag ved hver kjøring. Ta bare med endringer som påvirker tenanter eller direkte motsier en generell påstand i skillen.

**Ny tenant vs. innholdsendring:** `tenants/*/base/oci-repository.yaml` og `tenants/*/*/kustomization.yaml` (OCIRepository pr. tenant) og `infra/grafana/*/patch-orgs.yaml` (Entra-gruppe→org-mapping) endres typisk når en **ny tenant** legges til. Da følger de et allerede dokumentert mønster og gir normalt ingen skill-endring — og UUID-er/Entra-gruppe-IDer i `patch-orgs.yaml` filtreres bort per sikkerhetsreglene. Behandle dem kun som skill-relevante hvis selve mønsteret endres (nytt felt, ny provider, endret URL-konvensjon), ikke når en ny tenant-instans tilføyes.

Disse mappene skal IKKE dypleses, men skannes for tenant-impact i discovery pass (FULL) og når compare viser endringer i dem (INKREMENTELL). Tenant-impact betyr konfigurasjon som endrer hva utviklere kan bruke eller observere, f.eks.:
- `crds/` — hvilke CRD-er som er tilgjengelige for tenanter (ExternalSecret, ServiceMonitor, osv.) og deres versjoner
- `infra/external-secrets/` — ClusterSecretStore-navn og oppsett som tenant-manifester refererer til
- `infra/ingress-nginx/` — ingress-klasser, annotasjoner og TLS-oppsett som påvirker tenant-ingress
- `infra/grafana/`, `infra/loki/`, `infra/mimir/`, `infra/alloy/` — datasource-navn, retention, label-konvensjoner som påvirker observability-veiledningen
- `infra/cert-manager/` — issuer-navn og sertifikatflyt
- `infra/goldilocks/` — VPA-modus (`updater`/`admissionController` av eller på avgjør om anbefalinger er rådgivende eller håndhevende), hvilke controller-kinds som er unntatt, og hvilken ressurs `targetRef` peker på

Nye toppnivåmapper fanges av discovery pass (punkt 1 under «Infra-repo discovery»).

Ren driftskonfigurasjon (replicas, resources, intern tuning) i disse mappene er støy og hoppes over.

---

## Sikkerhetsfiltreringsregler

Definert ett sted: se «Anonymisering / sikkerhetsfiltreringsregler» i
[analyseregler.md](analyseregler.md). Reglene gjelder alt innhold hentet i denne modusen —
spesielt infra-repoet (subscription IDs, IP-ranges, Entra-gruppe-IDer).

---

## Inkrementell vs FULL modus

### FULL modus
Hent komplett filtree fra begge repoer. Alle filer i scope behandles som "endrede". Kjører discovery pass.

### INKREMENTELL modus

Bruker commit SHAs fra `maintenance/skybert/.oppdater-state.json` (persistent, committet) for å sammenligne:

```bash
gh api repos/FHISkybert/Fhi.Skybert.Docs/compare/<old_sha>...<new_sha> --jq '.files[] | {filename, status}'
gh api repos/FHISkybert/Fhi.Skybert.Infra/compare/<old_sha>...<new_sha> --jq '.files[] | {filename, status}'
gh api repos/FHIDev/Fhi.Guidelines/compare/<old_sha>...<new_sha> --jq '.files[] | {filename, status}'
```

- For guidelines: kjør sjekken i «Retningslinjer i PR-branch» først (sti på `main`?), og filtrer compare-output til `github.guidelines.paths`
- Bare endrede filer (i scope) leses og analyseres — men se konsekvenssjekken under
- Discovery pass hoppes over ved INKREMENTELL, MED UNNTAK: nye stier i compare-output (added-filer/nye mapper) som ikke matcher routing-tabellen eller filtermønstrene skal leses (mini-discovery), og routing-/filteroppdatering foreslås som selvoppdaterings-post
- Hvis compare feiler (force-push, rebase) → fall tilbake til FULL modus og informer bruker

### Konsekvenssjekk (obligatorisk ved INKREMENTELL)

Routing-tabellen sier hvilke målfiler en endret kildefil *primært* ruter til — men avledede påstander kan ligge hvor som helst i skillen. Etter å ha lest de endrede kildefilene:

1. Identifiser **endrede nøkkelverdier**: feltnavn, defaults, enum-verdier, versjonsnumre, hostnames, image-stier, intervaller, namespace-/navnekonvensjoner, policy-navn.
2. Søk etter hver nøkkelverdi (gammel OG ny form) i **alle** filer under `plugins/skybert/skills/skybert/` — ikke bare målfilene fra routing.
3. Hvert treff i en fil utenfor primær-routing vurderes: er påstanden der fortsatt korrekt? Hvis ikke → egen endringspost (`KORRIGER`/`UTVID`) for den filen.
4. Gir en nøkkelverdi treff i mer enn én skill-fil, er det en duplikat: rett i kanonisk fil (se «Kanonisk plassering for tverrgående fakta» i [routing-tabell.md](routing-tabell.md)) og erstatt de andre forekomstene med kryssreferanse (`OMSTRUKTURER` med `kanonisk:`-flagg) — ikke `KORRIGER` i hver fil.

Eksempel: endres rekonsilieringsintervallet i `flux-instance.yaml`, rettes tallet i `platform-architecture.md` (kanonisk). Andre filer skal bare lenke dit; står tallet likevel gjentatt et sted, er det en duplikat som konsolideres.

**Runtime output:** Skriv `.tmp/oppdater-skybert/changed-files.json` (ephemeral):
```json
{
  "docs": { "added": [], "modified": [], "removed": [] },
  "infra": { "added": [], "modified": [], "removed": [] },
  "guidelines": { "added": [], "modified": [], "removed": [] }
}
```

### State-fil etter vellykket Apply

Etter vellykket implementering (steg 9) oppdateres `maintenance/skybert/.oppdater-state.json` med nye
commit SHAs og `commitDate` for alle tre repoer (guidelines: `branch` satt til `main` når stiene finnes der), `sistVerifisert`, ev. `lastFullscanDate`
(kun FULL) og ajourført `openItems` — se State-kontrakt i SKILL.md for komplett schema.

Den varige staten er i de to committede filene `maintenance/skybert/.oppdater-state.json` (kjøringsstate) og
`maintenance/skybert/.oppdater-coverage.json` (bevart matrise A) — se State-kontrakten i SKILL.md.
`changed-files.json` i `.tmp/` er kun runtime-cache.

---

## CRD-versjonssporing

I `infra/crossplane/base/xrds/skybertapp-beta.yaml` (gruppe `skybert-beta.fhi.no`), les:
```yaml
spec:
  versions:
    - name: v1beta1     # <-- dette er SkybertApp API-versjonen (beta er gjeldende)
      served: true
      referenceable: true
```

Parse `spec.versions[].name` der `served: true` og `referenceable: true`. Sammenlign med API-versjonen dokumentert i `plugins/skybert/skills/skybert/SKILL.md` og `references/skybertapp-crd.md` (f.eks. `apiVersion: skybert-beta.fhi.no/v1beta1` i eksemplene).

Ved endring (f.eks. v1alpha1 → v1beta1):
- Opprett endringspost med `crd-versjon`-flagg
- Inkluder: gammel versjon, ny versjon, alle feltendringer, migreringsveiledning
- Oppdater eksemplene i kanonisk fil (`skybertapp-crd.md`) og det ene minimale eksemplet i `SKILL.md`

### Felt-nivå-diff (obligatorisk ved enhver XRD-endring)

Versjonssporing er ikke nok — de fleste XRD-endringer skjer innenfor samme versjon. Når `infra/crossplane/base/xrds/skybertapp-beta.yaml` er endret, lag en felt-nivå-diff av `openAPIV3Schema`:

- Lagt til / fjernet felt
- Endrede `default`-verdier
- Endrede `enum`-verdier
- Endringer i `required`-lister
- Endrede typer, constraints (min/max, pattern) og beskrivelser

Hver feltendring får **egen endringspost** i planen — ikke samlepost som «XRD oppdatert». Dette sikrer at defaults, enums og required/optional aldri blir ufullstendig representert.

### Felt-dekningssjekk (obligatorisk ved FULL)

Ved FULL modus: verifiser at hvert felt i XRD-schemaet er representert i `references/skybertapp-crd.md` med korrekt type, default og required-status. Udekkede felt → `UTVID`-post per felt (eller gruppert per seksjon hvis mange).

### Statiske kopier i plugins/skybert/skills/skybert/references/skybertapp/

Skillen inneholder statiske kopier av infra-filer, brukt av `references/skybertapp-render.md` for lokal `crossplane render`:

| Kopi i skillen | Kilde i infra-repo |
|----------------|--------------------|
| `references/skybertapp/xrd.yaml` | `infra/crossplane/base/xrds/skybertapp-beta.yaml` (kopieres som-den-er) |
| `references/skybertapp/composition.yaml` | `infra/crossplane/base/compositions/skybertapp-beta.yaml` (kopieres som-den-er) |
| `references/skybertapp/functions.yaml` | `infra/crossplane/base/functions.yaml` — **kopieres IKKE som-den-er**: image-referanser skal omskrives fra ACR-mirror til public `xpkg.crossplane.io` slik at render fungerer uten ACR-login |

Når en kildefil over er endret (compare/discovery):
1. Opprett endringspost for å oppdatere den statiske kopien (for `functions.yaml`: bevar xpkg-omskrivingen, oppdater bare versjoner/innhold)
2. Verifiser at eksemplene i `skybertapp-render.md` fortsatt stemmer med ny composition-output

Provenance for kopiene er `github.infra.commit`/`commitDate` i `maintenance/skybert/.oppdater-state.json` — kopiene synkes ved hver GitHub-kjøring som berører kildefilene, og state-SHA-en er dermed alltid gyldig for dem. `skybertapp-render.md` skal ikke inneholde SHA, dato eller refresh-kommandoer.

**Refresh-prosedyre** (kjøres av denne skillen, ikke av brukerskillen):

```bash
RAW=https://raw.githubusercontent.com/FHISkybert/Fhi.Skybert.Infra/main
SKILL=plugins/skybert/skills/skybert/references/skybertapp
curl -sH "Authorization: token $(gh auth token)" "$RAW/infra/crossplane/base/compositions/skybertapp-beta.yaml" -o "$SKILL/composition.yaml"
curl -sH "Authorization: token $(gh auth token)" "$RAW/infra/crossplane/base/xrds/skybertapp-beta.yaml"         -o "$SKILL/xrd.yaml"
# functions.yaml: sammenlign kun spec.package-versjonene og oppdater versjonsnumrene i
# $SKILL/functions.yaml for hånd — behold xpkg.crossplane.io-prefikset.
curl -sH "Authorization: token $(gh auth token)" "$RAW/infra/crossplane/base/functions.yaml" | grep package:
grep package: "$SKILL/functions.yaml"
git diff --stat -- "$SKILL"
```

Disse kopiene skal ALDRI drifte stille: ved FULL modus sammenlignes de alltid mot kildefilene, uavhengig av om compare viser endring.

---

## Dekningsanalyse (3 obligatoriske matriser)

### Del A — Docs coverage-matrise (side-for-side)

| Docs-side (fra mkdocs.yml) | Hovedtema | Dekket i skillen hvor? | Dekningsgrad | Hva mangler | Foreslått målfil hvis udekket |
|---|---|---|---|---|---|
| `docs/get-started/index.md` | Onboarding | `plugins/skybert/skills/skybert/SKILL.md` linjer 30-80 | Komplett | -- | -- |
| `docs/auth/workload-identity.md` | WI | `references/security.md` | Delvis | Federated credential-oppsett, token-utløp | -- |
| `docs/new-topic/something.md` | Nytt emne | Ikke dekket | Fraværende | Alt | ny `references/new-topic.md` |

Hver docs-side MÅ finnes i denne tabellen. Ingen side skal mangle.

**Regler for dekningsgrad:** se «Regler for dekningsgrad» i [analyseregler.md](analyseregler.md).

### Del B — Infra repo signal inventory

| Fil/mønster i infra-repo | Ga agentnyttig kunnskap? | Hva ble funnet? | Dekket i skillen? |
|---|---|---|---|
| `scripts/bootstrap-cluster.sh` | Ja | Cluster bootstrap-prosedyre | Delvis i SKILL.md |
| `infra/crossplane/base/compositions/storage.yaml` | Ja | Storage-provisjonering | Ikke dekket |
| `infra/gul/overlays/cluster-x/` | Nei (triviell overlay) | -- | -- |

### Del C — Eksisterende skill-innhold uten kilde i repoene

| Skill-fil | Seksjon | Innhold | Skybert-spesifikk? | Motsagt av kilde? | Beslutning |
|---|---|---|---|---|---|
| `security.md` | Azure Subscriptions per sikkerhetssone | tabell med sonevis subscriptions | Nei — navnene finnes ikke i noen kilde | Ja (`scripts/lib/clusters.sh`) | `FJERN` (`feil`) |
| `hostnames-and-networking.md` | Calico order-tips | order må være ≥ 1000 | Ja | Nei | Behold → oppgrader til Kilde (`limit-calico-netpol-order`) |
| `kubectl-access.md` | k9s-tastetabell | tastebindinger | Nei (generisk) | — | `FJERN` (`generisk`) |
| `kubectl-access.md` | ACR-pull lokalt | `az acr login` + `docker pull` | Ja (registry og tilgangsmodell) | Nei | Behold, merk `Operasjonell antakelse` |
