# Distance freestyle: animated 3D swimming model

A free, interactive 3D model of freestyle (front crawl) technique for distance swimming, 400 m to 1500 m and open water. It runs in the browser with nothing to install. For swimmers, coaches and anyone studying swimming biomechanics.

**Open the model:** https://petenkristof.github.io/distance-freestyle-3d-model/

Play, step and orbit the swimmer. Presets for an ideal 1500 m stroke; measured elite 50, 100 and 200 m race models; models of what the major coaching and science books propose (Havriluk, Maglischo, Counsilman, Colwin, Gary Hall Sr hip-driven and shoulder-driven, Taormina, Resch, Swim Smooth, Hawke, Rushall) and the measured academic consensus; swim types; and styles traced from elite distance swimmers. Menus for kick, arm timing (IdC), breathing, head position, pull path, body and view. One model follows an elite man whose uneven arm strokes were measured and simulated (Cohen and others 2020). The "Power phase" button colours the part of the stroke where the force is greatest, with its source.

## Documents and tables

Written in our own words from the sources listed in each. Short quoted phrases are credited to their author. No book pages, figures or photographs are reproduced; read the originals for the full argument.

| Document | What it covers | Open |
|---|---|---|
| Freestyle experts compared | the full tables: books, theses, science papers, drag, kick, pull and push, breathing, hand entry, styles | [interactive page](https://petenkristof.github.io/distance-freestyle-3d-model/docs/freestyle-experts-compared.html) · [PDF](docs/freestyle-experts-compared-1920x1200.pdf) |
| Freestyle kick patterns compared | six-beat, four-beat, two-beat and crossover, source by source | [PDF](docs/freestyle-kick-patterns-compared.pdf) |
| Distance freestyle technique model | what the research supports, and the numbers behind the animation | [PDF](docs/distance-freestyle-technique-model.pdf) · [text](docs/distance-freestyle-technique-model.md) |
| Ideal distance crawl model, 1500 m and 4 to 6 km | the ideal stroke part by part, with evidence | [PDF](docs/ideal-distance-crawl-model-1500-m-and-4-to-6-km.pdf) · [text](docs/ideal-distance-crawl-model-1500-m-and-4-to-6-km.md) |
| Distance freestyle good style review | what separates good distance strokes | [PDF](docs/distance-freestyle-good-style-review.pdf) · [text](docs/distance-freestyle-good-style-review.md) |
| Crawl forces and drag review | propulsion and drag | [PDF](docs/crawl-forces-and-drag-review.pdf) · [text](docs/crawl-forces-and-drag-review.md) |
| Arm and elbow data, all authors | what each author says about the arm, with page numbers, and what the model does | [PDF](docs/arm-and-elbow-data-all-authors.pdf) · [text](docs/arm-and-elbow-data-all-authors.md) |
| Ideal stroke, measured data and choices | each setting of the ideal stroke against the measured studies | [PDF](docs/ideal-stroke-measured-data-and-choices.pdf) · [text](docs/ideal-stroke-measured-data-and-choices.md) |
| Havriluk check | his text, his drawings and his app compared with the model | [PDF](docs/havriluk-check.pdf) · [text](docs/havriluk-check.md) |
| How the swimmers are traced | tools, test scores, tuning issues, which styles are really traced | [text](docs/how-the-swimmers-are-traced.md) |
| Arm and hand angle data | measured angles through the stroke | [PDF](docs/arm-and-hand-angle-data.pdf) · [text](docs/arm-and-hand-angle-data.md) |
| Streamline and catch-up: books and science |  | [PDF](docs/streamline-catch-up-books-and-science.pdf) · [text](docs/streamline-catch-up-books-and-science.md) |
| Streamline and catch-up from the books |  | [PDF](docs/streamline-and-catch-up-from-the-books.pdf) · [text](docs/streamline-and-catch-up-from-the-books.md) |
| Rushall's view of ideal freestyle | short summary | [PDF](docs/rushalls-view-of-ideal-freestyle.pdf) · [text](docs/rushalls-view-of-ideal-freestyle.md) |
| Swimming science theses, open sources | where to read them free | [PDF](docs/swimming-science-theses-open-sources.pdf) · [text](docs/swimming-science-theses-open-sources.md) |

## Tracing the swimmers

- **Tools:** YOLOX-m finds the swimmer and RTMPose-x marks the joints, both as released, run with rtmlib and ONNX Runtime on a laptop's built-in graphics. Our own scripts turn the joints into arm paths.
- **Accuracy so far:** 88 % of joints within 5 % of the swimmer's length, on 136 hand-marked joints from 14 real clips. The elbow is weakest at 78 %.
- **Tuning issues:** training on computer-made swimmers (SwimXYZ) made it worse on real footage (68 %); turning each frame head-up helped (82 to 88 %); left and right limbs still get swapped, so kicks are counted by hand.
- **State:** the arms of 15 swimmers are traced from at least three clean pulls each; three of them (Titmus, Coughlin, Zhang Lin) are weak, with three pulls. The other swimmer styles borrow a reference arm, and each says why.

Details: [How the swimmers are traced](docs/how-the-swimmers-are-traced.md).

## Sources and limits

- Every claim cites its source (book and page, paper, thesis or race clip). Quotes are kept short. The books and papers themselves are not included; the reference tables link only to free copies online and DOIs.
- Each author model says what the author states and what is filled in. Pull paths are renderings of the authors' words and drawings.
- Swimmer styles come from competition footage: arm paths traced with a pose estimator for 15 swimmers, and kick beats counted by hand. They are approximations from broadcast video, not lab measurements.
- The default figure is an **SMPL-Body**: SMPL-Body was used for character animation courtesy of the Max Planck Institute for Intelligent Systems. Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see the [SMPL-Body licence](https://smpl.is.tue.mpg.de/license.html)). Changed here: one fixed distance-swimmer build (no shape space included), fingers closed, a finger-spread shape added.
- The other realistic option is [Anny](https://github.com/naver/anny) (NAVER LABS 2025; code Apache-2.0, built on the MakeHuman mesh, which is CC0), exported with a male distance swimmer's build. The Mannequin option is the Xbot figure from the [three.js](https://github.com/mrdoob/three.js) examples, loaded from the three.js repository when chosen. The page uses three.js r128 from a CDN.
- The **Skeleton** option uses bones from [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html): "BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International" ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Changed here: arms re-posed out to the side, meshes simplified, the long arm and leg bones stretched along their length to the model's segment lengths, each bone fixed to its joint, finger-spread shape added.
