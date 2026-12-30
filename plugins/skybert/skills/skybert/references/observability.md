# Observability

Hvert tenant-kluster kjører sin egen, komplette LGTM-stack: **Loki** (logger), **Mimir** (metrics) og **Grafana** (UI). **Tempo** (traces) er ikke bekreftet som tilgjengelig tenant-tjeneste — se [Tracing med Tempo](#tracing-med-tempo). **Alloy** kjører som DaemonSet på hvert kluster, samler tenantens applikasjonslogger og metrics og sender dem til Loki og Mimir i samme kluster. Grafana er inngangspunktet: Explore, Logs Drilldown, dashboards og alerts.

> Kilde: https://docs.sky.fhi.no/observability/ · https://docs.sky.fhi.no/internal/observability/alloy/

## Innhold

- [Logging med Loki](#logging-med-loki)
- [Metrics med Mimir](#metrics-med-mimir)
- [Tracing med Tempo](#tracing-med-tempo)
- [Grafana](#grafana)

---

## Logging med Loki

Applikasjoner logger til stdout/stderr. Alloy scraper container-loggene automatisk og setter labelene `namespace`, `pod`, `container`, `node_name` og `app` (hvis podden har en `app`-label). Loki fungerer best med strukturert JSON til stdout — da kan feltene parses ved spørring (`| json | level="error"`).

> Kilde: https://docs.sky.fhi.no/observability/logs/

### Logs Drilldown og nyttige labels

**Logs Drilldown** i Grafana gir label-basert navigasjon uten å skrive LogQL. Nyttige labels:

| Label | Typisk bruk |
|-------|-------------|
| `namespace` | `tn-<tenant>` — settes av Alloy på hver logglinje; må fortsatt angis i LogQL |
| `pod` | Isoler én pod |
| `container` | Filtrer mellom main-container og sidecars |
| `node_name` | Node-nivå feilsøking |

> Kilde: https://docs.sky.fhi.no/observability/logs/ · https://docs.sky.fhi.no/internal/observability/alloy/

### Loki multi-tenancy og isolasjon

Loki kjører med `auth_enabled: true`. Alloy setter Loki-tenant lik `namespace`-labelen på hver logglinje, og Grafana-datasourcen i tenantens org sender headeren `X-Scope-OrgID: tn-<tenant>` — du ser kun egne logger og trenger ikke konfigurere noe selv. Oppbevaring: 31 dager (`retention_period: 744h`).

Logger fra Envoy-podene til tenantens egen `fhinett`-Gateway havner i tenantens Loki-org: podene kjører i `envoy-gateway-system`, men Alloy skriver om `namespace`-labelen til Gatewayens namespace (pod-labelen `gateway.envoyproxy.io/owning-gateway-namespace`). Envoy-podene til de delte Gatewayene `helsenett` og `internett` eies av `envoy-gateway-system` og er ikke synlige for tenanten. Omskrivingen gjelder logger, ikke metrics.

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/loki/base/loki-18.7.6-values.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/grafana/datasource.sh · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/alloy/base/

### OTLP log ingestion (eksperimentelt)

OTLP log ingestion er ikke ferdig testet — kontakt plattformteamet før bruk.

Logger kan sendes direkte til Alloy via OpenTelemetry-SDK-er. Alloy beriker dem med Kubernetes-metadata (namespace, pod, container, node) og sender dem til Loki med samme namespace-routing som scrapede logger.

**Endepunkter (klusterinternt):**
- HTTP: `alloy.alloy.svc.cluster.local:4318`
- gRPC: `alloy.alloy.svc.cluster.local:4317`

Alloy-servicen har `internalTrafficPolicy: Local`: OTLP-trafikk havner på Alloy-instansen på *samme node* som workloaden, som er nødvendig for at `k8sattributes` skal kunne slå opp pod-metadata fra source-IP. Er den lokale instansen nede (f.eks. under rollout), feiler requesten. SDK-en må derfor konfigureres til å retry ved feil.

OTLP-logger får labelene `namespace`, `pod`, `container` og `node_name` fra podden som sender, og `job="otlp-push"`. Unngå å sette attributtene `namespace`, `pod`, `container`, `node_name`, `job`, `cluster` og `tenant`, og alt som begynner på `k8s.` eller `loki.`, i SDK-en: plattformen kan fjerne eller overskrive dem. Send fra en vanlig pod; en avsender som ikke kan knyttes til en pod (host network eller utenfor klusteret), kan miste loggene.

> Kilde: https://docs.sky.fhi.no/observability/logs/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/alloy/base/

## Metrics med Mimir

cAdvisor-metrics for containerne (CPU, minne) scrapes automatisk og kan spørres uten instrumentering, f.eks. `container_memory_working_set_bytes{namespace="tn-<tenant>"}`. Node-metrics samles inn, men har ingen `namespace`-label og ligger ikke i tenantens Mimir-org, selv om docs omtaler dem som spørrbare i Grafana. Applikasjonsmetrics scrapes når podden opt-er inn med Prometheus-annotasjoner (eller `metrics`-feltet i SkybertApp). Alloy oppdager annoterte pods og remote-writer til Mimir via `cortex-tenant`, som setter `X-Scope-OrgID` fra `namespace`-labelen på hver serie (normalt `tn-<tenant>`). Labelen beholdes på serien (`label_remove: false`). Metrics er spørrbare i Grafana etter et par minutter.

Sandbox- og testklusterne laster en annen Alloy-konfigurasjon enn prod-klusterne:

| | Sandbox og test | Prod |
|---|---|---|
| Serie uten `namespace`-label | Droppes før `cortex-tenant` | `cortex-tenant` bruker en eksplisitt `tenant`-label; mangler også den, havner serien i `cluster_metrics` — utenfor tenantens Grafana-org |
| PVC-bruk for monterte PVC-er: kapasitet, ledig og brukt plass i byte og inoder (`kubelet_volume_stats_*` med labelene `namespace` og `persistentvolumeclaim`) | I tenantens org | Samles ikke inn |
| Metrics via OTLP | Alloy er konfigurert til å ta dem imot — se [Metrics via OTLP](#metrics-via-otlp-sandbox-og-test) | Mottakeren har bare logg-utgang |

Ved scraping av annoterte tenant-pods setter Alloy labelene `namespace`, `pod` og `job` på seriene, og `app` når podden har en `app`-label (SkybertApp setter den). Ikke eksponer egne labels med disse navnene i appens metrics. En slik label kolliderer med plattformens og kan bli omdøpt til `exported_<navn>`; gi den et annet navn i appen i stedet for å bygge spørringer på `exported_*`.

> Kilde: https://docs.sky.fhi.no/observability/metrics/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/alloy/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/mimir/base/cortex-tenant-0.8.0-values.yaml

### Konfigurasjon

Eksponer et Prometheus-kompatibelt `/metrics`-endepunkt med et standard klientbibliotek, og legg annotasjonene på pod-template (`.spec.template.metadata.annotations`), ikke på Deployment-metadata:

| Annotation | Påkrevet | Default | Beskrivelse |
|------------|----------|---------|-------------|
| `prometheus.io/scrape` | Ja | — | `"true"` for å opt-in |
| `prometheus.io/port` | Ja | — | Port for `/metrics` |
| `prometheus.io/path` | Nei | `/metrics` | Path |
| `prometheus.io/scheme` | Nei | `http` | `http` eller `https` |

**SkybertApp-snarvei:** sett `metrics.port` (og evt. `path`/`scheme`) i SkybertApp-spec, så legger composition annotasjonene på pod-template. Se [SkybertApp CRD — Metrics](skybertapp-crd.md#metrics).

> Kilde: https://docs.sky.fhi.no/observability/metrics/ · https://docs.sky.fhi.no/internal/observability/alloy/

### Metrics via OTLP (sandbox og test)

Docs dokumenterer OTLP bare for logger. På sandbox- og testklusterne er Alloy også konfigurert til å ta imot metrics på de samme endepunktene (se [OTLP log ingestion](#otlp-log-ingestion-eksperimentelt)); på prod-klusterne har mottakeren bare logg-utgang. Konfigurasjonen gir seriene `namespace`, `pod`, `container` og `node_name` fra podden som sender, og `job="otlp-push"`, og ruter dem til tenantens Mimir-org på `namespace` som scrapede metrics. Verdier avsenderen selv setter for disse navnene, erstattes. Bruk Prometheus-annotasjonene for metrics som også skal finnes i prod.

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/alloy/base/config/12-otlp.alloy · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/alloy/

### Ressursanbefalinger i Grafana

VPA-anbefalingene leses i standard-dashboardet (**Tenant Overview**), tabellen **Request vs Recommendation** under *Resource requests*. Hvordan VPA-objektene opprettes, og at de aldri endrer pods, står i [Kyverno-policier — Ressursanbefalinger](kyverno-policies.md#ressursanbefalinger-goldilocks--vpa).

- Én rad per `workload · container`. SkybertApp-rader bruker det composede Deployment-navnet (`<app>-deployment`); native sidecars er med; Jobs og CronJobs har ikke VPA-target.
- `CPU/Mem vs target` er `request ÷ recommendation × 100` (100 % = samsvar; manglende requests vises som `No request`). `current` er request på kjørende pod, `rec` er VPA-target.
- Recommenderen går ikke under **15 millicores / 100 MB** — en ny eller lite belastet tjeneste ligger på gulvene til den har sett reell last.
- Anbefalt praksis: start med SkybertApp-defaults (`150m` / `256Mi`), kjør minst en uke under forventet last, og sett deretter `spec.resources` i Git til targetet (Flux applyer). VPA øker memory-anbefalingen betydelig etter OOM-kill.

Bakgrunn: recommenderen er konfigurert til å lese bruks-historikk fra Mimir-orgen `cluster_metrics`, mens Grafana-tabellen leser VPA-gauges fra kube-state-metrics i tenant-orgen. Alloy skriver cAdvisor-metrics til `cluster_metrics` på prod-klusterne. Alloy-konfigurasjonen på sandbox- og testklusterne har ingen skriver til den orgen, selv om docs beskriver dual-write uten å skille mellom klustere.

> Kilde: https://docs.sky.fhi.no/workloads/resource-sizing/ · https://docs.sky.fhi.no/internal/observability/vpa/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/goldilocks/base/goldilocks-10.4.1-values.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/alloy/base/

### Kyverno PolicyReport som metrics

kube-state-metrics eksponerer Kyverno `PolicyReport` til Mimir via CustomResourceState:

- `kube_policyreport_summary` — antall per result (`pass`, `fail`, `warn`, `error`, `skip`)
- `kube_policyreport_result_info` — én serie per resultat, med labels `policy`, `rule`, `result`, `severity`, `category` og `message`

Filtrer tenant-visninger med `namespace=~"tn-.*"`. Dette gjør policy-funn (f.eks. `resource-limits`- og `recommend-network-policy`-audits) synlige i Grafana uten kubectl.

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/kube-state-metrics/base/kube-state-metrics-9.0.0-values.yaml

### Custom-metrics-HPA (planlagt)

Plattformteamet planlegger autoskalering på egne metrics (request rate, kø-dybde, latens) med KEDA. Meld behov i `#ext-fhi-skybert`.

> Kilde: https://docs.sky.fhi.no/observability/metrics/

### Sentral plattformoversikt (internt)

Alloy på sandbox- og testklusterne sender i tillegg et utvalg metrics til plattformteamets sentrale kluster `aks-mgmt-01`, for å oppdage problemer på tvers av klustere. Utvalget dekker også `tn-*`-namespaces: cAdvisor (CPU, throttling, working set, nettverksbytes), kube-state-metrics (pod-, workload- og PVC-status, `kube_policyreport_summary`), PVC-bruk fra kubelet, `flux_resource_info` og `trivy_image_vulnerabilities`. Logger fra `tn-*` og metrics som scrapes fra tenantens egne pods, sendes ikke dit. Alloy på prod-klusterne sender ingenting dit.

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/alloy/base/config/85-sink-mgmt.alloy · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/alloy/base/config/50-routes.alloy

## Tracing med Tempo

Distribuert tracing via **Tempo** er ikke bekreftet som tilgjengelig tenant-tjeneste: docs merker den som ikke tilgjengelig, og infra har Tempo-manifester bare for ops-test. Instrumenter gjerne appen med OpenTelemetry (auto-instrumentering for ASP.NET, Spring Boot, Flask m.fl.), men ikke regn med at traces kan leses. Er tracing viktig for teamet, si fra i `#ext-fhi-skybert`.

> Kilde: https://docs.sky.fhi.no/observability/tracing/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/tempo/

## Grafana

Hvert tenant-kluster har sin egen Grafana-instans, eksponert via plattformens `fhinett`-Gateway i `skybert-system` på klusterets `.skybert`-sone (se [Fhinett-hostnavn](hostnames-and-networking.md#fhinett-hostnavn-beta)). Ops-test og Norsyss deler sone med sandbox og gul prod og har derfor `ops`/`norsyss` i navnet:

| Kluster | Grafana-URL |
|---------|-------------|
| aks-sandbox-02 | `https://grafana-02.sandbox.skybert` |
| aks-ops-test-02 | `https://grafana-ops-02.sandbox.skybert` |
| aks-green-test-02 | `https://grafana-02.greentest.skybert` |
| aks-green-prod-03 | `https://grafana-03.green.skybert` |
| aks-yellow-test-03 | `https://grafana-03.yellowtest.skybert` |
| aks-yellow-prod-02 | `https://grafana-02.yellow.skybert` |
| aks-norsyss-prod-02 | `https://grafana-norsyss-02.yellow.skybert` |
| aks-red-test-02 | `https://grafana-02.redtest.skybert` (kun nåbar fra secure zone) |
| aks-red-prod-02 | `https://grafana-02.red.skybert` (kun nåbar fra secure zone) |

Docs viser de samme `.skybert`-adressene, med to avvik: `grafana-02.green.skybert` for grønn prod (infra: `grafana-03`) og klusternavnet `aks-red-prod-01` (infra: `aks-red-prod-02`). Tabellen følger infra.

Du logger inn med FHI-bruker (Entra ID) og lander i Grafana-organisasjonen som tilhører tenanten. Alerts settes opp av tenanten selv i egen org. Se [Varsling fra GitOps](#varsling-fra-gitops) for maler, kontaktpunkter og regler.

> Kilde: https://docs.sky.fhi.no/observability/grafana/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/grafana/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/fhinett.sh

### Grafana multi-tenancy

Plattformen oppretter ved onboarding (`ska tenant bootstrap grafana`) én **Grafana-organisasjon per tenant per kluster**, med:
- **Loki-datasource** og **Mimir-datasource** scopet til `tn-<tenant>` via `X-Scope-OrgID` — kun egne logger og metrics er synlige
- Entra-gruppe → org-mapping (patchet inn per kluster i `infra/grafana/<cluster>/patch-orgs.yaml`)

Målklustere er de tenanten er rullet ut på (utledet fra `tenants/<tenant>/<cluster>/`), eller de plattformteamet angir eksplisitt.

> Kilde: https://docs.sky.fhi.no/internal/managing-tenants/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/scripts/lib/grafana/

### Standard-dashboard

Grafana er forhåndskonfigurert med et standard-dashboard (**Tenant Overview**) fra plattformteamet. Det dekker workload health, Flux, ressursbruk, logger og **Request vs Recommendation**-tabellen (se [Ressursanbefalinger i Grafana](#ressursanbefalinger-i-grafana)). Dashboardet kan bli oppdatert når som helst — endringer du gjør i det via web-UI kan bli overskrevet. Vil du tilpasse det, kopier det til et eget dashboard. Dashboards teamet skal beholde over tid bør eksporteres til JSON og forvaltes via ConfigMap-flyten under.

> Kilde: https://docs.sky.fhi.no/observability/grafana/

### Dashboards fra GitOps (ConfigMap)

Legg en `ConfigMap` med dashboardet i GitOps-repoet. Flux oppretter den i `tn-<tenant>`. `grafana-syncer` finner organisasjonen fra navnet (`tn-my-tenant` → `My Tenant`) og oppretter eller oppdaterer dashboardet. Synkronisering venter til organisasjonen finnes.

| Krav | Detalj |
|------|--------|
| **Label (påkrevd)** | `skybert.fhi.no/grafana-dashboard: "true"` (kun ConfigMaps som matcher label-selektoren synkes) |
| **Data-nøkkel (påkrevd)** | Nøyaktig `json` under `data:` (ren tekst). `binaryData` brukes ikke. |

Bruk en stabil `uid`. `data.json` kan være en klassisk dashboard-modell med `title` eller `panels` eller begge, eller en lagringsforespørsel med `{"dashboard": {...}, "folderUid": "..."}`. Synceren utelater `id` og `version` før den skriver til Grafana.

| Annotasjon (valgfri) | Funksjon |
|----------------------|----------|
| `skybert.fhi.no/grafana-folder` | Sikrer at en mappe med gitt tittel finnes og lagrer dashboardet der. Verdien trimmes, maks 100 tegn, og saneres til `[a-zA-Z0-9 _\-.]`. En gyldig mappeannotasjon overstyrer `folderUid`. |
| `skybert.fhi.no/grafana-dashboard-org-home` | `true`, `1` eller `yes` gjør dashboardet til organisasjonens startside. Bruk på høyst ett dashboard. Docs sier at øvrige innstillinger beholdes. Synceren erstatter imidlertid objektet med bare `homeDashboardUID` i `spec`, og README advarer om at tema og tidssone kan bli nullstilt. Kontroller begge etterpå. |

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-service-overview
  namespace: tn-<tenant>
  labels:
    skybert.fhi.no/grafana-dashboard: "true"
data:
  json: |
    {
      "title": "My service overview",
      "uid": "<tenant>-service-overview",
      "schemaVersion": 39,
      "panels": []
    }
```

Maksimal størrelse på `data.json` for dashboards er **900 000 byte** i UTF-8. Kontakt `#ext-fhi-skybert` ved behov for større dashboards. Se [synkronisering og feil](#synkronisering-og-feil) for resynkronisering, sletting og målinger.

> Kilde: https://docs.sky.fhi.no/observability/grafana/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/grafana/base/grafana-syncer.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/utils/grafana-syncer/README.md · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/utils/grafana-syncer/internal/grafana/dashboards.go

### Varsling fra GitOps

**Eksperimentelt.** Gi plattformteamet beskjed før bruk. Legg objektene i `tn-<tenant>`.

| Objekt | Label | Data |
|---|---|---|
| Varslingsmal (`ConfigMap`) | `skybert.fhi.no/grafana-notification-template: "true"` | `data.json` med gruppenavnet `name` og `content` med én eller flere Go-`define`-blokker. |
| Kontaktpunkt (`Secret`) | `skybert.fhi.no/grafana-notification-channel: "true"` | `data.url` inneholder webhook-URL-en. |
| Regelgruppe (`ConfigMap`) | `skybert.fhi.no/grafana-alert-rule: "true"` | `data.json` med `apiVersion` og nøyaktig én gruppe i `groups`. |

**Kontaktpunkt.** Lagre webhook-URL-en i Key Vault og bruk [ExternalSecret](secrets.md). Legg labelen og annotasjonene under `spec.target.template.metadata` slik at de havner på den ferdige Secret-en. Hold URL-en utenfor Git.

| Annotasjon på Secret | Påkrevd | Verdi |
|---|---|---|
| `skybert.fhi.no/grafana-channel-type` | Ja | `teams` eller `slack` |
| `skybert.fhi.no/grafana-channel-name` | Ja | Tittelen på kontaktpunktet. Bruk samme verdi i regelens `notification_settings.receiver`. |
| `skybert.fhi.no/grafana-template-title` | Nei | Navnet i `define` for tittelen |
| `skybert.fhi.no/grafana-template-message` | Nei | Navnet i `define` for meldingsteksten |

**Regelgruppe.** Eksporter én regelgruppe som JSON fra Grafana i riktig organisasjon og kluster. Gruppen krever `name`, `interval` (f.eks. `1m`), en ikke-tom `rules`-liste og `folder` med mindre du angir `skybert.fhi.no/grafana-folder` på ConfigMap-en. Annotasjonen har forrang.

Loki og Mimir har miljøspesifikke datasource-UID-er som synceren viderefører. `orgID` og `orgId` ignoreres. Bruk en tidsserie for Loki-varsler. Hver regel må ha en `uid` på 1–40 tegn (A–Z, a–z, 0–9, `-` eller `_`). Én ugyldig UID gjør hele gruppen ugyldig.

Én ConfigMap erstatter hele regelgruppen. Hold reglene pauset med `isPaused: true` til du har prøvd **Test** på kontaktpunktet i Grafana. En avvist synkronisering lar forrige gruppe stå.

> Kilde: https://docs.sky.fhi.no/observability/grafana/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/utils/grafana-syncer/README.md · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/grafana/base/grafana-syncer.yaml

### Synkronisering og feil

`grafana-syncer` bruker GitOps-objektene på nytt hvert femte minutt. Endringer i Grafana kan da bli overskrevet. Fjerning av label, ConfigMap eller Secret sletter ikke Grafana-objektet. Nye navn på malgrupper eller kontaktpunkter oppretter nye objekter. Fjern foreldreløse objekter manuelt i Grafana.

Ved feil, se **Failed Grafana object syncs** i **Tenant Overview** og hendelsen `SyncFailed` på objektet i Kubernetes. Kontroller manglende referanser mellom mal, kontaktpunkt og regel. Synceren prøver igjen ved neste synkronisering.

- `syncer_failed_objects{kind,namespace,name}` er 1 ved varig feil og forsvinner ved vellykket synkronisering eller sletting av kildeobjektet.
- `syncer_objects{kind,namespace}` teller `dashboard`, `template`, `channel` og `alertrule` omtrent hvert minutt. `syncer_dashboard_configmaps` teller de samme dashboardene og skal ikke summeres med dem. `syncer_malformed_dashboard_configmaps` viser lokale valideringsfeil for dashboards.

> Kilde: https://docs.sky.fhi.no/observability/grafana/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/utils/grafana-syncer/README.md · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/grafana-default-dashboard.json
