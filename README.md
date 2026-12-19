# Distance freestyle: animated 3D model

An animated 3D model of front crawl for distance swimming (400 m to 1500 m and open-water distances).

**Open the model:** https://petenkristof.github.io/distance-freestyle-3d-model/

Play, step and orbit the swimmer. Presets for an ideal 1500 m stroke; measured elite 50, 100 and 200 m race models; models of what the major coaching and science books propose (Havriluk, Maglischo, Counsilman, Colwin, Gary Hall Sr hip-driven and shoulder-driven, Taormina, Swim Smooth, Hawke, Rushall) and the measured academic consensus; swim types; and styles traced from elite distance swimmers. Menus for kick, arm timing (IdC), breathing, head position, pull path, body and view.

## Sources and limits

- Every claim cites its source (book and page, paper, thesis or race clip). Quotes are kept short. The books and papers themselves are not included; the reference tables link only to free copies online and DOIs.
- Each author model says what the author states and what is filled in. Pull paths are renderings of the authors' words and drawings.
- Swimmer styles come from competition footage: hand paths traced with a pose estimator and kick beats counted by hand. They are approximations from broadcast video, not lab measurements.
- The default figure is an **SMPL-Body**: SMPL-Body was used for character animation courtesy of the Max Planck Institute for Intelligent Systems. Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see the [SMPL-Body licence](https://smpl.is.tue.mpg.de/license.html)). Changed here: one fixed distance-swimmer build (no shape space included), fingers closed, a finger-spread shape added.
- The other realistic option is [Anny](https://github.com/naver/anny) (NAVER LABS 2025; code Apache-2.0, built on the MakeHuman mesh, which is CC0), exported with a male distance swimmer's build. The Mannequin option is the Xbot figure from the [three.js](https://github.com/mrdoob/three.js) examples, loaded from the three.js repository when chosen. The page uses three.js r128 from a CDN.
- The **Skeleton** option uses bones from [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html): "BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International" ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Changed here: arms re-posed out to the side, meshes simplified, the long arm and leg bones stretched along their length to the model's segment lengths, each bone fixed to its joint, finger-spread shape added.
