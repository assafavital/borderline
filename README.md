# BORDERLINE

**Play daily:** https://borderline-daily.vercel.app

A daily geography game styled like a SIGINT geo-intelligence terminal.

Identify two neighboring countries from **only their shared land border** — always oriented North-up, with no coastlines or sea borders revealed initially.

## How It Plays

- **Daily World Rotation:** Deterministic full-cycle shuffle across all **314** sovereign land borders (157 countries, including microstates and overseas land borders) with zero repeats across the cycle.
- **Bordering Pairs Only:** Non-bordering country pairs are rejected without consuming a try.
- **Angular Flag Radar:** Wrong guesses appear around the polar compass reticle at their true geographic bearing relative to the mystery border, represented as compact flag pairs + miniature border outlines. Proximity is shown purely through radial pull and arrow strength (no `km` numbers).
- **Progressive Endpoint Reveal:** Each wrong guess automatically uncovers a small expanding radius around the start and end of the border, revealing adjacent land borders and coastlines inside the uncovered patch.

## Tech

- Zero-dependency static site (`index.html` + precompiled `styles.css`), 100% client-side.
- Real border & territory geometry extracted from [Natural Earth](https://www.naturalearthdata.com/) 1:50m TopoJSON (`world-atlas`), delta-encoded & gzip-compressed inline.
- Crisp 157-country WebP flag spritesheet bundled inline for consistent cross-platform rendering.
