# Routing-tabell: Kildefiler til Skybert-målfiler

## Innhold

- [Filsti-basert routing (GitHub-modus)](#filsti-basert-routing-github-modus)
- [Kanonisk plassering for tverrgående fakta](#kanonisk-plassering-for-tverrgående-fakta)
- [Emnebasert routing (web-scraping-modus)](#emnebasert-routing-web-scraping-modus)
- [Routing-regler (felles for begge moduser)](#routing-regler-felles-for-begge-moduser)
- [Vedlikehold av tabellen](#vedlikehold-av-tabellen)

---

## Filsti-basert routing (GitHub-modus)

### Docs-repo

| Kildesti | Kanonisk målfil (første) — øvrige får kun kryssreferanse eller én setning |
|----------|--------------|
| `docs/index.md` | `SKILL.md` |
| `docs/explanations/what-is-skybert.md` | `SKILL.md` |
| `docs/explanations/what-is-a-tenant.md` | `SKILL.md` |
| `docs/explanations/under-the-hood.md` | `references/platform-architecture.md` |
| `docs/explanations/tools-and-components.md` | `references/platform-architecture.md`, eventuelt `SKILL.md` (kort komponentoversikt) |
| `docs/explanations/blaloypa.md` | `SKILL.md` |
| `docs/explanations/shared-responsibilities.md` | `SKILL.md` |
| `docs/get-started/blaloypa.md` | `SKILL.md` |
| `docs/get-started/connectedk8s.md` | `references/kubectl-access.md` |
| `docs/get-started/gitops-repo.md` | `SKILL.md`, `references/workflows.md` |
| `docs/get-started/prerequisites/*.md` | `SKILL.md` |
| `docs/workloads/index.md` | `references/configuration.md`, `references/skybertapp-crd.md` |
| `docs/workloads/skybertapp/index.md` | `references/skybertapp-crd.md` |
| `docs/workloads/skybertapp/references/skybertapp.md` | `references/skybertapp-crd.md` |
| `docs/workloads/skybertapp/migrate-alpha-to-beta.md` | `references/skybertapp-crd.md` (Beta-seksjonen), `references/hostnames-and-networking.md` (fhinett-endinger) |
| `docs/miscellaneous/domains.md` | `references/hostnames-and-networking.md#fhinett-hostnavn-beta` (kanonisk for `.skybert`-endinger) |
| `docs/miscellaneous/gatewayapi.md` | `references/hostnames-and-networking.md` — kombiner med `infra/envoy/**`; ved konflikt (f.eks. `parentRef.namespace`) følger skillen infra |
| `docs/miscellaneous/tls_and_pqc.md` | `references/hostnames-and-networking.md#tls-standarder-og-clienttrafficpolicy` — kombiner med CTP-filene i infra (raden under `infra/envoy/**`); admission-policyen docs beskriver kontrolleres mot `infra/kyverno-policies/base/policies-green/` før den omtales som aktiv |
| `docs/miscellaneous/flambert.md`, `docs/miscellaneous/firewall-openings.md` | `references/hostnames-and-networking.md` — flambert-navn og brannmuråpninger; node-IP-ene kopieres ikke |
| `docs/miscellaneous/cluster-networks.md` | `references/hostnames-and-networking.md` — lenke; node- og gateway-IP-tabellene kopieres ikke (interne IP-er) |
| `docs/workloads/waf/*.md` | `references/waf.md` — kanonisk WAF-dekning; andre filer lenker kun |
| `docs/workloads/jobs.md` | `references/configuration.md` |
| `docs/workloads/resource-sizing.md` | `references/observability.md`, `references/skybertapp-crd.md` |
| `docs/build/index.md` | `SKILL.md`, `references/workflows.md` |
| `docs/build/environments.md` | `SKILL.md`, `references/hostnames-and-networking.md` |
| `docs/build/explanations/gitops.md` | `references/workflows.md` |
| `docs/build/how-to/trigger-gitops-promotion.md` | `references/workflows.md` |
| `docs/build/flux-dashboard.md` | `references/flux-tooling.md` |
| `docs/build/flux-mcp.md` | `references/flux-tooling.md` |
| `docs/auth/index.md` | `references/security.md` |
| `docs/auth/workload-identity.md` | `references/security.md` |
| `docs/persistence/*.md` | `SKILL.md` (sammendrag) + `references/persistence.md` (detaljer, inkl. `postgres.md`) |
| `docs/observability/**/*.md` | `references/observability.md` |
| `docs/internal/observability/*.md` | `references/observability.md`, eventuelt `references/platform-architecture.md` — selektivt, merk plattformintern drift |
| `docs/miscellaneous/vault_secrets.md` | `references/secrets.md` |
| `docs/miscellaneous/publicCA.md` | `references/security.md` |
| `docs/miscellaneous/access-packages.md` | `SKILL.md` |
| `docs/miscellaneous/PIM.md` | `references/kubectl-access.md` |
| `docs/miscellaneous/probes.md` | `references/configuration.md` |
| `docs/legal/*.md` | `SKILL.md` (kort omtale); `references/container-images.md` for «Scanning (Coming)» i `docs/legal/index.md` |
| `docs/troubleshooting/non-root.md` | `references/troubleshooting.md` |
| `docs/internal/flux.md` | `references/platform-architecture.md` (NB: kan motsi infra-repo — markeres som kildekonflikt) |
| `docs/internal/service-mesh.md` | `references/hostnames-and-networking.md` |
| `docs/internal/global-network-policies.md` | `references/hostnames-and-networking.md`, `references/kyverno-policies.md` |
| `docs/get-started/sk8-cli.md` | `references/kubectl-access.md` (sk8-seksjonen; publisert brukerdokumentasjon: installasjon, `sk8 cluster` og PIM for tenant-brukere, `status`/`policies`/`suspend`/`resume`, registerkilder) |
| `docs/internal/ska-cli.md` | `references/kubectl-access.md` — intern-merket (script-dispatcheren `scripts/ska`; Go-CLI-en `sk8` er separat og dekkes av `docs/get-started/sk8-cli.md` og `utils/sk8/`-raden) |
| `docs/internal/kyverno-policies.md` | `references/kyverno-policies.md` — intern katalogside; feltnivå-sjekk mot skillens policytabeller |
| `docs/internal/ctp-stuff.md` | `references/hostnames-and-networking.md#tls-standarder-og-clienttrafficpolicy` for prioritet og Flux-rekkefølge. Bruk manifestene i `policies-green` for navn, vilkår og unntak i `references/kyverno-policies.md`. |
| `docs/internal/oci-signing.md` | `references/platform-architecture.md` — selektiv intern (Cosign-signering/verifisering av plattform-artifakter; disable-runbook er støy) |
| `docs/internal/skybert-system.md` | `references/security.md`, `references/platform-architecture.md` — selektiv intern (ACR pull secret, tenant-RBAC-aggregering; Flux-admin/shared-KV/Bertil er støy) |
| `docs/internal/metallb.md` | VURDER — plattformdrift uten tenant-impact (tenanter kan ikke lage LoadBalancer-Services); normalt utenfor scope |
| `docs/internal/script-atlas.md`, `docs/internal/skatlas/**` | Støy — generert intern tooling (SKAtlas-UI); ingen routing |
| `docs/assets/images/*.svg` | Ingen routing — diagrammer til docs-sider; les tekstsiden (f.eks. `docs/internal/global-network-policies.md`). Endrede etiketter i diagrammet er kun en observasjon |
| `docs/sk8/clusters.json` | `references/kubectl-access.md` (publisert maskinlesbart klusterregister) |
| `docs/internal/attach-application-repo.md` | `references/security.md`, ev. `references/workflows.md` — selektiv intern (ACR-push-identitet, federering av app-repoer) |
| `docs/internal/helm-and-crds.md` | VURDER — plattformintern, ikke auto-route |
| `docs/internal/managing-clusters.md` | VURDER — plattformintern, ikke auto-route |
| `docs/internal/replace-cluster-in-place.md` | `references/security.md`, `references/persistence.md` — selektiv intern: tenant-eide federated credentials og datatap ved klusterutskifting; ikke kopier runbooken |
| `docs/internal/component-versions.md` | VURDER — versjonsmatrise, endres hyppig; vurder lenking framfor kopiering |
| `docs/internal/decisions/gatewayapi.md` | `references/hostnames-and-networking.md` — selektivt (Gateway API-retning); kombiner med `infra/envoy/` før konkrete påstander |
| `docs/internal/decisions/storage.md` | `references/persistence.md#plattformens-lagringsvalg-internt` for plattformens interne lagringsvalg. Utelat vurderinger av fremtidig fysisk infrastruktur. |
| `docs/internal/migrate-ingress-to-traefik.md` | Utenfor scope — infra har fjernet Traefik, så siden er utdatert |
| `docs/miscellaneous/fhi-felles-cryptography.md` | Utenfor scope — bibliotekdokumentasjon, ikke plattformmekanisme (beholdt scope-beslutning) |

### Infra-repo

| Kildesti | Kanonisk målfil (første) — øvrige får kun kryssreferanse eller én setning |
|----------|--------------|
| `infra/crossplane/base/xrds/skybertapp-beta.yaml` | `references/skybertapp-crd.md`, `references/skybertapp/xrd.yaml` (statisk kopi) |
| `infra/crossplane/base/compositions/skybertapp-beta.yaml` | `references/skybertapp-crd.md`, `references/skybertapp/composition.yaml` (statisk kopi), `references/hostnames-and-networking.md` (ListenerSet/HTTPRoute-eksempelet) |
| `infra/crossplane/base/functions.yaml` | `references/skybertapp/functions.yaml` (kopi med xpkg-omskriving), `references/skybertapp-render.md` (provenance) |
| `infra/crossplane/*/xrds/skybertapp-*.yaml` (kluster-overlays, f.eks. `-alpha`/`-beta`) | `references/skybertapp-crd.md` |
| `infra/crossplane/*/compositions/*.yaml` (kluster-overlays) | `references/skybertapp-crd.md` |
| `infra/goldilocks/base/*-values.yaml` | `references/kyverno-policies.md`, `references/observability.md`, `references/platform-architecture.md` |
| `infra/cloudnative-pg/**` | `references/persistence.md` (kanonisk; `platform-architecture.md` har kun én komponentrad) |
| `infra/blob-csi-driver/**` | `references/persistence.md` — `blob-fuse` og hvilke klustere som har klassen |
| `infra/kube-state-metrics/base/*-values.yaml` | `references/observability.md` — CustomResourceState-metrics (VPA-gauges, PolicyReport) er tenant-synlige i Grafana |
| `infra/kyverno-policies/base/policies-waf/**`, `utils/coraza-proxy-wasm/**` | `references/waf.md` — Coraza, bundles, policy-status og image-begrensninger |
| `infra/kyverno-policies/base/policies-*/**/*.yaml` | `references/kyverno-policies.md`, `references/security.md` |
| `infra/kyverno-policies/base/policy-exceptions/*.yaml` | `references/kyverno-policies.md#policyexceptions`; operator-unntak som berører tenant-workloads får én setning i den berørte filen (f.eks. `persistence.md` for CNPG) |
| `infra/skybert-system/base/tenant-admin-clusterroles/*.yaml` | `references/platform-architecture.md`, `references/security.md`, `references/kyverno-policies.md` |
| `infra/skybert-system/base/*.yaml` (utenom radene for `tenant-admin-clusterroles/` og `ctp-gateway-fhinett.yaml`) | `references/security.md` for ACR pull secret-mekanismen; `references/kyverno-policies.md` for admission-regler som kan avvise tenant-manifester (også `ValidatingAdmissionPolicy`). Midlertidige mitigeringer som ikke treffer gyldige tenant-manifester gir ingen skill-endring, men føres i matrise B |
| `infra/kubevirt/**`, `crds/base/kubevirt-*` | `references/platform-architecture.md` — kun installasjonsstatus (hvilke klustere) i Tenant-RBAC-raden for `skybert:tenant-admin:kubevirt`; tilgangsreglene kommer fra `kubevirt-access-rules.yaml` via raden over |
| `tenants/*/base/*.yaml` | `references/platform-architecture.md` |
| `scripts/tenant--*.sh` | `references/platform-architecture.md` |
| `scripts/lib/fhinett.sh` | `references/hostnames-and-networking.md#fhinett-hostnavn-beta` — sonetabell for `.skybert` |
| `scripts/lib/grafana/*.sh` | Ikke egen målfil — hjelpebibliotek der avledede fakta (X-Scope-OrgID, org_mapping) havner etter refaktorering. Brukes til provenance-referanser i `references/observability.md` / `references/platform-architecture.md`. Andre `scripts/lib/*.sh` leses bare selektivt når de sources av en endret tenant-scriptflyt og inneholder dokumentasjonsrelevant logikk |
| `tenants/*/base/oci-repository.yaml`, `tenants/*/*/kustomization.yaml`, `infra/grafana/*/patch-orgs.yaml` | Normalt ingen routing (ny tenant-instans = dokumentert mønster). Kun ved mønsterendring → `references/platform-architecture.md`. Se seleksjonsreglene i [github-modus.md](github-modus.md) |
| `infra/tenant-bootstrap/base/*.yaml` | `references/platform-architecture.md` |
| `infra/tenant-bootstrap/base/tenants/*.yaml` | `references/platform-architecture.md` |
| `infra/flux-operator/base/*.yaml` | `references/platform-architecture.md` |
| `infra/flux-operator/*/kustomization.yaml` | `references/flux-tooling.md` — Flux Web UI-URL-er (ListenerSet) og OIDC-`baseURL` per kluster |
| `infra/flux-system/*/flux-instance.yaml` | `references/platform-architecture.md` |
| `infra/flux-system/*/kustomization.yaml`, `infra/flux-system/base/kustomizations-infra/*.yaml` | Komponentstatus i den kanoniske filen for komponenten (`secrets.md` for Reloader, `persistence.md` for blob-csi). Se punkt 5 under «Infra-repo discovery» i [github-modus.md](github-modus.md) |
| `infra/grafana/*/patch-env.yaml`, `infra/grafana/*/kustomization.yaml` | `references/observability.md#grafana` — Grafana-URL per kluster. `patch-orgs.yaml` er ny-tenant-støy (se raden for `tenants/*/base/oci-repository.yaml`) |
| `infra/globalnetworkpolicies/base/policies-red/*.yaml` | `references/hostnames-and-networking.md`, `references/kyverno-policies.md` |
| `infra/globalnetworkpolicies/<kluster>/*.yaml` | Normalt ingen routing — tenant-spesifikke unntak (order 500) følger mønsteret i `references/hostnames-and-networking.md#rød-sone`. Inneholder interne IP-er; kopieres aldri. Kun ved nytt mønster (ny order, ny selector-type, nytt plattform-unntak) → `references/hostnames-and-networking.md` |
| `infra/envoy/**` | `references/hostnames-and-networking.md`, `references/platform-architecture.md` (Gateway API/Envoy-status, kun tenant-impact) |
| `infra/envoy/base/*/ctp-gateway-*.yaml`, `infra/skybert-system/base/ctp-gateway-fhinett.yaml`, `tenants/*/base/ctp-gateway-fhinett.yaml` | `references/hostnames-and-networking.md#tls-standarder-og-clienttrafficpolicy` for TLS og PROXY protocol. Ved endret tenant-struktur, tell baser med CTP, kontroller innlasting i base og kluster-overlays og sammenlign med `scripts/tenant--bootstrap--yaml.sh`. |
| `scripts/lib/clusters.sh`, `utils/sk8/README.md`, `utils/sk8/data/clusters.json`, `utils/sk8/VERSION`, `utils/sk8/cmd/cluster.go` | `references/kubectl-access.md` for klusterregister og sk8. Sammenlign med `docs/sk8/clusters.json` og `docs/get-started/sk8-cli.md`. Kontroller brukerflagg mot publisert tag. |
| `crds/tosl-k8s-poc-*/**`, `infra/*/tosl-k8s-poc-*/**`, `tenants/*/tosl-k8s-poc-*/**` | Lav prioritet også ved treff på andre mønstre. Vurder bare ved FULL eller relevante endringer, og rut til berørt emne kun ved konkret tenant-effekt eller direkte feil i en generell påstand. |
| `utils/grafana-syncer/internal/grafana/dashboards.go` | `references/observability.md#dashboards-fra-gitops-configmap` for lagring av dashboards og org-innstillinger. Kontroller koden for imaget i bruk mot docs og README. |
| `utils/grafana-syncer/README.md`, `infra/grafana/base/grafana-syncer.yaml`, `scripts/lib/grafana-default-dashboard.json` | `references/observability.md#grafana` for dashboards, varsling, målinger og feilsøking. Kontroller hvilket image basen bruker og om kluster-overlays overstyrer det. |
| `infra/alloy/*/config/*.alloy`, `infra/alloy/*/kustomization.yaml`, `infra/alloy/base/legacy/*.yaml` | `references/observability.md` for aktive fragmenter, labels og mottakere som påvirker tenanter. Kontroller for hvert kluster-overlay om det laster `../base` (fragmentene i `base/config/`) eller `../base/legacy` (den rendrerte Helm-filen; values-filen har samme konfigurasjon i lesbar form — kontroller at de to er like), og beskriv forskjeller per klustergruppe. Laster ingen overlays `base/legacy`, fjernes klustergruppe-skillet i `observability.md`. Utelat ren plattformdrift. Før udokumenterte enkeltforsøk som VURDER til støtte er avklart. |
| `infra/konmon/**`, `utils/konmon-orphaned/README.md` | VURDER — plattformens skann etter eierløse ressurser i `tn-*`; funnene skrives som `konmon_orphaned_*`-metrics til tenantens Mimir-org. Rutes til `references/observability.md` når flere tenant-klustere laster komponenten eller docs dekker den; til da åpen post `konmon-orphaned-udokumentert`. Utrulling avgjøres per kluster i `infra/flux-system/<kluster>/kustomization.yaml`: delt liste, eksplisitt liste (prod-overlayene), tillegg og slettepatcher |

### Retningslinje-repo (Fhi.Guidelines)

| Kildesti | Kanonisk målfil (første) — øvrige får kun kryssreferanse eller én setning |
|----------|--------------|
| `docs/CI-CD/container-images.md` | `references/container-images.md` — `SKILL.md` (én setning i Blåløypa), `workflows.md`, `security.md`, `kyverno-policies.md` og `troubleshooting.md` lenker kun |
| `docs/om/slik-leser-du-dokumentene.md` | Ingen målfil — leses for KRAV/VEILEDNING-semantikk og statusverdier |
| Øvrige `docs/**` | Utenfor scope. Skybert-relevante retningslinjer → selvoppdaterings-post (`scope`, `VURDER`) før de får routing-rad og legges i `github.guidelines.paths` |

---

## Kanonisk plassering for tverrgående fakta

Fakta som berøres av flere kildefiler har én kanonisk fil. Andre filer får kun kryssreferanse
(`Se [..](<fil>.md#<anker>)`) eller én oppsummerende setning — aldri kopi av YAML, tabell eller
avsnitt. Tabellen oppdateres i samme kjøring som en kanonisk plassering endres.

| Faktum | Kanonisk fil | Andre filer lenker kun |
|---|---|---|
| Tenant-navneregler, Bertil, provisjonering | `SKILL.md` §Tenant | resten av `SKILL.md` |
| Klustertabell (kort) / full liste m/ subscription-ID | `SKILL.md` §Sikkerhetssoner / `kubectl-access.md` | `platform-architecture.md` |
| GitOps-flyt, OCI-artefaktnavn, Flux-intervaller | `platform-architecture.md` | `SKILL.md`, `workflows.md`, `troubleshooting.md`, `skybertapp-crd.md`, `flux-tooling.md` |
| Promotion-payload, GitHub App, `repository`-semantikk | `workflows.md` | `SKILL.md` (kort sammendrag), `troubleshooting.md` |
| SecretStore/ExternalSecret-YAML, Key Vault-ansvar | `secrets.md` | `SKILL.md`, `security.md` |
| Workload Identity (automatisk/manuell, SA-navn, MI-navn) | `security.md` | `SKILL.md`, `configuration.md`, `skybertapp-crd.md`, `legacy-webapp-csi.md` |
| Tenant-RBAC (`skybert:tenant-admin`, runtime-fragment) | `platform-architecture.md` | `security.md`, `kubectl-access.md`, `kyverno-policies.md`, `troubleshooting.md` |
| Runtime-restriksjoner prod/red-test/norsyss | `kyverno-policies.md` | `kubectl-access.md`, `troubleshooting.md`, `security.md` |
| Rød sone-nettverk (GNP-er, Calico-vindu, NFS, egress-unntak) | `hostnames-and-networking.md` | `SKILL.md`, `kyverno-policies.md`, `security.md` |
| Gateway API/Envoy, fhinett-Gatewayer, `.skybert`-endinger | `hostnames-and-networking.md` | `SKILL.md`, `skybertapp-crd.md` |
| SkybertApp (felt, rendring, migrering; beta er eneste API) | `skybertapp-crd.md` | `SKILL.md`, `hostnames-and-networking.md`, `waf.md` |
| Issuer-tabell, trust bundle | `hostnames-and-networking.md` | `SKILL.md`, `security.md` |
| Goldilocks/VPA-mekanisme / Grafana-tabellen | `kyverno-policies.md` / `observability.md` | `platform-architecture.md`, `security.md`, `skybertapp-crd.md` |
| StorageClasses + CloudNativePG | `persistence.md` | `SKILL.md`, `configuration.md`, `platform-architecture.md`, `hostnames-and-networking.md` |
| WebApp-/alpha-konvertering og CSI-status | `legacy-webapp-csi.md` | `SKILL.md` (én setning), `configuration.md`, `secrets.md`, `security.md`, `skybertapp-crd.md` |
| Feilsøking, tilkoblingsfeil / ACR-pull lokalt | `troubleshooting.md` / `kubectl-access.md` | `SKILL.md` (prosa, ikke kommandoer) |
| Minimal SkybertApp | `SKILL.md` + `skybertapp-crd.md` | `configuration.md`, `secrets.md` |
| WAF (Coraza/OWASP CRS, bundles, tilgang og policy-status) | `waf.md` | `SKILL.md`, `security.md`, `kyverno-policies.md`, `hostnames-and-networking.md` |
| FHI-krav til container images (Trivy, funn-terskler, immutable tags, pipeline-gating) og mapping mot Kyverno | `container-images.md` | `SKILL.md` (én setning), `workflows.md`, `security.md`, `kyverno-policies.md`, `troubleshooting.md` |

## Emnebasert routing (web-scraping-modus)

Brukes når agenten ikke har filsti-tilgang, kun emnenavn fra docs-sider.

| Emne i docs | Målfil i plugins/skybert/skills/skybert/ |
|-------------|-------------------|
| SkybertApp CRD, felt-spec | `references/skybertapp-crd.md` |
| Secrets, Key Vault, ExternalSecret, SecretStore | `references/secrets.md` |
| Workload Identity, nettverkspolicyer, sikkerhet | `references/security.md` |
| GitHub Actions, CI/CD, oci-push, update-tag | `references/workflows.md` |
| Container images, Dockerfile-krav, Trivy, sårbarhetsscanning, image-tagging | `references/container-images.md` |
| kubectl, k9s, az connectedk8s proxy | `references/kubectl-access.md` |
| Logging, metrics, Grafana, Loki, Mimir, Tempo | `references/observability.md` |
| Helm, Kustomize, WebApp, Deployment, raw manifests | `references/configuration.md` |
| Persistence, StorageClasses, PostgreSQL/CloudNativePG | `references/persistence.md` |
| Feilsøking, diagnostikk | `references/troubleshooting.md` |
| Onboarding, Blåløypa, tenant-konsept, navnekonvensjoner, ingress, miljøer | `SKILL.md` |
| Plattformarkitektur, Flux, Crossplane, OCI-flyt, tenant-bootstrap | `references/platform-architecture.md` |
| Kyverno-policier, mutating/validating webhooks | `references/kyverno-policies.md` |
| Domener, TLS, ingress, hostnames, nettverksregler | `references/hostnames-and-networking.md` |
| WebApp CRD (legacy), CSI driver, migrering | `references/legacy-webapp-csi.md` |

---

## Routing-regler (felles for begge moduser)

- En kildefil kan berøre flere målfiler, men hvert faktum fra den har én kanonisk fil: den første i listen, med mindre raden sier annet. Se «Kanonisk plassering for tverrgående fakta» over.
- Uklar mapping → `VURDER`-kategori i endringsplanen.
- Nye emner som ikke passer eksisterende filer → foreslå ny fil med `ny-fil`-flagg.
- Filer i docs-repo som ikke matcher noen rad → vurder om emnet passer en eksisterende målfil eller trenger ny fil.
- Routing-tabellen er et startpunkt, ikke en tvangstrøye. Foreslå den plasseringen som gir best struktur.
- Nye referansefiler kan opprettes for ethvert emneområde som ikke passer naturlig inn i eksisterende filer.

## Vedlikehold av tabellen

Tabellen skal holdes i synk med virkeligheten i samme kjøring som avviket oppdages:

- Når en ny målfil opprettes i `plugins/skybert/skills/skybert/` (godkjent `ny-fil`-post) → legg til routing-rad(er) for kildene som ruter dit.
- Når kanonisk plassering for et tverrgående faktum endres (ny fil overtar tema) → oppdater tabellen «Kanonisk plassering for tverrgående fakta» og flytt/reduser innhold i andre filer i samme kjøring.
- Når dekningsmatrise A foreslår målfil for en udekket side → legg til routing-rad når forslaget godkjennes.
- Når en kildefil er flyttet/omdøpt i kilderepoene (compare viser removed+added) → oppdater raden, ikke la den peke på død sti.

Disse oppdateringene rapporteres som selvoppdaterings-poster i UPDATE-PLAN.md (se SKILL.md) og speiles til `.agents/skills/oppdater-skybert/`.
