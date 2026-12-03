# Replica · round 2 · level `faithful`

**Score 48.8 — NOT YET ✗**

| axis | score | gate |
|---|---|---|
| layout | 2.7 | ≥ 95 ✗ |
| style | 92.5 | ≥ 95 ✗ |
| pixels | 0.0 (40.35% differ) | ≥ 85 ✗ |
| motion | 100.0 | ≥ 90 ✓ |

- 1440x900: reference 1440×1516 · yours 1440×1494 (-22px tall) · 28.76% pixels differ
- 390x844: reference 390×2528 · yours 390×2403 (-125px tall) · 51.94% pixels differ

## Fix next (highest gain first)

1. **missing** · div .subject-card [144,176 284×175] (box) has no counterpart in yours. Same on 9 more: div .subject-card [448,176 284×175], div .subject-card [752,176 284×175], div .subject-card [144,371 284×175], …. _[1440x900, 390x844]_ **(+38.5 layout)**
2. **size** · yours is 390×2403, the reference 390×2528 (125px shorter); everything outside the overlap counts as differing pixels. This usually follows from the findings above — if not, check the root's height, min-height and padding. _[390x844]_ **(+24.7 pixels)**
3. **layout** · 4 elements sit 144px too far right, starting at a [144,176 284×175]. Nothing before them changed size, so the spacing (margin / gap / padding) just before a differs. _[1440x900]_ **(+16.7 layout)**
4. **layout** · 5 elements sit 43px too high, starting at a [39,292 284×175]. Likely cause: h1 "Виртуальные лабораторные и практические работы …" [39,102 312×174] is 29px shorter than the reference — fix that and these follow. _[390x844]_ **(+12.9 layout)**
5. **size** · yours is 1440×1494, the reference 1440×1516 (22px shorter); everything outside the overlap counts as differing pixels. This usually follows from the findings above — if not, check the root's height, min-height and padding. _[1440x900]_ **(+7.3 pixels)**
6. **layout** · 3 elements sit 78px too low, starting at a [39,1509 284×175]. Nothing before them changed size, so the spacing (margin / gap / padding) just before a differs. _[390x844]_ **(+6.6 layout)**
7. **missing** · a [39,2307 284×175] (link) with 1 thing inside (div .subject-card) has no counterpart in yours. _[390x844]_ **(+4.4 layout)**
8. **style** · div .subject-card [39,1509 284×175] — font-family none (yours Roboto) · font-size none (yours 16) · font-weight none (yours 400) · line-height none (yours normal) · color none (yours #000000) · background-image url("https://content.edsoo.ru/content/media/subject_cover/%D0%91%D0%B8%D0%BE%D0… (yours url("http://localhost:8767/assets/img/biology.jpg")) · box-shadow none (yours #233c5033 1px 0px 8px 0px). _[390x844]_ **(+2.7 style)**
9. **layout** · h1 "Виртуальные лабораторные и практические работы …" [39,1319 312×174] — 19px too far left, 59px too high, 38px too wide, 58px too short. Yours: [20,1260 350×116]. _[390x844]_ **(+2.2 layout)**
10. **layout** · a [39,2094 284×175] — 14px too far right, 96px too low. Yours: [53,2190 284×175]. _[390x844]_ **(+2.2 layout)**
11. **layout** · div .subject-card [39,1509 284×175] — 14px too far right, 117px too high. Yours: [53,1392 284×175]. _[390x844]_ **(+2.2 layout)**
12. **layout** · h1 "Виртуальные лабораторные и практические работы …" [144,102 1152×58] — 144px too far right, 2px too low, 288px too narrow. Yours: [288,104 864×58]. _[1440x900]_ **(+2.1 layout)**
13. **layout** · h1 "Виртуальные лабораторные и практические работы …" [144,813 1152×58] — 144px too far right, 14px too high, 288px too narrow. Yours: [288,799 864×58]. _[1440x900]_ **(+2.1 layout)**
14. **layout** · a [752,887 284×175] — 160px too far left, 181px too low. Yours: [592,1068 284×175]. _[1440x900]_ **(+2.1 layout)**
15. **layout** · a [752,176 284×175] — 160px too far left, 197px too low. Yours: [592,373 284×175]. _[1440x900]_ **(+2.1 layout)**
16. **extra** · yours has a [159,23 200×42] (link); the reference has nothing like it there. Same on 2 more: a [359,23 169×42], a [527,46 249×19]. _[1440x900, 390x844]_ **(+1.7 layout)**
17. **style** · a [448,176 284×175] — background-image none (yours url("http://localhost:8767/assets/img/math.jpg")). Same on 1 more: a [448,887 284×175]. _[1440x900, 390x844]_ **(+1.0 style)**
18. **style** · a [144,371 284×175] — background-image none (yours url("http://localhost:8767/assets/img/physics.jpg")). Same on 1 more: a [144,1082 284×175]. _[1440x900, 390x844]_ **(+1.0 style)**
19. **style** · a [752,887 284×175] — background-image none (yours url("http://localhost:8767/assets/img/chemistry.jpg")). Same on 1 more: a [752,176 284×175]. _[1440x900, 390x844]_ **(+1.0 style)**
20. **layout** · img <logo.svg> [54,23 203×38] — 11px too far right, 8px too high, 57px too wide. Yours: [65,15 260×38]. _[390x844]_ **(+1.0 layout)**

…and 4 smaller ones in `issues.json`.

## Look at

- `sheets\1440x900.png` — reference | yours | diff (numbered boxes are hotspots)
- `sheets\1440x900-hot1.png`, `sheets\1440x900-hot2.png`, `sheets\1440x900-hot3.png`, `sheets\1440x900-hot4.png` — hotspots zoomed
- `sheets\390x844-1.png`, `sheets\390x844-2.png`, `sheets\390x844-3.png` — reference | yours | diff (numbered boxes are hotspots)
- `sheets\390x844-hot1.png`, `sheets\390x844-hot2.png`, `sheets\390x844-hot3.png`, `sheets\390x844-hot4.png` — hotspots zoomed
- `sheets\motion.png` — reference vs yours over time; `sheets\motion-worst.png` — the frame that differs most (0ms)

## Motion timing

- mean frame difference 25.50%, worst 25.50% at 0ms
