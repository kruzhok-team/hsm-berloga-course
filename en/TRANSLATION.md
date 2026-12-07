# Notes on the English translation

The English version translates the Russian course at commit `27d1fad` (2026-12-03). It
mirrors the layout of the repository root:

```
en/
├── README.md, 01-…13-*.md        the modules, same file names as the Russian ones
├── images/                       the figures (translated where they carry text)
├── diagrams/<N>/*.graphml        the course diagrams with English names
│            *.svg                exported from the graphml (see below)
└── intro-workshop/
    ├── workshop-guide.md         the introductory workshop script
    ├── images/                   its figures
    └── slides/                   the slide deck (pptx) and its PDF
```

## Terminology

The terms follow the English equivalents given by the standards: ПНСТ 984-2024 (section 3)
and ПНСТ 983-2024 (the index of English equivalents), as in the English version of
`hsm-arduino-course`.

| Russian | English |
|---|---|
| ПРИМС (программирование расширенных иерархических машин состояний) | HSM (extended hierarchical state machine programming) |
| машина состояний | state machine |
| состояние (простое, составное, дочернее, родительское) | state (simple, composite, child, parent) |
| начальное псевдосостояние / конечное состояние | initial pseudostate / final state |
| переход (внешний, внутренний, локальный) | transition (external, internal, local) |
| событие | event |
| ограждающее условие | guard condition (guard) |
| действие, команда; поведение входа / выхода | action, command; entry / exit behavior |
| киберфизическая система | cyber-physical system |
| модуль (курса); комментарий для педагога | module; Notes for the teacher |

`entry/`, `exit/`, `else` and the other notation keywords are never translated.

## Conventions

- **The game.** "Berloga: Apiary Defence" (full title) and "Apiary Defence" (short title) in
  quotes; Berloga, the platform, without quotes.
- **Positions.** The two course positions are capitalized: Tactician and Programmer (also in
  the workshop, where the Russian sometimes writes them in lowercase); a generic "programmer"
  is lowercase. The engineer positions are lowercase: research engineer, control engineer,
  development engineer. The bear's traditions in the game: Beekeeper, Constructor,
  Programmer.
- **Drones and levels.** The drone types, including the enemy insectobots, are capitalized
  and quoted: "Stapler", "Autoborder", "Smoker", "Generator", "Ant", "Bombardier Beetle",
  "Wasp", "Rhino", "Decoy Drone"; so are the levels: the "Polygon", the "Tutorial" and
  "Endless" levels.
- **Transitions.** External, internal and local *transitions*; an event triggers a
  transition (never "internal event" for an internal transition).
- **Game modules.** The game is Russian-only. Its modules, events, commands and parameters
  are named by the English identifiers of the game developers' table (current names), e.g.
  `Scaner.TargetAcquired`, `Navigation.MoveFromTarget()`, `Timer.Tick1S`,
  `TargetAnalyser.DistanceTo`, `General` / `Entry`; the label shown on the screen follows in
  parentheses at its first mention in each module: `Timer.Elapsed` (*Таймер.Истёк*). When the
  Russian text or a screenshot shows an older label («Сенсор», «МодульДвижения»,
  «ДистанцияДоЦели»), the current English identifier is used with the label as shown. The
  game's own interface labels on the screenshots stay Russian, e.g. the entry marker «ВХОД».
- **Names.** The states, events and actions have the English names of `diagrams/*.graphml`
  and of the relabelled figures; the microwave and the smart greenhouse use the same names
  as the English `hsm-arduino-course`.
- **Links.** Russian-language pages, videos and other external resources are marked with the italicized note *(content in Russian)* immediately after the link (or after the link text). Use Markdown italics: `*(content in Russian)*`.
- **Spelling.** US English (except the proper name "Apiary Defence"); decimal point; SI units
  with a space.

## Figures

| Figures | How they were made |
|---|---|
| `diagrams/*/*.svg` | the translated graphml exported with CyberiadaPro |
| drawings, schemes, charts and HSM figures with typed text | the labels relabelled |
| annotated game screenshots (`apiary-game-window.jpg`, `apiary-program-editor.png`, `drone-devices.png`) | the callouts relabelled, the game interface stays Russian |
| game editor screenshots | the program titles and state names relabelled; the interface (`ВХОД`, buttons, icons) stays Russian |
| game screenshots and interface (`apiary-ant.jpg`, `apiary-led-debugging.jpg`, `apiary-polygon.jpg`, `apiary-stepler-card.jpg`, `apiary-wave-honey.png`, `stepler-info-panel.jpg`, `stepler-on-field.jpg`), the comics (`apiary-comics-*.jpg`) and the posters (`*-infographic.png`) | kept Russian, the text gives the labels |
| game start menu (`apiary-start-menu.jpg`) | English UI screenshot |
| handwritten sketch `ant-handmade-diagram.jpg` | redrawn with English labels in a handwritten blue-ink style |
| photos and figures without Russian text | copied |
| `intro-workshop/slides/workshop-slides.pptx` | the slide texts translated; the pictures of slides 3, 4, 10–13 replaced by the English figures; the comics (2) and the info panel (9) kept |
| `intro-workshop/slides/workshop-slides.pdf` | the Russian PDF pages with the texts and pictures replaced (raster, 144 dpi) |

The relabelled text uses free fonts close to the originals: Comfortaa (drawings), Exo 2 (game
screens), Roboto Condensed, PT Sans (slides), Permanent Marker.

## Updating

1. Translate the changed passages of the Russian module into `en/` keeping the names above.
2. Diagrams: translate the names in `diagrams/<N>/<name>.graphml` into
   `en/diagrams/<N>/<name>.graphml`, then export the SVG with the CyberiadaPro editor:
   `CyberiadaHSM-Editor/graphml2svg.sh en/diagrams/<N>/<name>.graphml`.
3. Figures with text: replace the labels so that they match the names used in the text.
4. Slides: edit the English pptx and export the PDF from it; `intro-workshop/images/` shares
   `apiary-game-window.jpg` and `program-editor.png` (= `images/apiary-program-editor.png`)
   with the modules.
