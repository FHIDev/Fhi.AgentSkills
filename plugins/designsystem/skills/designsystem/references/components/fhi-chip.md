# fhi-chip

Viser en valgt verdi som brukeren kan klikke på for å fjerne, for eksempel et
aktivt filter. Innført i v0.48.0. Interaktiv (rolle `button`). Ikke form-assosiert.

```typescript
import '@folkehelseinstituttet/designsystem/fhi-chip';
```

`fhi-chip` importerer selv `fhi-label` og `fhi-icon-x`, som den bruker internt.

**Når brukes Chip** (fra docs): for å vise hvilke filtre som er aktive og la
brukeren fjerne dem. For ikke-interaktiv kategorimerking, bruk
[`fhi-tag`](fhi-tag.md).

## API

Komponenten har ingen attributter eller properties, og dermed ingen farge-,
størrelses- eller `disabled`-variant.

| Slot | Beskrivelse |
|------|-------------|
| Default | Tekstinnholdet i chipen |

| Event | Beskrivelse |
|-------|-------------|
| `click` | Utløses ved museklikk, ved Enter og når mellomromstasten slippes |

Tastaturaktivering sender en `MouseEvent` av typen `click` med `bubbles: true`
og `composed: true`.

## Atferd

- Chipen fjerner **ikke** seg selv. Lytt på `click` og fjern elementet, eller
  oppdater tilstanden som rendrer chipene, i egen kode.
- Rollen `button` settes via `ElementInternals`, ikke som `role`-attributt.
- Chipen får `tabindex="0"` når `tabindex` ikke er satt fra før. En
  eksisterende verdi beholdes.
- X-ikonet rendres av komponenten. Slotten er for tekst.

## Tilgjengelighet

Upstream-eksempelet gir hver chip `aria-label="Fjern {verdi}"` og legger
chipene i en liste (`<ul>`/`<li>`).

## Eksempel

```html
<ul id="filters" style="display: flex; flex-wrap: wrap; gap: var(--fhi-spacing-100); list-style: none; margin: 0; padding: 0;">
  <li><fhi-chip aria-label="Fjern Influensa">Influensa</fhi-chip></li>
  <li><fhi-chip aria-label="Fjern Meslinger">Meslinger</fhi-chip></li>
</ul>

<script>
  document.getElementById('filters').addEventListener('click', e => {
    const chip = e.target.closest('fhi-chip');
    if (chip) chip.closest('li').remove();
  });
</script>
```

[Dokumentasjon](https://designsystem.fhi.no/?path=/docs/komponenter-chip--docs)
