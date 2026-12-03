# Replica blueprint — Интерактивные виртуальные лабораторные и практические работы на углубленном уровне основного общего образования

Source: https://content.edsoo.ru/lab/subject/2/ · action `load` · level `faithful` · captured 2026-12-03T20:26:44.679Z

Build from these measurements, not from memory or habit: every value was read from the rendered page. Boxes are `[x,y w×h]` in CSS px from the root's top-left; `#n` ids point into `<viewport>/blueprint.json`. Look at `1440x900/shot.png` alongside this file.

## Tokens (1440x900)

- fonts: Roboto (400, 600) · Arial (400)
- type scale (size/line-height px): 24/normal · 16/27.2 · 16/normal · 13.3/normal · 13/22.1
- text colors: #000000 ×25 · #ffffff ×13 · #00b3ff ×2 · #0000ee ×1 · #ffffff40 ×1
- backgrounds: #777777 ×11 · #d3d3d3 ×11 · #000000 ×1 · #00b3ff ×1
- background images: linear-gradient(#0000, #000000bf) ×1 · url("https://content.edsoo.ru/content/media/lab_cover/phys_01.png") ×1 · url("https://content.edsoo.ru/content/media/lab_cover/phys_02.png") ×1 · url("https://content.edsoo.ru/content/media/lab_cover/phys_03.png") ×1 · url("https://content.edsoo.ru/content/media/lab_cover/phys_04.png") ×1 · url("https://content.edsoo.ru/content/media/lab_cover/phys_05.png") ×1
- borders: —
- radii: 10px ×23 · 0px 0px 10px 10px ×12 · 3px ×5 · 26px ×2 · 100px ×1 · 100% ×1
- shadows: #233c5033 1px 0px 8px 0px ×22
- spacing in use (padding/gap px): 10 ×47 · 7 ×20 · 15 ×4 · 22.4 ×3 · 5 ×2 · 35 ×1 · 20 ×1
- media: img https://content.edsoo.ru/content/static/web/img/logo-minprosvet%402x.png 202×38 · img https://content.edsoo.ru/content/static/web/img/ismo_logo2.png 170×38 · img https://content.edsoo.ru/content/static/web/img/logo.svg 274×38 · svg 24×24 · svg 18×18 · svg 18×18 · svg 18×18 · svg 18×18 · svg 18×18 · video https://content.edsoo.ru/content/media/subject_video/Motiv_physics.mp4 1152×648 · svg 18×18

## Outline (1440x900, root 1440×1887)

- img.header-left media <https://content.edsoo.ru/content/static/web/img/logo-minprosvet%402x.png> [159,23 202×38] · pad 0 22.4 0 0 #0
- img.header-left media <https://content.edsoo.ru/content/static/web/img/ismo_logo2.png> [361,23 170×38] · pad 0 22.4 0 0 #1
- img.header-center media <https://content.edsoo.ru/content/static/web/img/logo.svg> [531,23 274×38] · pad 0 22.4 0 0 #2
- h1 heading "Физика" [144,102 1152×32] · 600 24/normal Roboto · #000000 #3
  - a link [144,105 24×29] · 600 24/normal Roboto · #0000ee · underline #4
    - svg media [144,104 24×24] · inline svg in blueprint.json (#5) #5
  - span text "Физика" [184,102 85×29] · 600 24/normal Roboto · #000000 #6
- div.plyr.plyr--full-ui.plyr--video box [144,154 1152×400] · bg #000000 · radius 10px · flex column gap 0 ai center #7
  - div.plyr__controls box [144,477 1152×77] · bg-image linear-gradient(#0000, #000000bf) · radius 0px 0px 10px 10px · pad 35 10 10 10 · flex row gap 0 jc flex-end ai center · absolute #8
    - button.plyr__controls__item.plyr__control button "Play" [154,512 32×32] · 400 16/27.2 Roboto · #ffffff · center · radius 3px · pad 7 7 7 7 #9
      - svg media [161,519 18×18] · inline svg in blueprint.json (#10) #10
      - span.label--not-pressed.plyr__sr-only text "Play" [170,537 1×1] · 400 16/27.2 Roboto · #ffffff · center · absolute #11
    - input field "0" [191,518 831×19] · 400 13.3/normal Arial · #00b3ff · radius 26px #12
    - progress.plyr__progress__buffer text "% buffered" [191,525 831×5] · 400 16/27.2 Roboto · #ffffff40 · center · radius 100px · absolute #13
    - div.plyr__controls__item.plyr__time--current.plyr__time text "-03:55" [1024,517 46×22] · 400 13/22.1 Roboto · #ffffff · center · pad 0 5 0 5 #14
    - div.plyr__controls__item.plyr__volume layout [1073,512 110×32] · flex row gap 0 ai center #15
      - button.plyr__control button "Mute" [1073,512 32×32] · 400 16/27.2 Roboto · #ffffff · center · radius 3px · pad 7 7 7 7 #16
        - svg media [1080,519 18×18] · inline svg in blueprint.json (#17) #17
        - span.label--not-pressed.plyr__sr-only text "Mute" [1089,537 1×1] · 400 16/27.2 Roboto · #ffffff · center · absolute #18
      - input field "1" [1110,518 68×19] · 400 13.3/normal Arial · #00b3ff · radius 26px #19
    - div.plyr__controls__item.plyr__menu layout [1185,512 32×32] · flex row gap 0 #20
      - button.plyr__control button "Settings" [1185,512 32×32] · 400 16/27.2 Roboto · #ffffff · center · radius 3px · pad 7 7 7 7 #21
        - svg media [1192,519 18×18] · inline svg in blueprint.json (#22) #22
        - span.plyr__sr-only text "Settings" [1201,537 1×1] · 400 16/27.2 Roboto · #ffffff · center · absolute #23
    - button.plyr__controls__item.plyr__control button "PIP" [1220,512 32×32] · 400 16/27.2 Roboto · #ffffff · center · radius 3px · pad 7 7 7 7 #24
      - svg media [1227,519 18×18] · inline svg in blueprint.json (#25) #25
      - span.plyr__sr-only text "PIP" [1236,537 1×1] · 400 16/27.2 Roboto · #ffffff · center · absolute #26
    - button.plyr__controls__item.plyr__control button "Enter fullscreen" [1254,512 32×32] · 400 16/27.2 Roboto · #ffffff · center · radius 3px · pad 7 7 7 7 #27
      - svg media [1261,519 18×18] · inline svg in blueprint.json (#28) #28
      - span.label--not-pressed.plyr__sr-only text "Enter fullscreen" [1270,537 1×1] · 400 16/27.2 Roboto · #ffffff · center · absolute #29
  - video media <https://content.edsoo.ru/content/media/subject_video/Motiv_physics.mp4> [144,154 1152×648] #30
  - button.plyr__control.plyr__control--overlaid button "Play" [696,330 48×48] · 400 16/27.2 Roboto · #ffffff · center · bg #00b3ff · radius 100% · pad 15 15 15 15 · absolute · opacity 0.9 · seen at opacity 0.9 #31
    - svg media [713,345 18×18] · seen at opacity 0.9 · inline svg in blueprint.json (#32) #32
    - span.plyr__sr-only text "Play" [720,363 1×1] · 400 16/27.2 Roboto · #ffffff · center · absolute · seen at opacity 0.9 #33
- h1 heading "Выберите лабораторную работу" [144,574 1152×29] · 600 24/normal Roboto · #000000 #34
- div.items-container layout [144,619 1152×1260] · flex row wrap gap 20 #35
  - a link "Изучение механического движения тела" [144,619 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #36
    - div.item-card box [144,619 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_01.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #37
      - div.item-title text "Изучение механического движения тела" [144,811 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #38
  - a link "Исследование различных видов сил. Экспериментальное определение величины гравит…" [464,619 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #39
    - div.item-card box [464,619 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_02.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #40
      - div.item-title text "Исследование различных видов сил. Экспериментальное определение величины гравит…" [464,811 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #41
  - a link "Проверка закона сохранения импульса и закона сохранения энергии" [784,619 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #42
    - div.item-card box [784,619 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_03.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #43
      - div.item-title text "Проверка закона сохранения импульса и закона сохранения энергии" [784,811 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #44
  - a link "Изучение механических колебаний" [144,939 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #45
    - div.item-card box [144,939 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_04.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #46
      - div.item-title text "Изучение механических колебаний" [144,1131 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #47
  - a link "Исследование процессов перехода веществ из одного агрегатного состояния в другое" [464,939 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #48
    - div.item-card box [464,939 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_05.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #49
      - div.item-title text "Исследование процессов перехода веществ из одного агрегатного состояния в другое" [464,1131 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #50
  - a link "Изучение видов теплопередачи" [784,939 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #51
    - div.item-card box [784,939 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_06.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #52
      - div.item-title text "Изучение видов теплопередачи" [784,1131 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #53
  - a link "Определение КПД простых механизмов и тепловой машины" [144,1259 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #54
    - div.item-card box [144,1259 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_07.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #55
      - div.item-title text "Определение КПД простых механизмов и тепловой машины" [144,1451 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #56
  - a link "Изучение последовательного и параллельного соединения проводников. Проверка зак…" [464,1259 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #57
    - div.item-card box [464,1259 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_08.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #58
      - div.item-title text "Изучение последовательного и параллельного соединения проводников. Проверка зак…" [464,1451 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #59
  - a link "Изучение действия магнитного поля на проводник с током, изучение явления электр…" [784,1259 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #60
    - div.item-card box [784,1259 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_08_T1ngank.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #61
      - div.item-title text "Изучение действия магнитного поля на проводник с током, изучение явления электр…" [784,1451 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #62
  - a link "Проверка закона отражения света и закона преломления света. Получение изображен…" [144,1579 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #63
    - div.item-card box [144,1579 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/phys_10.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #64
      - div.item-title text "Проверка закона отражения света и закона преломления света. Получение изображен…" [144,1771 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #65
  - a link "Изучение волновых свойств света: дисперсии, дифракции, интерференции и поляриза…" [464,1579 300×300] · 400 16/normal Roboto · #000000 · radius 10px · shadow #233c5033 1px 0px 8px 0px #66
    - div.item-card box [464,1579 300×300] · bg #777777 · bg-image url("https://content.edsoo.ru/content/media/lab_cover/image_2021-12-23_01-52-00.png") · radius 10px · shadow #233c5033 1px 0px 8px 0px · flex column gap 0 jc flex-end #67
      - div.item-title text "Изучение волновых свойств света: дисперсии, дифракции, интерференции и поляриза…" [464,1771 300×108] · 400 16/normal Roboto · #000000 · bg #d3d3d3 · radius 0px 0px 10px 10px · pad 10 10 10 10 #68
