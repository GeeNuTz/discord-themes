# Changelog

Themes are versioned per theme, not per repository: Aetheris and Comfy Deep move independently, and
`themes-v1.0.0` is the bundle that collects whatever each of them currently ships.

## themes-v1.0.1 — 2026-12-10 · bundle

Documentation and evidence release; no theme file changed.

### 🛠️ Maintenance & Refactoring
- README rebuilt to the project standard; screenshots, credits and the evidence ledger linked from it.
- `CREDITS.md` added: ClearVision (Aetheris base), Vencord/Vesktop and Revenge as hosts.

## themes-v1.0.0 — 2026-11-23 · bundle

First bundle release: every build in the repository, in one place.

- **Aetheris 5.3.1** — `Aetheris.theme.css`, `Aetheris-BG.theme.css`, `Aetheris-Deep.theme.css`
  plus the matching `*-Revenge.json` manifests.
- **Comfy Deep 1.0.1** — `ComfyDeep.theme.css` and `ComfyDeep-Revenge.json`.

Desktop install: paste a `.theme.css` raw URL into *Themes → Online Themes* (Vencord / Vesktop).
Mobile install: paste a `*-Revenge.json` raw URL into Revenge.

## comfy-deep-v1.0.1 — 2026-11-22

- Fixed contrast on the muted text used in the member list and the composer placeholder.
- Revenge manifest brought in line with the Aetheris one (same keys, same load order).

## aetheris-v5.3.1 — 2026-11-22

- Deep build: sidebar and chat background split so the gradient stops washing out timestamps.
- BG build: background image layer fixed for the new Vesktop title bar.
- All three builds keep their own `*-Revenge.json` so a mobile install never pulls the wrong palette.
