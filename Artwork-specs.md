What size / resolution should the tile artwork use?
I would retain the 255 × 255 px source artwork, but change the scale at which its details are designed.

At 390 CSS pixels, your 255 px sprites are displayed at approximately:
- 43 × 43 CSS px on a 9 × 9 board.
- 35 × 35 CSS px on an 11 × 11 board.

Recommended detail sizes assuming a 255 × 255 px source sprite:
Artwork feature | Source width | Displayed at 35–43 CSS px

Hairline | 3 px | 0.4–0.5 px
Thin branch | 6 px | 0.8–1.0 px
Main branch | 12 px | 1.6–2.0 px
Small leaf | 18 px | 2.5–3.0 px
Flower or prominent leaf | 30 px | 4.1–5.1 px

