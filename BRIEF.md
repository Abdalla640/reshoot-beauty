# Reshoot — recreation brief (Abdullah, 2026-12-19)

Full brief supplied in conversation; implemented in index.html. Key fidelity points:

- Brand Reshoot, fictional AI beauty-photography studio; Lunelle skincare (lavender dropper, lavender tube, blush jar, white caps, serif labels), recurring olive-skin freckled model, dark low bun.
- Mood: soft luminous blush-and-lilac editorial, large light Inter, Instrument Serif Italic single-word accents, rounded corners, pale lilac pills.
- One index.html inline CSS/JS; GSAP 3.12.5, ScrollTrigger 3.12.5, SplitType 0.3.4 exact CDNs; self-hosted assets/fonts/inter-var.woff2 + instrument-serif-italic.woff2.
- Ten AI image sheets via images.higgs.ai proxy (exact encoded cloudfront URLs, per-sheet w, q=85), cropped cell-by-cell: 8px inset, cover scale k=max(ew/w,eh/h), focal fx/fy default .5, shared ResizeObserver, data-img="sheet:index".
- Structure: preloader (stepped counter 0,17,35,58,76,89,100; 4 portraits hard-cut .5s; returning 1/5 + "Synced"); fixed header (logo, centre lilac pill Menu/theme/scroll%, sign-in, Get started); menu panel growing from pill with scramble label + burger X; hero 100svh orbiting ring 8 cards 32s counter-rotating upright, headline "Your shelves, radiantly re-shot.", looping chips, ©2026, scroll down; How it works heading + crawling phrases + Trusted by marquee 10 wordmarks; AI Beauty Photoshoots 70rem panel, base:0 input → arrow → dark dashboard 5×2, cells 1/4/7 selected, spark button, alt collage ≤991; Four steps 100vh pastel slides s1–s4 gradients, headlines/numbers/bullets/cards per brief table, pinned 3D tip rotationX40 scale.7 random ±5° fade.
- Themes: blush light default body.light, night alternative, toggle persists localStorage reshoot-light.
- Fluid root font-size five rules (1rem=16px at 1728), type scale vars + 991/767 overrides.
- Colour tokens night/blush exactly as brief table; fixed dashboard/step colours; gradients hero fades, how mask, marquee fades, step s1–s4.
- Responsive ≤991 and ≤767 per brief; reduced-motion per section 9.
- Acceptance: section 10 checklist verified in build report.
