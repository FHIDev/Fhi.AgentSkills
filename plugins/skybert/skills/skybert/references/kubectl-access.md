# Kubectl-tilgang til Skybert

## Innhold

- [Forutsetninger](#forutsetninger)
- [Koble til klusteret](#koble-til-klusteret)
- [Tilgjengelige klustere](#tilgjengelige-klustere)
- [sk8 CLI — PIM og proxy](#sk8-cli--pim-og-proxy)
- [k9s](#k9s)
- [Kjøre container lokalt fra ACR](#kjøre-container-lokalt-fra-acr)

---

## Forutsetninger

1. Azure CLI installert (Windows: via «Firmaportal», Linux/WSL: [Microsofts guide](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux)).
   I WSL: verifiser med `which az` at du ikke kjører Windows-binæren.
2. `kubectl` og/eller `k9s` installert (`winget install kubectl`, `winget install k9s`).
3. Tilgangspakke bestilt og godkjent på https://myaccess.microsoft.com/. Pakken gir medlemskap i
   tenantens tilgangsgruppe (`R-FHI-Skybert-<tenant>-Access`); én av tenantens to godkjennere
   (`A-FHI-AP-XX-Approver`) godkjenner — en godkjenner kan ikke godkjenne seg selv — og tilgangen er
   tidsbegrenset til ett år.
4. `az logout && az login` etter at tilgangspakken er innvilget, og på nytt etter PIM-aktivering.

> Kilde: https://docs.sky.fhi.no/get-started/connectedk8s/ · https://docs.sky.fhi.no/miscellaneous/access-packages/

## Koble til klusteret

Klustrene er AKS på Azure Local, Arc-connected, uten direkte nettverkstilgang. All kubectl-trafikk
går via `az connectedk8s proxy` (ikke `az aks get-credentials`). Docs anbefaler [`sk8`](#sk8-cli--pim-og-proxy) for å velge kluster og starte proxyen (PIM for tenant-brukere: se samme seksjon); de manuelle kommandoene under gjelder når `sk8` ikke kan brukes.

**Steg 1: Start proxy (hold terminalen åpen)**

```powershell
az connectedk8s proxy --resource-group <resource-group> --name <kluster-navn> --subscription <subscription-id>
```

Verdiene står i [klustertabellen](#tilgjengelige-klustere) — bruk den, ikke et navnemønster
(sandbox og ops-test følger ikke `rg-fhi-aks-<sone>-<env>-weu-<nn>`, og `<nn>` er ikke likt for alle). Har du valgt riktig subscription
ved `az login`, kan `--subscription` utelates. Proxyen registrerer selv en kubectl-context;
plattformens egne verktøy (`ska az proxy`, `sk8`) starter den på en tilfeldig port i 47000–49999.

**Steg 2: Kjør kubectl i en annen terminal**

```powershell
kubectl config set-context --current --namespace=tn-<tenant>
kubectl get pods
```

Du har kun tilgang i eget namespace `tn-<tenant>`. Manuelle endringer rulles tilbake av Flux
innen få minutter — permanente endringer gjøres via GitOps. `exec`/`port-forward`/`attach`/`proxy`
er begrenset per kluster: i prod blokkerer Kyverno, i red-test mangler RBAC-fragmentet — se
[Kyverno-policier](kyverno-policies.md#produksjon--runtime-restriksjoner) og [Tenant-RBAC](platform-architecture.md#tenant-rbac) for hvilke klustere som tillater dem.

> Kilde: https://docs.sky.fhi.no/get-started/connectedk8s/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/az--proxy.sh

## Tilgjengelige klustere

`scripts/lib/clusters.sh` i infra-repoet er autoritativt register (navn, resource group,
subscription, OIDC issuer, PIM). Docs publiserer tenant-klusterne og `aks-mgmt-01` maskinlesbart på
https://docs.sky.fhi.no/sk8/clusters.json (`name`, `resourceGroup`, `subscription`,
`oidcIssuerUrl`, `needsPim`). Tabellene under viser tenant-klusterne. Plattformklusteret
`aks-mgmt-01` står i begge registrene og `aks-potet-01` bare i `clusters.sh`. Ingen av dem har tenant-overlays.
`clusters.sh` kan også inneholde testklustere som ikke inngår i tenantens miljøer.
`COLOR_GROUP_CLUSTERS` i samme fil definerer lanene: hver farge = sandbox + ett test- + ett
prod-kluster.

> Kilde: https://docs.sky.fhi.no/get-started/connectedk8s/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/clusters.sh · https://docs.sky.fhi.no/sk8/clusters.json · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/tenants/

### Sandbox

| Kluster | Resource Group | Subscription ID |
|---------|---------------|----------------|
| aks-sandbox-02 | `rg-fhi-sandbox-weu-02` | `09fc3dd5-8ce9-4951-a7a6-49f95b871cbd` |

`aks-sandbox-02` er felles for alle fargesoner.

> Kilde: https://docs.sky.fhi.no/get-started/connectedk8s/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/clusters.sh

### Test

| Kluster | Resource Group | Subscription ID |
|---------|---------------|----------------|
| aks-green-test-02 | `rg-fhi-aks-green-test-weu-02` | `09fc3dd5-8ce9-4951-a7a6-49f95b871cbd` |
| aks-yellow-test-03 | `rg-fhi-aks-yellow-test-weu-02` | `09fc3dd5-8ce9-4951-a7a6-49f95b871cbd` |
| aks-red-test-02 | `rg-fhi-aks-red-test-weu-02` | `247deb95-d7de-4d1b-9fab-1f50a24715ed` |
| aks-ops-test-02 [¹] | `rg-fhi-aks-ops-weu-01` | `09fc3dd5-8ce9-4951-a7a6-49f95b871cbd` |

> Kilde: https://docs.sky.fhi.no/get-started/connectedk8s/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/clusters.sh

### Produksjon

| Kluster | Resource Group | Subscription ID |
|---------|---------------|----------------|
| aks-green-prod-03 | `rg-fhi-aks-green-prod-weu-02` | `c0b8ff18-a1bc-4390-ba6d-a9c252e86252` |
| aks-yellow-prod-02 | `rg-fhi-aks-yellow-prod-weu-02` | `c0b8ff18-a1bc-4390-ba6d-a9c252e86252` |
| aks-red-prod-02 | `rg-fhi-aks-red-prod-weu-02` | `88fde73a-d4a6-4aab-b8be-31810fcd7116` |
| aks-norsyss-prod-02 [²] | `rg-fhi-aks-norsyss-prod-weu-02` | `c0b8ff18-a1bc-4390-ba6d-a9c252e86252` |

[¹] Plattformens eget test-/utviklingskluster (første kluster ved komponentoppgraderinger). Har egen resource group og deler subscription med sandbox, green-test og yellow-test.

[²] Ikke i `COLOR_GROUP_CLUSTERS`; kjører samme Kyverno-policysett som gul prod.

> Kilde: https://docs.sky.fhi.no/get-started/connectedk8s/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/clusters.sh

### PIM (Privileged Identity Management)

PIM-aktivering kreves for alle produksjonsklustere og for `aks-red-test-02` (`needsPim: true` i
registeret). Aktiver via Azure Portal → **Privileged Identity Management** → **My Roles** → Groups
([direktelenke](https://portal.azure.com/#blade/Microsoft_Azure_PIMCommon/CommonMenuBlade)), og kjør
`az logout && az login` etterpå. Formålet er logging av hvem/når/hvorfor; daglige oppgaver skal
løses via Grafana eller testklustrene.

> Kilde: https://docs.sky.fhi.no/miscellaneous/PIM/ · https://docs.sky.fhi.no/sk8/clusters.json

### OIDC issuer URL-er

Trengs ved opprettelse av federated credentials på managed identities (workload identity mot
Kubernetes service accounts). Format: `https://europe.oic.prod-arc.azure.com/<entra-tenant-id>/<issuer-id>/`.

| Kluster | OIDC issuer URL |
|---------|-----------------|
| aks-sandbox-02 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/759e640b-2715-4701-aee5-4dc3310fd6ec/` |
| aks-green-test-02 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/23172a9b-f273-4124-b9fe-ca58df0854e2/` |
| aks-yellow-test-03 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/47fb8696-2a09-4564-bece-dabab07a2ecb/` |
| aks-ops-test-02 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/f0bab261-3722-49ff-afd1-fe8543c420bd/` |
| aks-red-test-02 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/06822e02-faa8-4b28-aa30-49969bfacaf1/` |
| aks-green-prod-03 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/710de989-061c-439c-a2e0-b54e6f831bc4/` |
| aks-yellow-prod-02 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/762494f3-6f7c-454f-9250-147db907b249/` |
| aks-red-prod-02 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/2b1b17bb-c028-43cb-98c5-e7b1d0b2a923/` |
| aks-norsyss-prod-02 | `https://europe.oic.prod-arc.azure.com/54475f80-1baa-4ea9-9185-c0de5cc603fe/659f0caa-a80a-44d5-a454-36751ac32578/` |

Hent live (klustrene er Arc-ressurser — `az connectedk8s show`, ikke `az aks show`):

```bash
az connectedk8s show --name <cluster> --resource-group <rg> --subscription <sub> \
  --query oidcIssuerProfile.issuerUrl -o tsv
```

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/clusters.sh · https://docs.sky.fhi.no/internal/replace-cluster-in-place/

## sk8 CLI — PIM og proxy

Go-CLI i infra-repoet (`utils/sk8/`), publisert som GitHub-release (`sk8/v*`-tags) på
`FHISkybert/Fhi.Skybert.Infra` — nedlasting krever tilgang til repoet. Forutsetninger: `az` med
`connectedk8s`-extension, `kubectl`, `gh`. Klusterregisteret hentes fra
`https://docs.sky.fhi.no/sk8/clusters.json` (lokal cache, deretter publisert register, deretter innebygd kopi; `--refresh` tvinger ny henting og feiler i stedet for å falle tilbake til cache eller innebygd kopi). Den innebygde kopien brukes bare når URL-en ikke svarer og ingen cache finnes. En utdatert cache kan mangle klustere; kjør `sk8 cluster list --refresh`, og start proxyen manuelt med verdiene i [Tilgjengelige klustere](#tilgjengelige-klustere) hvis klusteret fortsatt mangler.

- **`sk8 cluster [navn]`** — interaktiv picker eller fuzzy-match på delnavn, og `az connectedk8s proxy` i
  bakgrunnen. Kjøres den på nytt mens proxyen lever, kan den bytte kubectl-context i stedet.
  `sk8 cluster list` viser registeret. På PIM-klustere venter `sk8` til du har aktivert rollen i
  Azure Portal og bekrefter; det er veien for tenant-brukere, som får eligibility via Entra-grupper.
  Bekreftelsen krever en interaktiv terminal (TTY). Uten TTY krever et PIM-kluster `--pim`, så en
  tenant-bruker må kjøre `sk8 cluster` i sin egen terminal, ikke fra en agent eller et skript uten TTY.
  `--pim`/`-p` aktiverer i stedet Owner på klusterets subscription (med `--justification` og
  `--duration-hours`) og gjelder ikke tenant-brukere. Docs beskriver `--skip-pim`; flagget finnes
  ikke i `sk8/v0.3.2`.
- **`sk8 status --tenant <tenant>`** — sammenligner siste commit i GitOps-repoet
  (`FHIDev/Fhi.<Tenant>.GitOps`, eller repoet i OCI-artefaktets `org.opencontainers.image.source` når den finnes; via `gh`) med det Flux har deployet på gjeldende context
  (`Kustomization.status.lastAppliedOriginRevision` + readiness), og skanner `tn-<tenant>` for
  suspenderte Kustomizations, crash-loops, image-pull-feil og deployments uten klare replikaer.
- **`sk8 policies --tenant <tenant>`** — aggregerer Kyverno PolicyReports for tenanten på gjeldende
  context: anbefalinger og policy-brudd, gruppert på melding og merket **Recommendation** eller
  **Planned enforced**, med berørte workloads under. VPA-/Goldilocks-anbefalinger vises ikke her —
  se [Observability](observability.md#ressursanbefalinger-i-grafana).
- **`sk8 suspend --tenant <tenant>` / `sk8 resume --tenant <tenant>`** — setter `spec.suspend` på
  tenantens Kustomization på gjeldende context med `kubectl patch`. Skal suspenden holde over
  plattformens neste apply, se [Suspend som holder](flux-tooling.md#suspend-som-holder).

`--tenant` husker sist brukte tenant. Bash-dispatcheren `ska` (`ska tenant new` →
`scripts/tenant--new.sh`) er plattformteamets verktøy og ikke det samme som `sk8`.

> Kilde: https://docs.sky.fhi.no/get-started/sk8-cli/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/utils/sk8/README.md · https://docs.sky.fhi.no/internal/ska-cli/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/utils/sk8/cmd/cluster.go

## k9s

`winget install k9s`, start proxy som over, og kjør `k9s -n tn-<tenant>`. Hjelp finnes i UI-et og
på https://k9scli.io/topics/commands/.

> Kilde: https://docs.sky.fhi.no/get-started/connectedk8s/

## Kjøre container lokalt fra ACR

Samme image som kjører i Skybert kan kjøres lokalt (Docker Desktop):

```powershell
az login
az acr login --name crfhiskybert
docker pull crfhiskybert.azurecr.io/<tenant>/<app>:<tag>
docker run -p 8080:8080 crfhiskybert.azurecr.io/<tenant>/<app>:<tag>
```

Plattformens bootstrap gir tenantens Entra-gruppe (den tilgangspakken melder deg inn i)
`Container Registry Repository Contributor` på registeret, med en betingelse som tillater lesing og
sletting, ikke skriving, av repositories under `<tenant>/`. Tildelingen gjøres når tenanten
bootstrappes med Entra-gruppe; om eldre tenanter har fått den, er ikke verifisert. Feiler
`docker pull` med «pull access denied» eller «repository does not exist» selv om `az acr login`
lyktes, mangler tilgangen — be om den på `#ext-fhi-skybert` (oppgi tenant); ACR skjuler om repoet
finnes.

> **Operasjonell antakelse:** Lokal pull fra Skybert-registeret er ikke beskrevet i docs; imagenavnet følger docs' konvensjon, og feilbildet er observert i bruk.

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/tenant--bootstrap--azure.sh
