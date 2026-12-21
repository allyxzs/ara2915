# Contributing to ARA 2915 — Host

Thank you for helping the Host welcome people better. This is a local-first, trilingual (EN/PT/ES) Organization agent: a single `index.html` page with no build step, no account and no network dependency.

## Ground rules
- **Local-first:** data stays on the device. Do not add trackers, analytics, remote fonts, CDNs or calls that send guest, home or personal details anywhere.
- **i18n parity:** every user-facing string exists in English, Português (PT-BR) and Español with the same meaning. A change in one language is incomplete until the other two match; keep `README.md`, `README.pt-BR.md` and `README.es.md` in step.
- **Host focus:** welcome flow, guest readiness, seating, table, timing, house rules and farewell. Keep advice kind, concrete and usable at a real door, table and hallway.
- **Accessibility:** labels, focus order, contrast and touch targets must work for older guests and anyone using a screen reader or keyboard.

## Making a change
1. Edit `index.html` (or the docs) directly; there is nothing to install or build.
2. Open the page in a browser and walk the full flow in EN, PT and ES.
3. Run the checks:

   ```sh
   node tests/run.mjs
   ```

4. Update `docs/guide.md` and `examples/scenarios.md` when behaviour or wording changes, in all three languages.
5. Add a line to `CHANGELOG.md` under Unreleased.

## Pull requests
- One topic per pull request, with a clear title (for example `Add farewell checklist in PT/ES`).
- Describe what a host can now do that they could not before, and note the `node tests/run.mjs` result.
- CI (`.github/workflows/ci.yml`) runs the same test command on push and pull request; GitHub Pages deploys `main` via `.github/workflows/pages.yml`.

## Português
Contribuições devem manter o princípio local-first (dados no aparelho, sem rastreadores nem rede), a paridade i18n entre EN/PT/ES e o foco do Anfitrião: boas-vindas, convidados, lugares, mesa, tempos, regras da casa e despedida. Antes de enviar, abra a página nos três idiomas e rode `node tests/run.mjs`.

## Español
Las contribuciones deben mantener el principio local-first (datos en el dispositivo, sin rastreadores ni red), la paridad i18n entre EN/PT/ES y el foco del Anfitrión: bienvenida, invitados, asientos, mesa, tiempos, normas de la casa y despedida. Antes de enviar, abre la página en los tres idiomas y ejecuta `node tests/run.mjs`.
