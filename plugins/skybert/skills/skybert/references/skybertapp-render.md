# Rendering en SkybertApp lokalt

Bruk dette når du trenger å se nøyaktig hvilke Kubernetes-ressurser en
`SkybertApp` ekspanderer til — for review, debugging, eller for å forstå
effekten av en endring i Composition før den merges. Feltreferansen og
navnekonvensjonene står i [SkybertApp CRD-spesifikasjon](skybertapp-crd.md).

Rendering skjer lokalt via `crossplane render`, uten kluster-tilgang.

> **Operasjonell antakelse:** Lokal inspeksjon av den distribuerte SkybertApp-compositionen; render-forutsetninger og begrensninger står nedenfor.

## Innhold

- [Forutsetninger](#forutsetninger)
- [Statiske kopier i skillen](#statiske-kopier-i-skillen)
- [Eksempel: rått XR](#eksempel-rått-xr)
- [Hva du kan og ikke kan stole på i outputen](#hva-du-kan-og-ikke-kan-stole-på-i-outputen)
- [Feilsøking](#feilsøking)

---

## Forutsetninger

- `crossplane` CLI v2 ([kommandoreferanse](https://docs.crossplane.io/latest/cli/command-reference/#render)), `helm` hvis SkybertApp-manifestet er en Helm-template, og en kjørende Docker daemon.

> **Operasjonell antakelse:** Kildene dokumenterer ikke lokal rendering; CLI-versjonen følger plattformens Crossplane 2.x.

## Statiske kopier i skillen

| Fil | Rolle |
|-----|-------|
| `skybertapp/composition.yaml` | Crossplane Composition (go-templating pipeline), kopi av `infra/crossplane/base/compositions/skybertapp-beta.yaml` |
| `skybertapp/xrd.yaml` | CompositeResourceDefinition for `SkybertApp`, kopi av `infra/crossplane/base/xrds/skybertapp-beta.yaml` |
| `skybertapp/functions.yaml` | Function-pakker fra `infra/crossplane/base/functions.yaml`, **omskrevet til public xpkg.crossplane.io** slik at render fungerer uten ACR-login |

Kopiene gjelder `skybert-beta.fhi.no/v1beta1`.

Kopiene vedlikeholdes av `oppdater-skybert`-skillen. Vedlikeholdere finner kildecommit i
`maintenance/skybert/.oppdater-state.json` (`github.infra.commit`) i kilderepoet
Fhi.AgentSkills. Denne vedlikeholdsfilen følger ikke med pluginen og trengs ikke for rendering.

> Kilde: https://github.com/FHISkybert/Fhi.Skybert.Infra/tree/main/infra/crossplane/base/

## Eksempel: rått XR

`SKILL_DIR` er stien til `plugins/skybert/skills/skybert/references/skybertapp` der skillen er installert. Lagre
Quick Start-manifestet fra CRD-referansen som `myapp.yaml`:

Se [Quick Start](skybertapp-crd.md#quick-start) for manifestet.

```bash
crossplane render \
  myapp.yaml \
  $SKILL_DIR/composition.yaml \
  $SKILL_DIR/functions.yaml
```

Forventet output:

| Kind | Navn |
|------|------|
| SkybertApp | `myapp` (echo av composite, med `status.replicas` og `status.labelSelector`) |
| Deployment | `myapp-deployment` |

Uten `hostname`, `config`, `secrets` eller `autoscaling` rendres ikke `Service`/`ListenerSet`/`HTTPRoute`,
`ConfigMap`, `SecretStore`/`ExternalSecret` eller `HorizontalPodAutoscaler`. `PodDisruptionBudget`
rendres heller ikke uten `replicas > 1`, `autoscaling.minReplicas > 1` eller eksplisitt
`podDisruptionBudget.enabled: true`. Legg til feltene i XR-et for å se disse grenene; `hostname: myapp.sandbox.skybert` gir `Service`, `ListenerSet` og `HTTPRoute`.

`status.replicas` på composite-echoen blir **alltid `0`** i render: compositionen leser
`status.replicas` fra den komponerte Deployment-en via `getComposedResource`, og i render finnes
ingen levende Deployment. Det er ikke en feil.

Er manifestet en Helm-template, render templaten til vanlig YAML først
og render resultatet.

> Kilde: https://docs.sky.fhi.no/workloads/skybertapp/references/skybertapp/ · https://github.com/FHISkybert/Fhi.Skybert.Infra/blob/main/infra/crossplane/base/compositions/skybertapp-beta.yaml

## Hva du kan og ikke kan stole på i outputen

**Stol på:**
- Hvilke Kinds som genereres og hvilke betingelser som trigger dem
- Navnemønstre (`<name>-deployment`, `<vault-lowercase>-secret-<i>-<name>` osv.)
- Feltverdier fra XR-et og fallbackverdiene compositionen selv setter. Kommandoen over sender ikke `xrd.yaml` til render, så en XRD-default som compositionen ikke gjentar, vises ikke
- Issuer-valg etter compositionens tekstsøk i hostname; se [Networking](skybertapp-crd.md#networking)
- `status.labelSelector` på composite-echoen — den utledes rent fra navnet (`skybert-beta.fhi.no/skybertapp=<name>`)

**Ikke stol på:**
- `status`, `ownerReferences`, `managedFields` og Crossplane-injiserte labels — render stubber eller utelater dem
- `status.replicas` på composite-echoen — alltid `0`, se over

Dette er debug/forståelse-verktøy, ikke en bit-for-bit kopi av
kluster-state.

> **Operasjonell antakelse:** Generell `crossplane render`-oppførsel observert mot SkybertApp-compositionen; ikke dokumentert i kildene.

## Feilsøking

**`unauthorized` ved pull av function image** — betyr at du fortsatt bruker
ACR-mirror-varianten. Pek på `$SKILL_DIR/functions.yaml` (public xpkg),
eller kjør `az acr login --name crfhiskybert` før render.

**Rendret Deployment har `envFrom: null` / `volumes: null`** — kosmetisk.
Go-templatet emitterer header-nøklene selv når listene er tomme.

**Rendret output inneholder bare `SkybertApp` + `Deployment`** — betyr at
XR-et ditt ikke trigger noen av de betingede grenene (`hostname`, `config`,
`secrets`, `autoscaling`, eller PDB-betingelsen `replicas > 1` /
`autoscaling.minReplicas > 1` / `podDisruptionBudget.enabled: true`). Ikke en feil.

> **Operasjonell antakelse:** Feilbildene er erfaring fra lokal render mot skillens kopier; kildene dokumenterer ikke lokal rendering.
