# SkybertApp CRD-spesifikasjon

Kanonisk feltreferanse for `SkybertApp`, med genererte ressurser og navnekonvensjoner. API-et er beta (`skybert-beta.fhi.no/v1beta1`, Gateway API og `network`-felt), eneste SkybertApp-XRD på plattformen. Feltene er verifisert mot XRD-en og compositionen i infra-repoet; docs-siden er sekundær der de avviker.

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/crossplane/base/

## Innhold

- [API](#api)
- [Quick Start](#quick-start)
- [Spec Reference](#spec-reference)
- [Generated Resources](#generated-resources)
- [Beta (Gateway API)](#beta-gateway-api)

---

## API

```yaml
apiVersion: skybert-beta.fhi.no/v1beta1
kind: SkybertApp
```

Namespaced Crossplane XRD (`skybertapps.skybert-beta.fhi.no`), servert på tenant-klusterne og eneste XRD i `infra/crossplane/base/xrds/`. Alpha (`skybert.fhi.no/v1alpha1`) og WebApp (`skybert.fhi.no/v1`) har ingen XRD; konvertering står i [Beta (Gateway API)](#beta-gateway-api) og [Legacy](legacy-webapp-csi.md).

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/crossplane/base/xrds/

## Quick Start

```yaml
apiVersion: skybert-beta.fhi.no/v1beta1
kind: SkybertApp
metadata:
  name: myapp
  namespace: tn-mytenant
spec:
  network: fhinett
  image:
    repository: crfhiskybert.azurecr.io/mytenant/myapp
    tag: v1.0.0
```

`network` er `fhinett`, `helsenett` eller `internett`. XRD-en har default `fhinett`, mens docs kaller feltet påkrevd; sett det alltid eksplisitt. Uten `hostname` rendres verken Service, ListenerSet eller HTTPRoute. `fhinett`-hostnavn bruker normalt klusterets `.skybert`-ending; et bart `.skybert` er feil og publiseres ikke i DNS. Offentlige plattformdomener er tillatt på `fhinett`, men frarådet: se [Fhinett-hostnavn](hostnames-and-networking.md#fhinett-hostnavn-beta).

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/xrds/skybertapp-beta.yaml

## Spec Reference

### Container

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `image.repository` | string | **påkrevet** | Container image repository |
| `image.tag` | string | **påkrevet** | Container image tag |
| `port` | integer | `8080` | Port applikasjonen lytter på |
| `command` | string[] | — | Overstyr container-kommando |
| `args` | string[] | — | Argumenter til kommandoen (sendes etter `command`) |
| `resources.cpu` | string | `150m` | CPU request — **ingen CPU-limit** settes; containeren kan burste på ledig CPU. Scheduleren pakker noder etter requesten. Se [Ressursanbefalinger i Grafana](observability.md#ressursanbefalinger-i-grafana) |
| `resources.memory` | string | `256Mi` | Memory request **og** limit (samme verdi) — cgroupen OOM-killer containeren på limit |
| `readOnlyRootFilesystem` | boolean | `false` | Monter root-filsystem som read-only |
| `writableDirs` | string[] | — | Kataloger montert som skrivbare emptyDir-volumer |

Compositionen setter i tillegg fast `allowPrivilegeEscalation: false` og `capabilities.drop: [ALL]`
på alle containere, og `runAsNonRoot: true`, `runAsUser`/`runAsGroup`/`fsGroup: 1000` og
`seccompProfile: RuntimeDefault` på poden. Imaget må derfor kunne kjøre som UID 1000.

> Kilde: https://docs.sky.fhi.no/workloads/resource-sizing/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml

### Scaling

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `replicas` | integer | `1` | Antall pod-replikaer |
| `autoscaling.minReplicas` | integer | `1` | Minimum replikaer for HPA |
| `autoscaling.maxReplicas` | integer | `5` | Maksimum replikaer for HPA |
| `autoscaling.targetCPU` | integer | `80` | Mål-CPU-utnyttelse % |
| `autoscaling.targetMemory` | integer | `80` | Mål-minneutnyttelse % |

Å spesifisere `autoscaling` aktiverer HPA. Da utelater compositionen `replicas` fra Deployment-en,
slik at HPA-en eier replikatallet og `spec.replicas` ignoreres. Uten `autoscaling` brukes
`spec.replicas` som den står, også `0`.

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml

### Status og scale-subresource

XRD-en eksponerer `/scale` og et `status`-objekt:

| Felt | Type | Beskrivelse |
|------|------|-------------|
| `status.replicas` | integer | Observert `status.replicas` fra den genererte Deployment-en (alle replikaer, ikke bare Ready) |
| `status.labelSelector` | string | `skybert-beta.fhi.no/skybertapp=<navn>` — selector som matcher app-podene |

`kubectl get skybertapp` viser kolonnene **DESIRED** (`.spec.replicas`) og **CURRENT** (`.status.replicas`).
Scale-subresourcen mapper `.spec.replicas` ↔ `.status.replicas` med `.status.labelSelector`, slik at
autoskalerere kan peke `targetRef` rett på SkybertApp-ressursen — plattformens VPA gjør det. Se
[Ressursanbefalinger (Goldilocks / VPA)](kyverno-policies.md#ressursanbefalinger-goldilocks--vpa).

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/xrds/skybertapp-beta.yaml

### Health Probes

Ingen probes er påkrevd; hver probe som oppgis krever `path`.

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `probes.liveness.path` | string | **påkrevet** | HTTP path; restarter container ved failure |
| `probes.liveness.port` | integer | `spec.port` | Port for liveness-probe |
| `probes.liveness.initialDelaySeconds` | integer | `10` | Forsinkelse før første probe |
| `probes.liveness.periodSeconds` | integer | `10` | Sjekkintervall |
| `probes.liveness.timeoutSeconds` | integer | `3` | Probe-timeout |
| `probes.liveness.failureThreshold` | integer | `3` | Påfølgende feil før restart |
| `probes.readiness.path` | string | **påkrevet** | HTTP path; fjerner pod fra service-endpoints ved failure |
| `probes.readiness.port` | integer | `spec.port` | Port for readiness-probe |
| `probes.readiness.initialDelaySeconds` | integer | `5` | Forsinkelse |
| `probes.readiness.periodSeconds` | integer | `3` | Sjekkintervall |
| `probes.readiness.timeoutSeconds` | integer | `2` | Probe-timeout |
| `probes.readiness.failureThreshold` | integer | `2` | Påfølgende feil før fjerning |
| `probes.startup.path` | string | **påkrevet** | HTTP path under oppstart; gates liveness/readiness |
| `probes.startup.port` | integer | `spec.port` | Port for startup-probe |
| `probes.startup.initialDelaySeconds` | integer | `0` | Forsinkelse |
| `probes.startup.periodSeconds` | integer | `5` | Sjekkintervall |
| `probes.startup.timeoutSeconds` | integer | `3` | Probe-timeout |
| `probes.startup.failureThreshold` | integer | `60` | Påfølgende feil før oppstart anses feilet (60×5s = 300s) |

```yaml
probes:
  liveness:
    path: /health/live
  readiness:
    path: /health/ready
  startup:
    path: /health/startup
    failureThreshold: 60
```

For docs' .NET Health Checks-mønster, se [Health probes i .NET-apper](configuration.md#health-probes-i-net-apper).

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/xrds/skybertapp-beta.yaml

### Pod Disruption Budget

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `podDisruptionBudget.enabled` | boolean | auto | Eksplisitt aktiver/deaktiver PDB |
| `podDisruptionBudget.minAvailable` | int eller "X%" | `"33%"` | Minimum tilgjengelige pods under voluntary disruptions |
| `podDisruptionBudget.maxUnavailable` | int eller "X%" | — | Maksimum utilgjengelige pods |

PDB opprettes automatisk når `replicas > 1` eller `autoscaling.minReplicas > 1`, med mindre
`enabled` er satt eksplisitt. Sett bare ett av `minAvailable` og `maxUnavailable`: schemaet stopper ikke
begge, men da bruker compositionen `maxUnavailable` og ignorerer `minAvailable`. `maxUnavailable: 0`
rendres som satt og tillater ingen frivillige avbrudd; `minAvailable: 0` tolkes som «ikke satt» og gir `"33%"`.

Heltall og prosent rendres begge riktig: compositionen skriver verdien med `toJson`, så
`minAvailable: 2` blir tallet `2` og `"50%"` en streng.

```yaml
replicas: 3
podDisruptionBudget:
  minAvailable: "33%"
```

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml

### Networking

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `network` | string | `fhinett` | `fhinett`, `helsenett` eller `internett` — hvilken Gateway `ListenerSet`-en knyttes til. Docs kaller feltet påkrevd; sett det eksplisitt |
| `hostname` | string | `""` | Hostname å eksponere via Gateway API (aktiverer Service, ListenerSet og HTTPRoute) |
| `needsApiserver` | boolean | `false` | Rød sone: setter pod-labelen `skybert.fhi.no/needs-apiserver: "true"` på pod-template |
| `needsEntraLogin` | boolean | `false` | Rød sone: setter pod-labelen `skybert.fhi.no/needs-entra-login: "true"` på pod-template |

`fhinett` holder tjenesten internt i FHI/NIPH; `helsenett` og `internett` publiseres via plattformens offentlige domener.

Støttede domener: `fhinett` bruker normalt klusterets `.skybert`-ending (tabell: [Fhinett-hostnavn](hostnames-and-networking.md#fhinett-hostnavn-beta)); `helsenett` og `internett` bruker `*.skytest.fhi.no` (test) eller `*.sky.fhi.no` (produksjon).
Compositionen velger cert-manager-issuer bare ut fra hostnavnet, ikke `network`: `.skybert` → `local-issuer`, `.skytest.fhi.no` → `skytest-fhi-letsencrypt-azuredns-issuer`, `sky.fhi.no` → `sky-fhi-letsencrypt-azuredns-issuer`, og alt annet feiler. Et `.skybert`-navn fra feil kluster rendres derfor uten feil, men publiseres ikke i DNS. TLS-sertifikat provisjoneres automatisk. Se [Hostnavn og nettverk](hostnames-and-networking.md).

`needsApiserver` og `needsEntraLogin` setter bare pod-labelen. Åpningen krever også samme label på namespacet, som plattformteamet setter, og policyene finnes bare på rød. Hva de åpner, og hvordan labelene leses, står i [Rød sone](hostnames-and-networking.md#rød-sone).

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://docs.sky.fhi.no/miscellaneous/domains/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/xrds/skybertapp-beta.yaml

### Metrics

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `metrics.port` | integer | **påkrevet** | Port `/metrics` lytter på |
| `metrics.path` | string | `/metrics` | Path til metrics-endepunkt |
| `metrics.scheme` | string | `http` | `http` eller `https` |

Når `metrics` er satt, legger compositionen `prometheus.io/scrape: "true"`, `prometheus.io/port`
og ev. `prometheus.io/path`/`prometheus.io/scheme` på pod-template. Seriene rutes til tenantens
Mimir-org av `cortex-tenant` (på `namespace`-labelen). I Grafana finner du appens metrics ved å
filtrere på labelen `app=<metadata.name>`. Eksponerer appen selv en label med navnet `app`, kan
filteret bomme — se [Metrics med Mimir](observability.md#metrics-med-mimir).

```yaml
metrics:
  port: 9090
```

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/mimir/base/cortex-tenant-0.8.0-values.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/alloy/

### Configuration

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `config` | map[string]string | — | Nøkkel-verdi-par for konfigurasjon; verdiene må være strenger — sett tall og booleans i anførselstegn (`PORT: "8080"`, `ENABLED: "true"`) |

Config-verdier monteres som filer i `/config` og injiseres som miljøvariabler i alle containere
(hovedcontainer, init og sidecar).

```yaml
config:
  LOG_LEVEL: info
  API_URL: https://api.example.com
  config.json: |
    {
      "setting": "value"
    }
```

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/xrds/skybertapp-beta.yaml

### Secrets

Secrets hentes fra Azure Key Vault via ExternalSecret (ESO) med Workload Identity og monteres
automatisk i alle containere.

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `secrets[].vault` | string | **påkrevet** | Azure Key Vault-navn |
| `secrets[].keys` | array | **påkrevet** | Nøkler å hente fra vault |
| `secrets[].keys[].remote` | string | **påkrevet** | Nøkkelnavn i Azure Key Vault |
| `secrets[].keys[].local` | string | samme som `remote` | Nøkkelnavn i Kubernetes secret |
| `secrets[].keys[].property` | string | — | JSON-egenskap å ekstrahere |
| `secrets[].name` | string | `<vault-lowercase>-secret-<index>-<app-navn>` | Kubernetes secret-navn |
| `secrets[].mountAsFiles` | boolean | `true` | Monter som filer |
| `secrets[].mountAsEnv` | boolean | `false` | Injiser som miljøvariabler |
| `secrets[].mountPath` | string | `"/secrets/<secret name>"` | Filmonteringsbane |
| `secrets[].secretType` | string | `Opaque` | Kubernetes secret type |
| `secrets[].labels` | object | — | Ekstra labels på secret |
| `secrets[].annotations` | object | — | Ekstra annotations på secret |

```yaml
secrets:
- vault: my-keyvault
  keys:
  - remote: database-password
    local: DB_PASSWORD
  - remote: api-key
  mountAsEnv: true
  mountPath: /secrets/db
```

Docs-tabellen oppgir standardnavnet uten `-<app-navn>`-suffiks; compositionen er autoritativ.
Refererer andre ressurser til secreten, sett `secrets[].name` eksplisitt. Se [Secrets-mønstre](secrets.md).

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml

### Init Containers

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `initContainers[].name` | string | **påkrevet** | Container-navn |
| `initContainers[].image.repository` | string | **påkrevet** | Image repository |
| `initContainers[].image.tag` | string | **påkrevet** | Image tag |
| `initContainers[].command` | string[] | — | Kommando å kjøre |
| `initContainers[].args` | string[] | — | Argumenter til kommandoen |
| `initContainers[].resources.cpu` | string | `150m` | CPU request |
| `initContainers[].resources.memory` | string | `256Mi` | Memory request/limit |
| `initContainers[].readOnlyRootFilesystem` | boolean | `false` | Read-only root filesystem |
| `initContainers[].writableDirs` | string[] | — | Skrivbare emptyDir-monteringer |

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/xrds/skybertapp-beta.yaml

### Sidecar Containers

| Felt | Type | Standard | Beskrivelse |
|------|------|----------|-------------|
| `sidecarContainers[].name` | string | **påkrevet** | Container-navn |
| `sidecarContainers[].image.repository` | string | **påkrevet** | Image repository |
| `sidecarContainers[].image.tag` | string | **påkrevet** | Image tag |
| `sidecarContainers[].command` | string[] | — | Kommando å kjøre |
| `sidecarContainers[].args` | string[] | — | Argumenter til kommandoen |
| `sidecarContainers[].resources.cpu` | string | `150m` | CPU request |
| `sidecarContainers[].resources.memory` | string | `256Mi` | Memory request/limit |
| `sidecarContainers[].readOnlyRootFilesystem` | boolean | `false` | Read-only root filesystem |
| `sidecarContainers[].writableDirs` | string[] | — | Skrivbare emptyDir-monteringer |

Sidecars rendres alltid under `initContainers` med `restartPolicy: Always` (native sidecar), etter eventuelle `initContainers[]` — også når `initContainers` ikke er angitt.

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml

## Generated Resources

| Ressurs | Navn | Opprettes når |
|---------|------|---------------|
| Deployment | `<name>-deployment` (hovedcontainer `<name>-main`) | Alltid |
| Service (ClusterIP) | `<name>-svc` | `hostname` er satt |
| ListenerSet | `listenerset-gw-<name>-<network>` (TLS-secret `gw-<name>-<network>-tls`) | `hostname` er satt |
| HTTPRoute | `<name>-httproute-gw-<network>` | `hostname` er satt |
| ConfigMap | `<name>-config` | `config` er satt |
| HorizontalPodAutoscaler | `<name>-hpa` | `autoscaling` er satt |
| PodDisruptionBudget | `<name>-pdb` | Se [Pod Disruption Budget](#pod-disruption-budget) |
| SecretStore | `<vault-lowercase>-<name>` | Én per unik vault i `secrets[]` |
| ExternalSecret | `<vault-lowercase>-es-<index>-<name>` | Én per element i `secrets[]` |
| Secret (fra ExternalSecret) | `<vault-lowercase>-secret-<index>-<name>` (eller `secrets[].name`) | Én per element i `secrets[]` |

`<name>` er `metadata.name` på SkybertApp-en. Deployment, Service og PDB bruker labelen
`skybert-beta.fhi.no/skybertapp: <name>` som selector; podene får i tillegg `app: <name>`. Pod-template får
`azure.workload.identity/use: "true"` og `serviceAccountName: <tenant>-azure`; service accounten
provisjoneres av tenant-bootstrap, ikke av SkybertApp — se
[Azure Workload Identity](security.md#azure-workload-identity).

For å se manifestene en konkret SkybertApp rendrer til, uten kluster-tilgang, se
[SkybertApp rendering](skybertapp-render.md).

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml

## Beta (Gateway API)

SkybertApp rendrer `ListenerSet` + `HTTPRoute` mot Gateway API. ListenerSet-en har én listener, `https` (HTTPS/443, TLS Terminate, `allowedRoutes: Same`), og HTTPRoute-en matcher `PathPrefix /` på hostnavnet; bruk `sectionName: https` når en policy skal treffe listeneren. Gatewayen er tenantens egen i `tn-<tenant>` for `fhinett` og delt i `envoy-gateway-system` for `helsenett`/`internett`. Rød får aldri `internett`-Gateway, og Norsyss trenger den ikke — se [Gateway API](hostnames-and-networking.md#ingress-nginx-og-gateway-api-envoy-gateway). Docs anbefaler klusterets `.skybert`-ending for `fhinett` (se [Fhinett-hostnavn](hostnames-and-networking.md#fhinett-hostnavn-beta)), `*.skytest.fhi.no`/`*.sky.fhi.no` for `helsenett` og `internett`, og WAF i hvert fall for `internett` og `helsenett` ([WAF](waf.md)). Goldilocks har lesetilgang til SkybertApps slik at VPA kan peke på dem.

**Konvertere et alpha-manifest.** Kjører appen fortsatt fra alpha-manifestet, oppretter byttet nye ressurser og ny front-end-adresse. Docs ber teamet regne med nedetid: legg byttet til et tidspunkt der kort nedetid er akseptabelt, og følg DNS og trafikk til det er ferdig. `skybert.fhi.no/v1alpha1` har ingen XRD; et slikt manifest konverteres ved å endre `apiVersion` til `skybert-beta.fhi.no/v1beta1`, sette `spec.network` og beholde `metadata.name`. Øvrige felt er de samme. Ressursene får nye navn og ny front-end:

| | Alpha-manifest | Beta |
|---|---|---|
| Eksponering | Ingress `<name>-ingress` (nginx, TLS-secret `<name>-tls`) | ListenerSet `listenerset-gw-<name>-<network>` (TLS-secret `gw-<name>-<network>-tls`) + HTTPRoute `<name>-httproute-gw-<network>` |
| Issuer etter hostnavn | `skytest.fhi.no`, `fhi-k8s.com`, `sky.fhi.no` | `.skybert` → `local-issuer`, `.skytest.fhi.no`, `sky.fhi.no`; andre feiler |
| Selector-label | `skybert.fhi.no/webapp: <name>` | `skybert-beta.fhi.no/skybertapp: <name>` |

Pod-labelen `app: <name>` er uendret. Med `fhinett` er front-enden tenantens `fhinett`-Gateway (`kubectl get gateway fhinett -n tn-<tenant>`), ikke den delte ingress-VIP-en. Bruk flambert-navnet `<prefiks>-tn-<tenant>.ingress.flambert` i brannmuråpninger — se [Gateway API](hostnames-and-networking.md#ingress-nginx-og-gateway-api-envoy-gateway); ruten lages av plattformen, ikke av SkybertApp. Etter byttet: sjekk at Deployment er frisk, at hostnavnet resolver til ny adresse (kan ta flere minutter) og at trafikken når appen fra alle kilder. external-dns rydder av og til ikke bort gamle records ved IP-bytte; meld fra på `#ext-fhi-skybert` hvis DNS ikke er oppdatert etter 10–15 minutter.

> **Operasjonell antakelse:** Alpha-kolonnen er lest fra alpha-compositionen. Den er fjernet fra `main` i [PR 1462](https://github.com/FHISkybert/Fhi.Skybert.Infra/pull/1462/files), men finnes på commit-en før: [skybertapp-alpha.yaml](https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/bbb09ff3e89d3622a80358582ae6f4f2073c902c/infra/crossplane/base/compositions/skybertapp-alpha.yaml).

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/migrate-alpha-to-beta/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/xrds/skybertapp-beta.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/envoy/
