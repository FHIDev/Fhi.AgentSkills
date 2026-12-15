# Plattformarkitektur

Klusterliste og tilkobling: [kubectl-access](kubectl-access.md#tilgjengelige-klustere).

## Innhold

- [Teknologistakk](#teknologistakk)
- [Komponentkart for tenant-utviklere](#komponentkart-for-tenant-utviklere)
- [Flux GitOps](#flux-gitops)
- [Crossplane](#crossplane)
- [Tenant-bootstrap](#tenant-bootstrap)

---

## Teknologistakk

| Komponent | Teknologi | Rolle |
|-----------|-----------|-------|
| Container-orkestrering | Kubernetes (Azure Arc-connected) | Kjøremiljø |
| GitOps | Flux v2 (Flux Operator) | Deklarativ konfigurasjon |
| Infrastruktur som kode | Crossplane | CRD-er (SkybertApp) |
| Policy | Kyverno | Sikkerhetshåndhevelse — se [Kyverno-policier](kyverno-policies.md) |
| Ressursanbefalinger | Goldilocks + VPA (recommend-only, tenant-klusterne) | Se [Ressursanbefalinger](kyverno-policies.md#ressursanbefalinger-goldilocks--vpa) |
| Database | CloudNativePG + plugin-barman-cloud (tenant-klusterne) | Se [Persistence](persistence.md#cloudnativepg) |
| Cloud | Azure | Underliggende infrastruktur |
| Git | GitHub (FHIDev org) | Kildekode og CI/CD |
| Container registry | Azure Container Registry (`crfhiskybert.azurecr.io`) | Image- og GitOps-artifact-lagring |

> Kilde: https://docs.sky.fhi.no/explanations/under-the-hood/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/flux-system/base/kustomizations-infra/

## Komponentkart for tenant-utviklere

De fleste team trenger bare Git/GitOps, SkybertApp og Grafana i starten. Andre komponenter dukker opp som ressurser i namespace, events eller feilmeldinger:

| Komponent | Tenant-relevans |
|-----------|-----------------|
| Flux | GitOps-motoren som applyer tenantens manifester. Tenant-admin kan bruke Flux `Kustomization`, notifications (`Alert`/`Provider`) og Flux Web UI innen eget namespace. |
| External Secrets | Synker Azure Key Vault-secrets til Kubernetes `Secret`. SkybertApp oppretter `ExternalSecret`/`SecretStore` automatisk ved inline secrets. |
| cert-manager | Utsteder og fornyer TLS-sertifikater. Automatisk for SkybertApp-hostnames; avanserte oppsett kan bruke `Certificate`/`Issuer`. |
| Envoy Gateway / Gateway API | Kjører på tenant-klusterne. Hver tenant har en egen `fhinett`-Gateway i namespacet; `helsenett` og `internett` er delte. Tenanter bruker `ListenerSet` og `HTTPRoute` i eget namespace. SkybertApp rendrer `ListenerSet` + `HTTPRoute`. Se [Hostnavn og nettverk](hostnames-and-networking.md). |
| External DNS | Oppretter DNS-records for hostnames. Vanligvis usynlig. |
| Kyverno | Policy engine. Tenanter kan lese `PolicyReport`, men ikke endre cluster-policyer. |
| Goldilocks / VPA | Recommend-only; anbefalingene leses i Grafana. Se [Kyverno-policier](kyverno-policies.md#ressursanbefalinger-goldilocks--vpa). |
| CloudNativePG | PostgreSQL-operator på tenant-klusterne; tenanten administrerer namespaced CNPG- og barman-ressurser selv. Se [Persistence](persistence.md#cloudnativepg). |
| Grafana, Loki, Mimir, Alloy | Observability-stakk. Grafana er brukerflaten; Alloy samler telemetri. Se [Observability](observability.md). |
| Workload Identity | Passordløs Azure-autentisering. Automatisk for SkybertApp, via label for raw Deployments. Se [Sikkerhet](security.md#azure-workload-identity). |

Øvrige komponenter (Crossplane, Trust Manager, Reloader, Replicator, Trident, MetalLB, CSI-drivere, Metrics Server, kube-state-metrics) er plattformdrevne og konfigureres ikke av tenanter.

> Kilde: https://docs.sky.fhi.no/explanations/tools-and-components/

## Flux GitOps

Flux installeres og oppgraderes via Flux Operator med multi-tenancy aktivert. `FluxInstance`-ressursen (`infra/flux-system/base/flux-instance.yaml`) ligger i base-kustomizationen og gjelder alle klustere; `flux-system`-Kustomizationen har `dependsOn: flux-operator`. Flux Web UI er tilgjengelig på tenant-klusterne — se [Flux-verktøy](flux-tooling.md).

> Kilde: https://docs.sky.fhi.no/internal/flux/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/flux-system/base/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/flux-operator/

### Multi-tenancy lockdown

`FluxInstance` setter `cluster.multitenant: true` og `cluster.tenantDefaultServiceAccount: flux-reconciler`. Konsekvenser:

- Tenantens Flux Kustomizations kjører som ServiceAccount `flux-reconciler` i tenantens namespace. Tenanten kan ikke opprette ressurser i andre namespaces.
- Remote bases er deaktivert — all YAML må ligge i GitOps-repoet.
- Tenantens `OCIRepository` ligger i `tn-<tenant>`, sammen med Flux `Kustomization`. `sourceRef` bruker samme namespace; multi-tenancy sperrer referanser på tvers av namespaces.
- `source-controller` bruker controller-level Workload Identity mot ACR (ikke per-tenant identitet).

> Kilde: https://docs.sky.fhi.no/internal/flux/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/flux-system/base/flux-instance.yaml

### Rekonsilieringsintervall

- Tenantens Flux `Kustomization`: `interval: 2m`, `prune: true`, `force: true`, `serviceAccountName: flux-reconciler`.
- Tenantens `OCIRepository` (`tenants/<tenant>/base/oci-repository.yaml`): `interval: 3m0s`, `provider: azure`, `ref.tag: latest`.
- Verste fall fra `oci-push` er ferdig til endringen er applyet: inntil ~5 minutter (3 min før ny digest oppdages + 2 min før Kustomization applyer). Tenanten kan trigge rekonsiliering umiddelbart selv via Flux-dashboardet — se [Flux-verktøy](flux-tooling.md).

> Kilde: https://docs.sky.fhi.no/build/flux-dashboard/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/tenants/exempl/base/flux-kustomization.yaml

### HelmRepository og HelmRelease

Flux støtter HelmRepositories og HelmReleases, men plattformen anbefaler dem ikke:
1. Helm-releases pinner ikke alltid dependencies (ikke-deterministisk)
2. Flux gjenskaper ikke slettede ressurser fra HelmReleases

> Kilde: https://docs.sky.fhi.no/internal/flux/

## Crossplane

SkybertApp er én Crossplane CompositeResourceDefinition (XRD), `skybert-beta.fhi.no/v1beta1` (`skybertapp-beta.yaml`), med en Composition i pipeline-modus (`function-go-templating`). Begge ligger i `infra/crossplane/base/` og finnes på tenant-klusterne; se [SkybertApp CRD](skybertapp-crd.md). Tenanter bruker SkybertApp, ikke Crossplane direkte. Manifester med `skybert.fhi.no/v1alpha1` eller WebApp: se [Legacy](legacy-webapp-csi.md).

> Kilde: https://docs.sky.fhi.no/explanations/tools-and-components/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/crossplane/base/

### OCI-artifact flyt

```
GitOps-repo push (main) -> oci-push.yaml -> OCI-artifact -> ACR
                                                            |
Kluster <- Flux Kustomization <- OCIRepository (3m) <- ACR
```

- `oci-push.yaml` i GitOps-repoet pakker mappene `sandbox/`, `test/` og `prod/` (fast liste) til hver sin artifact `crfhiskybert.azurecr.io/<tenant>/gitops_<env>:latest`. Helm (`Chart.yaml`) og Kustomize (`kustomization.yaml`) rendres med `helm template`/`kustomize build` før pakking.
- Hvert kluster har sin `OCIRepository` per tenant som peker på artifacten for klusterets miljø (URL patches i `tenants/<tenant>/<cluster>/kustomization.yaml`).
- Plattformens egne artifacts (`infra`/`crds`/`tenants`) er Cosign-signert og verifiseres av source-controller (`matchOIDCIdentity`). Tenantens `OCIRepository` i `tenants/<tenant>/base/` har også `verify` med `provider: cosign`: issuer må være `token.actions.githubusercontent.com`, og subject må *begynne med* `https://github.com/FHIDev/Fhi.<Tenant>.GitOps`. Regexen har ingen grense etter reponavnet og låser ikke workflow eller ref, så den skiller ikke mellom workflows i repoet. Et usignert artefakt, eller et med en signatur som ikke matcher, hentes ikke — se [Feilsøking](troubleshooting.md#flux-applyer-ikke-endringen). OCIRepository-en fra bootstrap-piloten (se under) har ikke `verify`. Kyverno `flux-verify-sources` krever i tillegg `oci://crfhiskybert.azurecr.io/*` som kilde.

> Kilde: https://docs.sky.fhi.no/get-started/gitops-repo/ · https://docs.sky.fhi.no/internal/oci-signing/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/tenants/exempl/base/oci-repository.yaml

## Tenant-bootstrap

En tenant i infra-repoet har vanligvis følgende struktur. Namespace-navnet `tn-<tenant>` er likt på alle klustere; klusteret bestemmer miljøet.

```yaml
tenants/<tenant>/
├── base/
│   ├── namespace.yaml                 # tn-<tenant>
│   ├── serviceaccounts.yaml           # flux-reconciler + <tenant>-azure (noen baser: serviceaccount.yaml)
│   ├── rolebinding.yaml               # RoleBinding flux-reconciler (i exempl-basen: tenant-admins) -> skybert:tenant-flux-reconciler
│   ├── entra-access-rolebinding.yaml  # RoleBinding entra-access: Entra-gruppe -> skybert:tenant-admin
│   ├── flux-kustomization.yaml        # sourceRef: OCIRepository <tenant>-gitops i samme namespace
│   ├── oci-repository.yaml            # OCIRepository i tn-<tenant>
│   ├── gateway-fhinett.yaml           # Gateway fhinett i tn-<tenant> (egne Envoy-pods og IP)
│   ├── ctp-gateway-fhinett.yaml       # TLS-policy for Gatewayen der filen finnes
│   ├── httproute-http-upgrade.yaml     # HTTPRoute i skybert-system: http → https (308)
│   ├── httproute-flambert-ingress.yaml # HTTPRoute i skybert-system mot fhinett-Gatewayens listener http
│   └── kustomization.yaml
└── <kluster>/
    └── kustomization.yaml             # Kluster-overlay: artifact-URL og flambert-hostnavn
```

`<tenant>-azure` får Workload Identity-annotasjoner per kluster ved onboarding. Entra-gruppen i `entra-access-rolebinding.yaml` styres av tenantens access package i MyAccess — det avgjør hvem som får kubectl-tilgang til namespacene og Grafana-orgene.

Alle tenant-baser binder `flux-reconciler` til `skybert:tenant-flux-reconciler`. Der `entra-access-rolebinding.yaml` finnes, binder den Entra-gruppen til `skybert:tenant-admin`. Ingen tenant-base binder `cluster-admin`. `scripts/tenant--bootstrap--yaml.sh` genererer de samme bindingene med RoleBinding-navnene `flux-reconciler` og `entra-access`. Se [TLS-standarder](hostnames-and-networking.md#tls-standarder-og-clienttrafficpolicy) for dekning av Gateway-policyen.

> Kilde: https://docs.sky.fhi.no/internal/managing-tenants/ · https://docs.sky.fhi.no/get-started/blaloypa/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/tenants/exempl/base/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/tenants/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/tenant--bootstrap--yaml.sh

### Tenant-RBAC

Tilgang i tenant-namespaces er en allow-list av ClusterRole-fragmenter i `infra/skybert-system/base/tenant-admin-clusterroles/`, aggregert via labels `rbac.skybert.fhi.no/aggregate-to-*` inn i to ClusterRoles som bindes med RoleBinding i `tn-*` (unntak: `skybert:tenant-admin:kubevirt` aggregeres ikke):

- **`skybert:tenant-admin`** — bindes til tenantens Entra-gruppe. Hvert kluster-overlay i `infra/skybert-system/<kluster>/` patcher aggregation-selectoren til én miljølabel: `red-prod`, `red-test`, `yellow-prod` (yellow-prod-02 og norsyss-prod-02), `green-prod` eller `test-sandbox` (green-test-02, yellow-test-03, ops-test-02, sandbox-02).
- **`skybert:tenant-flux-reconciler`** — bindes til ServiceAccount `flux-reconciler`. Samme selector (`aggregate-to-tenant-flux-reconciler`) på alle klustere.

Fragmentene:

| Fragment | Aggregeres til | Gir |
|---|---|---|
| `skybert:tenant-admin:core` | alle miljøroller + flux-reconciler | Namespaced baseline med eksplisitte ressurser og verb (unntak: `*`/`*` på API-gruppen `skybert-beta.fhi.no`): workloads, services, ingresses, configmaps, secrets, PVC, HPA, PDB, roles/rolebindings, native + Calico NetworkPolicies, cert-manager (`certificates`, `certificaterequests`, `issuers`, `bundles`), Gateway API-ruter og `listenersets`, lesing av `gateways` (adressen til tenantens `fhinett`-Gateway står i `.status.addresses`), Envoy `securitypolicies`, `clienttrafficpolicies`, `backendtrafficpolicies` og `envoyextensionpolicies`, `kyverno.io` `policies` (kind `Policy`, namespaced; full CRUD inkl. `deletecollection`), `secretproviderclasses`, `externalsecrets`/`secretstores`, alle `skybert-beta.fhi.no`-ressurser, Flux `alerts`/`providers`, Flux `kustomizations` (alle verb — patch for suspend/resume, create/delete for egne ekstra), Flux `ocirepositories` (get/list/watch/patch/update — ikke create/delete, plattform-bootstrappet), `pushsecrets` (kun lese + delete). Lesetilgang: `resourcequotas`, `limitranges`, `verticalpodautoscalers`, `policyreports`, `metrics.k8s.io/pods`, SelfSubjectAccessReview. |
| `skybert:tenant-admin:cnpg` | alle miljøroller + flux-reconciler | CNPG- og barman-ressurser (`clusters`, `backups`, `scheduledbackups`, `poolers`, `databases`, `objectstores` m.m.), alle klustere. Se [Persistence](persistence.md#cloudnativepg). |
| `skybert:tenant-admin:kubevirt` | ingen — ikke aggregert; plattformteamet binder den per tenant med RoleBinding i infra-repoets `tenants/<tenant>/base/` (opt-in) | `kubevirt.io` `virtualmachines` (get/list/watch/create/update/patch/delete/deletecollection), `virtualmachineinstances` (kun get/list/watch), `subresources.kubevirt.io` `virtualmachines/start`, `/stop`, `/restart` (update) og `virtualmachineinstances/console` (get, for `virtctl console`). Bevisst utelatt: `virtualmachineexports`, snapshots, clones, backups og migrasjoner. KubeVirt er installert kun på `aks-green-test-02`, `aks-ops-test-02` og `aks-sandbox-02`. |
| `skybert:tenant-admin:test-sandbox:runtime-access` | kun `test-sandbox` | `pods/exec`, `pods/attach`, `pods/portforward`, `pods/proxy`, `services/proxy`, `pods/ephemeralcontainers` (kubectl debug). Gjelder green-test-02, yellow-test-03, ops-test-02 og sandbox-02. `aks-red-test-02` har **ikke** fragmentet: exec feiler der på RBAC selv om Kyverno tillater exec i red-test. |
| `skybert:tenant-admin:norsyss:runtime-access` | `yellow-prod` + flux-reconciler, kun på `aks-norsyss-prod-02` | `pods/portforward`. |
| `skybert:tenant-flux-reconciler:eso` | kun flux-reconciler | `create`/`update`/`patch` på `pushsecrets`. Holdes unna tenant-admin og workload-SA-er slik at en kompromittert workload ikke kan lage pushsecrets dynamisk. |
| `skybert:tenant-admin:flux-web-ui` | alle miljøroller (ikke flux-reconciler) | Custom verb som Flux Web UI sjekker via SubjectAccessReview: `reconcile`/`suspend`/`resume` på `kustomizations`, `reconcile`/`suspend`/`resume`/`download` på `ocirepositories`, `restart` på deployments/statefulsets/daemonsets/cronjobs/jobs, `get` på `resourcesets` (namespace-filter i UI). Selve endringen krever de native verbene fra core. |

I prod-klustrene blokkerer Kyverno runtime-tilgang i tillegg til RBAC — se [Kyverno-policier](kyverno-policies.md#produksjon--runtime-restriksjoner).

> Kilde: https://docs.sky.fhi.no/internal/skybert-system/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/skybert-system/base/tenant-admin-clusterroles/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/kubevirt/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/tenants/

### ResourceSet-basert bootstrap

`infra/tenant-bootstrap/` er et proof of concept som bruker Flux `ResourceSet` til å generere tenant-ressurser fra en `ResourceSetInputProvider` per tenant (inputs `tenant`, `entraGroupId`, `wlidClientId`, `ociUrl`). Det er bare aktivert for `exempl` på `aks-ops-test-02`. ResourceSet-en genererer namespace, begge ServiceAccounts, RoleBindings mot `cluster-admin`, en egen `OCIRepository` i `tn-<tenant>` (`interval: 3m0s`, uten `spec.verify`, altså uten Cosign-verifisering) og Flux Kustomization (`interval: 2m`). Alle tenanter under `tenants/` bruker katalogstrukturen over.

> Kilde: https://docs.sky.fhi.no/internal/flux/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/tenant-bootstrap/base/resourceset.yaml

### Tenant-onboarding — plattformoperasjon

Plattformteamet oppretter tenanter med `ska tenant new -t <tenant> -c <farge> -g <entra-gruppe>` (`scripts/tenant--new.sh`), eller med `--clusters <kluster …>` i stedet for `-c` for en eksplisitt klusterliste, idempotent i seks steg:

1. **GitOps-repo** — `Fhi.<Tenant>.GitOps` opprettes fra malen, **før** Azure-steget: det ID-baserte OIDC-subjectet (se [Sikkerhet — Managed Identities](security.md#managed-identities-leveres-av-plattformteamet)) finnes ikke før repoet gjør det.
2. **Azure** — Managed Identity `tn-<tenant>-acr-push` med to federated credentials (`main-oci-push` navnebasert, `main-oci-push-immutable` ID-basert), ACR Repository Writer avgrenset til `<tenant>/`, Reader for Helm-charts, Reader på mgmt-subscription. Tenantens Entra-gruppe (`-g`) får `Container Registry Repository Contributor` med betingelse: lese og slette, ikke skrive, under `<tenant>/`. Setter `AZURE_CLIENT_ID`/`AZURE_TENANT_ID`/`AZURE_SUBSCRIPTION_ID` som repo-variabler i GitOps-repoet når de mangler. En eksisterende variabel med avvikende verdi endres ikke, bare varsles, så en ny kjøring reparerer ikke en feil verdi.
3. **Base-manifester** — `tenants/<tenant>/base/` og OCIRepository-stub med Cosign-`verify` mot GitOps-repoets navn (`tenant--bootstrap--yaml.sh`).
4. **Kluster-onboarding** — per kluster i fargegruppen (`COLOR_GROUP_CLUSTERS` i `scripts/lib/clusters.sh`: sandbox + fargens test + prod) eller i `--clusters`-listen: Managed Identity `tn-<tenant>-skybert-sa-<env>` med federated credential for Workload Identity, kluster-overlay under `tenants/<tenant>/<kluster>/`, med URL-patch for tenantens OCIRepository og flambert-hostnavnet `<prefiks>-tn-<tenant>.ingress.flambert` (prefiks fra klusternavnet, f.eks. `greentest`, `redprod`, `sandbox`) i overlayets `kustomization.yaml` (`tenant--add--to-cluster.sh`).
5. **Grafana** — per kluster: Grafana-org, Loki- og Mimir-datasource filtrert til `tn-<tenant>` (`X-Scope-OrgID`), og Entra-gruppe → org i `infra/grafana/<kluster>/patch-orgs.yaml` (`tenant--bootstrap--grafana.sh`). Kjøres separat kun når en tenant legges til et nytt kluster.
6. **PR** — én samlet PR for alle infra-endringer.

> Kilde: https://docs.sky.fhi.no/internal/managing-tenants/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/tenant--new.sh
