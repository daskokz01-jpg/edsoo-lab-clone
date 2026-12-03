# Replica · round 4 · level `faithful`

**Score 58.1 (round 3: 59.4, ▼ 1.2) — NOT YET ✗**

| axis | score | gate |
|---|---|---|
| layout | 36.5 | ≥ 95 ✗ |
| style | 96.1 | ≥ 95 ✓ |
| pixels | 0.0 (32.58% differ) | ≥ 85 ✗ |
| motion | 100.0 | ≥ 90 ✓ |

- 1440x900: reference 1440×1516 · yours 1440×1558 (+42px tall) · 16.12% pixels differ
- 390x844: reference 390×2528 · yours 390×2467 (-61px tall) · 49.04% pixels differ

> Score went down since round 3. Undo the last change that made things worse before trying something new.

## Fix next (highest gain first)

1. **layout** · 8 elements sit 85px too high, starting at a [39,1509 284×175]. Likely cause: h1 "Виртуальные лабораторные и практические работы …" [39,1319 312×174] is 58px shorter than the reference — fix that and these follow. _[390x844]_ **(+19.9 layout)**
2. **layout** · 8 elements sit 43px too high, starting at a [39,292 284×175]. Likely cause: h1 "Виртуальные лабораторные и практические работы …" [39,102 312×174] is 29px shorter than the reference — fix that and these follow. _[390x844]_ **(+19.5 layout)**
3. **size** · yours is 1440×1558, the reference 1440×1516 (42px taller); everything outside the overlap counts as differing pixels. This usually follows from the findings above — if not, check the root's height, min-height and padding. _[1440x900]_ **(+13.5 pixels)**
4. **size** · yours is 390×2467, the reference 390×2528 (61px shorter); everything outside the overlap counts as differing pixels. This usually follows from the findings above — if not, check the root's height, min-height and padding. _[390x844]_ **(+12.1 pixels)**
5. **layout** · 11 elements sit 18px too low, starting at a [144,584 284×175]. Nothing before them changed size, so the spacing (margin / gap / padding) just before a differs. _[1440x900]_ **(+9.8 layout)**
6. **layout** · a [39,2307 284×175] — 14px too far right, 69px too high. Yours: [53,2238 284×175]. _[390x844]_ **(+2.2 layout)**
7. **layout** · div .subject-card [39,2307 284×175] — 14px too far right, 69px too high. Yours: [53,2238 284×175]. _[390x844]_ **(+2.2 layout)**
8. **layout** · a [144,1295 284×175] — 34px too low. Yours: [144,1329 284×175]. _[1440x900]_ **(+1.8 layout)**
9. **layout** · div .subject-card [144,1295 284×175] — 34px too low. Yours: [144,1329 284×175]. _[1440x900]_ **(+1.8 layout)**
10. **extra** · yours has a [159,23 200×42] (link); the reference has nothing like it there. Same on 2 more: a [359,23 169×42], a [527,46 249×19]. _[1440x900, 390x844]_ **(+1.7 layout)**
11. **layout** · a [39,1090 284×175] — 14px too far right, 27px too high. Yours: [53,1063 284×175]. _[390x844]_ **(+1.5 layout)**
12. **layout** · div .subject-card [39,1090 284×175] — 14px too far right, 27px too high. Yours: [53,1063 284×175]. _[390x844]_ **(+1.5 layout)**
13. **layout** · img <logo.svg> [54,23 203×38] — 11px too far right, 8px too high, 57px too wide. Yours: [65,15 260×38]. _[390x844]_ **(+1.0 layout)**
14. **layout** · img <logo.svg> [531,23 274×38] — 3px too far left, 25px too narrow. Yours: [527,23 249×38]. _[1440x900]_ **(+0.5 layout)**
15. **style** · div .subject-card [144,176 284×175] — background-image url("https://content.edsoo.ru/content/media/subject_cover/%D0%91%D0%B8%D0%BE%D0… (yours url("http://localhost:8767/assets/img/biology.jpg")). _[1440x900, 390x844]_ **(+0.4 style)**
16. **style** · div .subject-card [448,176 284×175] — background-image url("https://content.edsoo.ru/content/media/subject_cover/%D0%9C%D0%B0%D1%82%D0… (yours url("http://localhost:8767/assets/img/math.jpg")). _[1440x900, 390x844]_ **(+0.4 style)**
17. **style** · div .subject-card [752,176 284×175] — background-image url("https://content.edsoo.ru/content/media/subject_cover/%D0%A4%D0%B8%D0%B7%D0… (yours url("http://localhost:8767/assets/img/physics.jpg")). _[1440x900, 390x844]_ **(+0.4 style)**
18. **style** · div .subject-card [144,371 284×175] — background-image url("https://content.edsoo.ru/content/media/subject_cover/%D0%A5%D0%B8%D0%BC%D0… (yours url("http://localhost:8767/assets/img/chemistry.jpg")). _[1440x900, 390x844]_ **(+0.4 style)**
19. **style** · div .subject-card [144,887 284×175] — background-image url("https://content.edsoo.ru/content/media/subject_cover/%D0%91%D0%B8%D0%BE%D0… (yours url("http://localhost:8767/assets/img/biology.jpg")). _[1440x900, 390x844]_ **(+0.4 style)**
20. **style** · div .subject-card [448,887 284×175] — background-image url("https://content.edsoo.ru/content/media/subject_cover/%D0%9C%D0%B0%D1%82%D0… (yours url("http://localhost:8767/assets/img/math.jpg")). _[1440x900, 390x844]_ **(+0.4 style)**

…and 4 smaller ones in `issues.json`.

## Look at

- `sheets\1440x900.png` — reference | yours | diff (numbered boxes are hotspots)
- `sheets\1440x900-hot1.png`, `sheets\1440x900-hot2.png`, `sheets\1440x900-hot3.png`, `sheets\1440x900-hot4.png` — hotspots zoomed
- `sheets\390x844-1.png`, `sheets\390x844-2.png`, `sheets\390x844-3.png` — reference | yours | diff (numbered boxes are hotspots)
- `sheets\390x844-hot1.png`, `sheets\390x844-hot2.png`, `sheets\390x844-hot3.png`, `sheets\390x844-hot4.png` — hotspots zoomed
- `sheets\motion.png` — reference vs yours over time; `sheets\motion-worst.png` — the frame that differs most (0ms)

## Motion timing

- mean frame difference 12.18%, worst 12.18% at 0ms
