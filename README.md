# swrl-ar-barriers

AR files (USDZ) for the 48-inch Divider planter seated on BC concrete
barriers — for the chat-only barrier test page. Not a live product page.

Naming: `divider-<barrier>-<colour>.usdz`

- Barriers: `median-810` (CMB), `pier-810` (CPB), `roadside-686` (CTB-3),
  `roadside-690` (CRB), `drainage-690` (CDB), `jersey`, `schmedium`
  (the renamed "Median" — internal slug kept).
- Colours: the 17 chart colours; base files are Millstone.

Build scripts live in the main workspace under
`colour-switcher/divider-48inch/barrier-test/` (build_barrier_usdz.py).
Every entry inside each .usdz is STORED (uncompressed) — iOS Quick Look
refuses compressed entries.

Published via GitHub Pages at https://swrl-drop.github.io/swrl-ar-barriers/
