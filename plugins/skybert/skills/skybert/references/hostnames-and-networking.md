# Hostnavn og nettverkskonfigurasjon

## Innhold

- [Støttede domener](#støttede-domener)
- [Public DNS-oppslag (external-dns)](#public-dns-oppslag-external-dns)
- [DNS-eierskap for tenanter på flere laner](#dns-eierskap-for-tenanter-på-flere-laner)
- [Ingress-regler (Kyverno-håndhevet)](#ingress-regler-kyverno-håndhevet)
- [Nettverkspolicyer](#nettverkspolicyer)
- [Rød sone](#rød-sone)
- [Egress-IP (tillatt utgående trafikk fra clusterne)](#egress-ip-tillatt-utgående-trafikk-fra-clusterne)
- [Service Mesh](#service-mesh)
- [Public CA / Trust Bundle](#public-ca--trust-bundle)

---

## Støttede domener

| Miljø | Domener |
|-------|---------|
| Test og sandbox | `*.skytest.fhi.no` |
| Produksjon | `*.sky.fhi.no` |
| `fhinett` (alle miljøer) | klusterets `.skybert`-ending, se [Fhinett-hostnavn](#fhinett-hostnavn-beta) |

TLS-sertifikater provisjoneres automatisk via cert-manager. SkybertApp velger issuer ut fra `hostname`; på egne `Ingress`- eller `ListenerSet`-ressurser setter du `cert-manager.io/cluster-issuer` selv:

| Domene | Cluster-issuer |
|--------|--------|
| `*.skytest.fhi.no` | `skytest-fhi-letsencrypt-azuredns-issuer` |
| `*.fhi-k8s.com` (ikke i SkybertApp) | `fhi-k8s-letsencrypt-azuredns-issuer` |
| `*.sky.fhi.no` | `sky-fhi-letsencrypt-azuredns-issuer` |
| `*.<sone>.skybert` (fhinett, se under) | `local-issuer` |

Test-issuerne finnes på alle test-klustere og sandbox, prod-issueren på alle prod-klustere og `local-issuer` på alle. SkybertApp har ingen issuer for `fhi-k8s.com`; et slikt hostnavn feiler i compositionen.

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/cert-manager/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml · https://docs.sky.fhi.no/miscellaneous/domains/

### Fhinett-hostnavn (beta)

Med `network: fhinett` skal hostnavnet slutte på klusterets `.skybert`-sone. external-dns-private publiserer bare navn i den sonen (`--domain-filter` per kluster):

| Kluster | Ending |
|---|---|
| green-test, mgmt | `greentest.skybert` |
| green-prod | `green.skybert` |
| yellow-test | `yellowtest.skybert` |
| yellow-prod, norsyss-prod | `yellow.skybert` |
| red-test | `redtest.skybert` |
| red-prod | `red.skybert` |
| sandbox, ops-test | `sandbox.skybert` |

`*.skytest.fhi.no` og `*.sky.fhi.no` er tillatt på fhinett-ruter, men docs anbefaler `.skybert` for tjenester som bare skal nås på fhinett: navnet lekker ikke til ekstern DNS, sertifikatet utstedes raskere, og docs varsler at de offentlige domenene kan bli forbudt for fhinett. `network: helsenett` og `internett` krever `*.skytest.fhi.no` eller `*.sky.fhi.no`.

`local-issuer` signerer med en intern CA, «Skybert ICA Test» på sandbox og yellow-test, som en vanlig Linux-trust store ikke har. `curl` mot et `.skybert`-navn fra en arbeidsstasjon feiler derfor med exit 60 (`ssl_verify_result` 20) selv om appen svarer; røyktest med `-k`, eller legg CA-en til før en sjekk som skal stole på sertifikatet.

> **Operasjonell antakelse:** Observert fra WSL mot beta-SkybertApps på `aks-sandbox-02` og `aks-yellow-test-03`; utstederen på prod-klustrene er ikke sjekket.

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/migrate-alpha-to-beta/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/external-dns-private/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/scripts/lib/fhinett.sh

## Public DNS-oppslag (external-dns)

SkybertApp og egne `ListenerSet`/`HTTPRoute` på de delte Gatewayene `internett` og `helsenett` får offentlig DNS uten ekstra oppsett: external-dns har `gateway-httproute` som kilde, og plattformen har annotert Gatewayene med `external-dns.alpha.kubernetes.io/target` (adressen Gatewayen nås på fra det nettet), så hostnavnet får en record mot den. `internett` finnes ikke på rød og Norsyss.

Enkelte tenanter har fra før en egen `Ingress` (`ingressClassName: nginx`) med `external-dns.alpha.kubernetes.io/target: "<klusterets offentlige front-end-IP>"` for offentlig oppslag. De består og kan endres, men mønsteret kan ikke settes opp på nytt: nye `Ingress`-ressurser avvises i `tn-*` (se [Ingress-regler](#ingress-regler-kyverno-håndhevet)), og en slettet Ingress kan ikke gjenskapes. Front-end-IP-ene `83.118.177.220` (grønn test) og `83.118.177.234` (grønn prod) er ikke bekreftet; bekreft med plattformteamet.

> **Operasjonell antakelse:** Ingress-mønsteret er ikke dokumentert i docs, men i bruk i `tn-ki-mcp` (`Fhi.Ki.Mcp.GitOps`, test og prod) og verifisert i `tn-ehds-soksak` i grønn test med offentlig A-record, TLS og trafikk utenfra.

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/migrate-alpha-to-beta/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/external-dns/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/envoy/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/kyverno-policies/base/policies-green/deny-tenant-ingress.yaml

## DNS-eierskap for tenanter på flere laner

external-dns kjører per kluster mot samme Azure DNS-sone (`sky.fhi.no` i `rg-domains`), med TXT-registry og samme base på alle tenant-klustere: v0.21, `--policy=sync` og kildene `ingress` og `gateway-httproute`. Er tenanten registrert på både grønn og rød lane, rendres samme host på begge prod-klustrene. Klusteret som skriver recorden først eier den, og det andre hopper over den. Begge sletter egne records når Ingressen forsvinner. TXT-eieren er ikke klusterets eget navn: `aks-green-prod-03` skriver `--txt-owner-id=aks-green-prod-02` og `aks-red-prod-02` skriver `aks-red-prod-01`.

Eieren står i TXT-recorden: `dig +short <host> TXT` gir en streng som inneholder `external-dns/owner=<kluster>`, for grønn prod `owner=aks-green-prod-02`.

Når recorden først er skrevet, ser det andre klusteret en fremmed eier og lar den være. Kappløpet gjentar seg hver gang recorden slettes eller hostnavnet endres. Forsvinner ruten på eierklusteret, sletter det recorden, og det andre klusteret kan ta den så lenge tenanten fortsatt er registrert der.

Før eierskap diskuteres, kontroller eier og mål: TXT-recorden over viser eieren, og `curl --resolve <host>:443:<målklusterets ingress-IP> https://<host>/` viser om målklusteret svarer for hostnavnet.

**Ikke slett Ingressen på eierklusteret for å flytte eierskapet.** Nye `Ingress`-ressurser avvises i `tn-*` (`deny-tenant-ingress`, også for `flux-reconciler`), så en slettet Ingress kan ikke gjenskapes: overtar ikke det andre klusteret recorden, er både ruten og veien tilbake borte. Flytting av eierskap tas med plattformteamet på `#ext-fhi-skybert`.

> **Operasjonell antakelse:** Docs beskriver ikke DNS-eierskap mellom laner; beskrivelsen er utledet av external-dns-konfigurasjonen. En flytting ved å slette Ingressen på rødt er tidligere prøvd på en tenant registrert på både grønn og rød prod, men er ikke trygg med dagens `deny-tenant-ingress`. For hostnavn på `HTTPRoute` er flytting ikke prøvd.

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/external-dns/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/kyverno-policies/base/policies-green/deny-tenant-ingress.yaml

## Ingress-regler (Kyverno-håndhevet)

Nye `Ingress`-ressurser avvises i `tn-*` på alle klustere (`deny-tenant-ingress`, Enforce, kun `CREATE`); eksisterende kan endres og slettes. Bruk `ListenerSet` + `HTTPRoute` for ny eksponering. For eksisterende Ingress-ressurser gjelder:

- **TLS påkrevet**: Alle hosts i `spec.rules[].host` må finnes i `spec.tls[].hosts[]`
- **IngressClassName påkrevet**: Alle Ingress-ressurser må ha `spec.ingressClassName` satt
- **Wildcards blokkert**: Wildcard-hosts (f.eks. `*.skytest.fhi.no`) er ikke tillatt — heller ikke i `hostnames` på `HTTPRoute`/`TLSRoute`/`GRPCRoute` eller som listener-`hostname` i `ListenerSet` (`gateway-security`, Enforce, alle namespaces)
- **SSL-redirect**: Kyverno setter automatisk `ssl-redirect: true` og `force-ssl-redirect: true`
- **flambert-hostnames blokkert**: Hostname `*.flambert` avvises (Enforce) i `tn-*`-namespaces — gjelder både `Ingress` og Gateway API-ressurser (`HTTPRoute`/`TLSRoute`/`GRPCRoute` og `ListenerSet`)

> Kilde: https://docs.sky.fhi.no/internal/kyverno-policies/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/kyverno-policies/base/policies-green/

### Ingress (nginx) og Gateway API (Envoy Gateway)

Ekstern eksponering går via **Gateway API**, implementert av **Envoy Gateway**: SkybertApp (`skybert-beta.fhi.no/v1beta1`) rendrer `ListenerSet` + `HTTPRoute` — se [SkybertApp CRD — Beta](skybertapp-crd.md#beta-gateway-api). `ingress-nginx` er installert og betjener eksisterende `Ingress`-ressurser; nye avvises i `tn-*` (se [Ingress-regler](#ingress-regler-kyverno-håndhevet)).

**Aktivering per kluster:** Envoy Gateway (v1.9.2) og GatewayClass `fhinett` finnes på tenant-klusterne og `aks-mgmt-01`; GatewayClass `helsenett` finnes på alle tenant-klustere, men ikke på `aks-mgmt-01`. Kluster-overlayene legger til de delte Gatewayene:

| Ressurs | Aktivert hvor |
|---------|---------------|
| Gateway `helsenett` med `ClientTrafficPolicy` (PROXY protocol og [TLS-standarder](#tls-standarder-og-clienttrafficpolicy)) | Alle tenant-klustere (sandbox, ops-test, green-test/prod, yellow-test/prod, red-test/prod, norsyss) |
| GatewayClass `internett` + Gateway `internett` | sandbox, ops-test, green-test/prod og yellow-test/prod — **ikke** red-klusterne eller norsyss |
| Kun `fhinett` (ingen delte Gatewayer) | `aks-mgmt-01` |

**Tenant-mønsteret:** plattformen kjører delte `Gateway`-objekter (`helsenett`, `internett`) i `envoy-gateway-system` med `allowedListeners.namespaces.from: All`; tenanter knytter til seg listeners og TLS via **`ListenerSet`** i eget namespace og ruter trafikk til sine Services med **`HTTPRoute`**. RBAC-rollen `skybert:tenant-admin` gir `listenersets`, `httproutes`, `grpcroutes`, `tcproutes`, `tlsroutes` og `udproutes`, men bare lesetilgang (`get`/`list`/`watch`) til `gateways`, samt Envoy-policyer som beskrevet i [Sikkerhet](security.md#tenant-rbac--hva-du-kan-administrere). Hostname-reglene over (inkl. flambert-blokkeringen) håndheves også på Gateway API-ruter.

`fhinett` er unntaket: der er Gatewayen tenantens egen. Hver tenant-base i infra har en Gateway `fhinett` i `tn-<tenant>` (`tenants/<tenant>/base/gateway-fhinett.yaml`, generert ved bootstrap); tenanten kan lese den, men ikke endre den. EnvoyProxy-en for klassen har ikke `mergeGateways`, så hver slik Gateway får egne Envoy-pods i `envoy-gateway-system` og egen IP fra klusterets fhinett-pool; en Envoy-policy på den når ingen annen tenant. Adressen står i kolonnen `ADDRESS` fra `kubectl get gateway fhinett -n tn-<tenant>`; poolene per kluster står i [Cluster networks](https://docs.sky.fhi.no/miscellaneous/cluster-networks/). Gatewayen kommer med plattformens listener `http` (port 80, ruter bare fra `skybert-system`), der `HTTPRoute`-en `flambert-tn-<tenant>-ingress` gir hostnavnet `<klusterprefiks>-tn-<tenant>.ingress.flambert` en A-record mot Gatewayens IP (external-dns-private); docs anbefaler dette navnet i brannmuråpninger mot tenantens fhinett-IP, fordi plattformen holder recorden oppdatert når tenanten flyttes, appen bytter hostnavn eller klusteret bygges på nytt. Tenanten legger til egne listeners med `ListenerSet` (`parentRef: fhinett`); `ClientTrafficPolicy` kan peke på `ListenerSet`-en direkte (Envoy Gateway 1.9.2), så plattformens listener forblir urørt. Klusterne med Envoy Gateway har i tillegg en Gateway `fhinett` i `skybert-system` for plattformtjenester, som bare tar listeners fra `skybert-system`, `grafana` og `flux-system`.

Alle Gatewayer har i tillegg en `http`-listener på port 80 og en `HTTPRoute` som redirecter til HTTPS (308): `http-to-https` for plattformens egen `fhinett`-Gateway, `http-to-https-helsenett` og `http-to-https-internett` for de delte, og `http-to-https-tn-<tenant>` for tenantens `fhinett`-Gateway. Ruten for tenantens Gateway ligger i `skybert-system` og lages av plattformen per tenant, så tenanten trenger ingen konfigurasjon.

Flambert-navnet har formen `<fargemiljø>-tn-<tenant>.ingress.flambert`, med fargemiljø `sandbox`, `opstest`, `greentest`, `greenprod`, `yellowtest`, `yellowprod`, `redtest`, `redprod` eller `norsyssprod`. Bruk det i brannmuråpninger til appen; den utgående varianten er ikke implementert. For trafikk fra appen åpner du for klusterets node-IP-pool ([Cluster networks](https://docs.sky.fhi.no/miscellaneous/cluster-networks/)).

Docs (`gatewayapi.md`) sier at `parentRef.namespace` skal være `skybert-system` for `internett` og `helsenett`; infra har de delte Gatewayene i `envoy-gateway-system`, og skillen følger infra.

> **Operasjonell antakelse:** At flambert-navnet kan brukes fra andre klustere i stedet for IP-en, er prøvd fra green-test (`greentest-tn-fida-analyserom.ingress.flambert`); infra viser bare DNS-recorden.

`ListenerSet` + `HTTPRoute`, slik beta-compositionen rendrer dem. cert-manager-issueren annoteres på `ListenerSet`, ikke på ruten:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ListenerSet
metadata:
  name: listenerset-gw-my-app-helsenett
  namespace: tn-my-tenant
  annotations:
    cert-manager.io/cluster-issuer: skytest-fhi-letsencrypt-azuredns-issuer
spec:
  parentRef:
    name: helsenett            # fhinett: bytt BÅDE name og namespace
    namespace: envoy-gateway-system   # fhinett: tn-my-tenant
    kind: Gateway
    group: gateway.networking.k8s.io
  listeners:
    - name: https
      hostname: my-app.skytest.fhi.no
      protocol: HTTPS
      port: 443
      allowedRoutes:
        namespaces:
          from: Same
      tls:
        mode: Terminate
        certificateRefs:
          - name: gw-my-app-helsenett-tls
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: my-app-httproute-gw-helsenett
  namespace: tn-my-tenant
spec:
  parentRefs:
    - name: listenerset-gw-my-app-helsenett
      kind: ListenerSet
      group: gateway.networking.k8s.io
  hostnames:
    - "my-app.skytest.fhi.no"   # velger riktig listener når flere finnes
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - kind: Service
          name: my-app-svc
          port: 8080
```

**Klient-IP bak `ingress-nginx`:** podene ser aldri kallerens adresse. Controlleren kjører med tom ConfigMap (standardverdier), så `X-Forwarded-For` erstattes med adressen som koblet til nginx i stedet for å utvides, og den adressen er allerede intern: NAT hos NHN og MetalLB-tjenesten (`externalTrafficPolicy` ikke satt, altså `Cluster`) bevarer ikke kilden. Rate-limiting eller lockout per klient-IP i appen blir dermed én felles bøtte for alle brukere. Headeren kan til gjengjeld ikke forfalskes utenfra.

> **Operasjonell antakelse:** Observert på `aks-green-test-02`: hver forespørsel kom inn med `X-Forwarded-For: 10.244.x.x`.

> Kilde: https://docs.sky.fhi.no/internal/decisions/gatewayapi/ · https://docs.sky.fhi.no/explanations/tools-and-components/ · https://docs.sky.fhi.no/miscellaneous/cluster-networks/ · https://docs.sky.fhi.no/workloads/skybertapp/migrate-alpha-to-beta/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/envoy/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/skybert-system/base/tenant-admin-clusterroles/core-access-rules.yaml · https://docs.sky.fhi.no/miscellaneous/flambert/ · https://docs.sky.fhi.no/miscellaneous/firewall-openings/ · https://docs.sky.fhi.no/miscellaneous/gatewayapi/

### TLS-standarder og ClientTrafficPolicy

Plattformens `ClientTrafficPolicy` (CTP) på de delte Gatewayene `helsenett` og `internett` og på plattformens `fhinett`-Gateway i `skybert-system` setter TLS 1.3 som laveste versjon og ECDH-kurvene `X25519MLKEM768` (post-kvante), `X25519` og `P-256`. CTP-ene på `helsenett` og `internett` setter også `proxyProtocol.optional: false`.

Noen tenant-baser mangler tilsvarende CTP på egen `fhinett`-Gateway. Kjør `kubectl get clienttrafficpolicy -n tn-<tenant> -o yaml` i riktig kluster. Se etter en oppføring i `spec.targetRefs` med både `kind: Gateway` og `name: fhinett`. Les `spec.tls` på denne policyen. Mangler policyen, meld fra til plattformteamet.

**Du trenger bare en egen CTP når du vil overstyre innstillingene for en listener.** Pek den på ditt `ListenerSet`, aldri på Gatewayen, heller ikke på tenantens egen `fhinett`-Gateway. En CTP på ListenerSet erstatter Gateway-policyen for den listeneren. Dette gjelder også om du bare endrer tidsavbrudd.

- **TLS.** Hvis du velger `tls.minVersion` eller `tls.maxVersion` selv, fyller ikke Kyverno inn `tls.ecdhCurves`. Angir du bare kurvene, fyller ikke Kyverno inn TLS-versjonen. Sett begge deler eksplisitt ved overstyring. Se [TLS 1.2 for eldre klienter](https://docs.sky.fhi.no/miscellaneous/tls_and_pqc/).
- **PROXY protocol.** Sett alltid `spec.proxyProtocol.optional: false` eksplisitt i en egen CTP for `helsenett` eller `internett`. Da er innstillingen uavhengig av hvilken ressurs Flux oppretter først. Uten den kan du miste innsyn i eksterne klient-IP-er. Hvis CTP-en kom før ListenerSet-et, kontroller den lagrede verdien og oppdater CTP-en i Git ved behov.

Se [Kyverno-mutasjoner](kyverno-policies.md#automatiske-mutasjoner-kyverno-setter-automatisk) og [avvisning av Gateway-mål](kyverno-policies.md#ingress-alle-klustere).

> Kilde: https://docs.sky.fhi.no/miscellaneous/tls_and_pqc/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/envoy/base/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/skybert-system/base/ctp-gateway-fhinett.yaml · https://docs.sky.fhi.no/internal/ctp-stuff/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/skybert-system/base/tenant-admin-clusterroles/core-access-rules.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/kyverno-policies/base/policies-green/mutate-tenant-ctp.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/tenants/

## Nettverkspolicyer

Et farget (color) klusterpar (test + prod) deler samme nettverksregler — test er ment å oppføre seg identisk med prod slik at det ikke blir overraskelser ved promotion.

| Sone | Regler |
|------|--------|
| Grønn | Ingen restriksjoner. Utgående trafikk er fullt åpen. |
| Gul | Foreløpig ingen restriksjoner. Utgående trafikk er åpen, men dette kan endre seg etter hvert som plattformen modnes. |
| Rød | Streng egress-kontroll — se [Rød sone](#rød-sone). |

Gjelder **alle tenant-klustere**, også grønn og gul: GlobalNetworkPolicy `deny-nfs-egress` (order 900) blokkerer TCP 2049 fra `tn-*`-namespaces, slik at tenanter ikke kan montere NFS-sharet selv. Kyverno-policyen `limit-calico-netpol-order` (Enforce) krever `spec.order >= 1000` på Calico `NetworkPolicy` i `tn-*`, slik at tenanter ikke kan overstyre NFS-forbudet (lavere order vinner). `default-allow-tenant-egress` (order 1200) tillater øvrig egress; i rød sone stopper `base-tenant-egress` (order 800) trafikk som ikke allerede er tillatt.

Merk, på grønn begrenser en native `NetworkPolicy` ikke egress. Calico evaluerer den på order 1000 med bare Allow-regler, og trafikk den ikke treffer, går videre til `default-allow-tenant-egress`. En egress-lås i en tenant er derfor en Calico `NetworkPolicy` (`crd.projectcalico.org/v1`) med order 1000–1199 som slutter med `action: Deny`. Ingress er annerledes: grønn har ingen ingress-GNP for `tn-*`, så den implisitte avvisningen i en native ingress-policy holder.

> **Operasjonell antakelse:** Prøvd på `aks-green-test-02`: med en slik Calico-policy nådde poden bare det som var tillatt, og øvrig egress tidsavbrøts.

> Kilde: https://docs.sky.fhi.no/build/environments/ · https://docs.sky.fhi.no/internal/global-network-policies/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/globalnetworkpolicies/base/deny-nfs-egress.yaml

## Rød sone

**Streng egress-kontroll.** All utgående trafikk er blokkert som utgangspunkt, og ingress er begrenset til **NHN secure zone**.

**GlobalNetworkPolicies (plattform-styrt):**

| Policy | Type | Order | Effekt |
|--------|------|-------|--------|
| `alloy-scrape-ingress` | Ingress | 500 | Tillater TCP fra namespace `alloy` til `tn-*`, uten portavgrensning |
| `base-tenant-alloy` | Ingress | 500 | Tillater TCP fra namespace `alloy` til `tn-*` (overlapper `alloy-scrape-ingress`, men bruker `namespaceSelector`) |
| `alloy-otlp-egress` | Egress | 500 | Tillater TCP fra `tn-*` til Alloy på 4317/4318 |
| `<ns>-internal-egress` | Egress | 600 | Kyverno-generert; tillater trafikk innen eget namespace uten protokollfilter |
| `base-tenant-egress` | Egress | 800 | Tillater DNS (UDP 53 til kube-dns i `kube-system`), deretter Deny |
| `deny-nfs-egress` | Egress | 900 | Blokkerer TCP 2049 (alle tenant-klustere) |
| `<ns>-internal-ingress` | Ingress | 1200 | Kyverno-generert; tillater trafikk innen eget namespace uten protokollfilter, etter tenantens ingress-policyer |
| `base-tenant-ingress` | Ingress | 1201 | Tillater TCP fra namespacene `ingress-nginx` og `envoy-gateway-system`, deretter Deny |

Begge røde kluster-overlays inkluderer disse basene. Docs beskriver en forskjell mellom red-test og red-prod som manifestene ikke har; tabellen følger infra-manifestene. Tenantens Calico-regler med order 1000–1199 kan dermed begrense også ingress innen eget namespace.

**Unntak opprettes av plattformteamet** som GlobalNetworkPolicy med `order: 500` (evalueres før base-policyene). Ikke self-service — kontakt `#ext-fhi-skybert`:

- **Egress** til spesifikke IP-ranges/porter. For eksterne tjenester støttes **kun IP/CIDR** (ikke L7/hostname-basert), så tjenester som Microsoft eller GitHub krever store IP-blokker.
- **Ingress** mellom tenant-namespaces (f.eks. en tjeneste i ett `tn-*`-namespace som skal nå en tjeneste i et annet).
- **Egress til en annen tenants `fhinett`-Gateway** kan åpnes mot Envoy-podene til den Gatewayen i stedet for mot IP-er. Et unntak på `aks-red-test-02` velger podene i `envoy-gateway-system` på labelene `gateway.envoyproxy.io/owning-gateway-name` og `gateway.envoyproxy.io/owning-gateway-namespace` og åpner TCP 10443. Avklar mål og port med plattformteamet.
- **Entra ID-pålogging:** `shared-egress-to-entra` tillater 443/TCP til Entra ID login-ranges for namespaces med labelen `skybert.fhi.no/needs-entra-login=true`. Plattformteamet setter labelen; tenanter setter ikke namespace-labels selv. Docs krever i tillegg samme label på podene som trenger åpningen. GNP-en i infra velger bare på namespace-labelen, så åpningen gjelder i dag alle pods i namespacet. Sett likevel `needsEntraLogin: true` på SkybertApp ([Networking](skybertapp-crd.md#networking)), eller labelen i pod-template på egne Deployments, StatefulSets, Jobs og CronJobs, slik docs sier.
- **API-server:** `shared-egress-to-apiserver` tillater TCP til kube-apiserver for pods med labelen `skybert.fhi.no/needs-apiserver=true` i `tn-*`-namespaces med samme label. Namespace-labelen settes av plattformteamet på forespørsel. Pod-labelen settes med `needsApiserver: true` på SkybertApp ([Networking](skybertapp-crd.md#networking)), eller i pod-template på rå workloads i GitOps-repoet; Kyverno `restrict-apiserver-pod-label` godtar den bare når den innføres av `flux-reconciler` eller Crossplane, ikke med `kubectl`.
- **CloudNativePG:** namespace-labelen `skybert.fhi.no/needs-cnpg=true` aktiverer GNP-ene operatoren og backup trenger — se [Persistence — Rød sone](persistence.md#rød-sone-globalnetworkpolicies).

**Tenant-NetworkPolicies i rød sone:** Native Kubernetes `NetworkPolicy` (`networking.k8s.io/v1`) er forbudt. Tenanter kan opprette **Calico `NetworkPolicy`** (`crd.projectcalico.org/v1`) for å finjustere ingress — kun med `Ingress`-regler og `spec.order` i `[1000, 1200)`: under 1000 avvises av `limit-calico-netpol-order` (alle klustere), 1200 og over av `sub-1200-calico-netpol-in-tenants` (rød). Egress styres kun via GlobalNetworkPolicy fra plattformteamet. Kyverno-policyene står i [Kyverno-policier — Rød sone](kyverno-policies.md#rød-sone--ekstra-policier).

**Gateway API:** `base-tenant-ingress` slipper inn TCP fra `envoy-gateway-system`, der Envoy-podene til de delte Gatewayene og tenantens `fhinett`-Gateway kjører. `ListenerSet`/`HTTPRoute` og beta-SkybertApp med `network: fhinett` eller `helsenett` når dermed podene på rød; `internett` finnes ikke der.

> Kilde: https://docs.sky.fhi.no/build/environments/ · https://docs.sky.fhi.no/internal/global-network-policies/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/globalnetworkpolicies/base/policies-red/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/globalnetworkpolicies/aks-red-test-02/

## Egress-IP (tillatt utgående trafikk fra clusterne)

Trafikk fra workloads forlater klusteret med IP-en til noden poden kjører på. Skal en tjeneste utenfor klusteret (database, API, filshare) begrense tilgang på IP, åpne for hele node-IP-poolen til klusteret, ikke én node — noder byttes ved oppgradering og skalering. Poolene står i [Cluster networks](https://docs.sky.fhi.no/miscellaneous/cluster-networks/).

Mot tjenester på internett er trafikken oppgitt å gå ut via felles egress-IP `83.118.167.10` (f.eks. Azure SQL-brannmurregler). Bekreft verdien med plattformteamet (`#ext-fhi-skybert`) før den legges i en brannmurregel; rød sone krever i tillegg en GlobalNetworkPolicy før trafikken slipper ut.

> **Operasjonell antakelse:** Verdien er oppgitt av bidragsyter fra intern plattformkunnskap og finnes verken i docs eller infra-repoet; docs beskriver bare node-IP-ene.

> Kilde: https://docs.sky.fhi.no/miscellaneous/cluster-networks/

## Service Mesh

Skybert kjører **ikke** service mesh.

> Kilde: https://docs.sky.fhi.no/internal/service-mesh/

## Public CA / Trust Bundle

CA-sertifikater lagres i `/etc/ssl/certs/` i containere. Du er ansvarlig for å holde `ca-certificates`-pakken oppdatert.

**Trust bundle:** Plattformen vedlikeholder `trust-bundle.pem` med FHIs interne CA-er (`fhi.no` og `red.fhi.sec`) **og** den vanlige listen av offentlige CA-er. Kyverno-policyen `automount-cert-chain-bundle` monterer den fra ConfigMap `internal-cert-bundle` til `/etc/ssl/certs/trust-bundle.pem` (read-only, `subPath`) i alle containere og init-containere i `tn-*`-pods, med mindre poden allerede har et volum med navn `internal-cert-bundle`. ConfigMapen har i tillegg nøklene `trust-bundle.jks` og `trust-bundle.p12` med de samme CA-ene; de monteres ikke automatisk — monter nøkkelen selv fra ConfigMap `internal-cert-bundle` i et volum med et annet navn.

**Bruk trust-bundle:** Sett `SSL_CERT_FILE=/etc/ssl/certs/trust-bundle.pem` (eller tilsvarende for ditt rammeverk) for å bruke den kuraterte listen i stedet for image-standardene. Siden bundelen også har offentlige CA-er, bryter ikke offentlige TLS-kall.

> Kilde: https://docs.sky.fhi.no/miscellaneous/publicCA/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/kyverno-policies/base/policies-green/automount-cert-chain-bundle.yaml · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/cert-manager/base/internal-cert-bundle.yaml
