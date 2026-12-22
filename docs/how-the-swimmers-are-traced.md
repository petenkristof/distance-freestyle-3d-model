# How the swimmers are traced, and what went wrong on the way

The swimmer styles in the 3D model come from underwater race footage. This page says which tools were used, how well they worked, and what is still unsolved. The footage itself is not included.

## What we use

| Step | Tool | Notes |
|---|---|---|
| Finding underwater shots in long race videos | an image and text model that sorts single frames, then a cut | only clips that show the stroke clearly are kept |
| Finding the swimmer in the picture | [YOLOX-m](https://github.com/Megvii-BaseDetection/YOLOX), trained on people in photos and art (HumanArt) | checked again every few frames; between checks the box follows the joints |
| Marking the joints | [RTMPose-x](https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose), 384 x 288, Body7 weights, as released | 17 points: shoulders, elbows, wrists, hips, knees, ankles, face |
| Running both | [rtmlib](https://github.com/Tau-J/rtmlib) and ONNX Runtime with DirectML | runs on an ordinary laptop's built-in Intel graphics |
| Turning joints into an arm path | our own scripts | wrist and elbow relative to the shoulder, scaled by arm length, averaged over the usable pulls |

## Why the largest standard model

We marked 136 visible joints by eye on 23 random frames from 14 real clips, before running any model. The table shows how many landed within 5 % of the swimmer's length.

| Model | All joints | Wrist | Elbow | Knee | Ankle |
|---|---|---|---|---|---|
| RTMPose medium, as released | 81 % | 76 % | 78 % | 81 % | 89 % |
| RTMPose medium, trained further on computer-made swimmers | 68 % | 69 % | 74 % | 38 % | 72 % |
| **RTMPose largest (x), as released** | **88 %** | **90 %** | **78 %** | **86 %** | **100 %** |

This is a small sample marked by one eye, so treat it as a guide. Left and right mix-ups were not counted.

## Tuning issues

1. **Training on computer-made swimmers made it worse.** We trained RTMPose medium on [SwimXYZ](https://g-fiche.github.io/research-pages/swimxyz/) crawl pictures. It improved a lot on that kind of picture and got worse on real water, bubbles and broadcast blur. We do not use it.
2. **Swimmers lie flat; the model expects people standing up.** Turning each picture so the swimmer's head points up raised the largest model from 82 % to 88 % with no training. The angle is worked out for every frame from the hips and shoulders.
3. **The elbow is the weakest arm joint** (78 %). Bubbles and the body hide it in mid-pull, and it is the joint that matters most for the pull shape.
4. **Left and right get swapped.** From the side, both ankles or both wrists can land on the same visible limb. Kick beats are therefore counted by hand, not by the tracker.
5. **Side view only gives two dimensions.** Forward and depth can be read. Distance from the midline cannot, and it is filled in from other sources.
6. **Camera tilt changes the body angle.** Only level shots are used for body and leg angles.
7. **Broadcast video is short, compressed and often slowed down.** Repeated frames are skipped, and many clips give only one or two usable pulls.
8. **The tracer slowed down the longer it stayed open**, from about 8 to 25 minutes for clips of similar length. Starting it fresh for each clip avoids this.
9. **Elbow flicker.** Early models had an elbow that moved back, then forward, then back again in mid-pull. That was our own path fitting, not the swimmers. Every style is now tested for it.

## Which swimmer styles are really traced

*Updated 22 December 2026.*

The clips were run through the tracker twice, once as they are and once mirrored, and single frames were joined into full strokes. That gave 853 strokes in 32,427 frames. A swimmer is used only with at least three clean pulls and with a shot that supports the name: a cap, a name graphic, a national suit, or a caption with nothing in the picture against it.

| Swimmer | Race or film | Clean pulls |
|---|---|---|
| Katie Ledecky | 800 m, Rio 2016 (Tokyo, Paris and Kazan agree) | 54 |
| Sun Yang | 1500 m, London 2012 | 33 |
| Gregorio Paltrinieri | 1500 m, Rio 2016 | 24 |
| Oussama Mellouli | 1500 m, Rome 2009 | 19 |
| Laure Manaudou | 400 and 800 m, Athens 2004 | 14 |
| Ian Thorpe | 400 m, Athens 2004 | 6 |
| Tom Dolan | medley, freestyle leg, Sydney 2000 | 4, blurred film |
| Zhang Lin | 800 m, Rome 2009 | 3, weak |
| Ariarne Titmus | 800 m, Birmingham 2022 | 3, weak |
| Mel Benson, Shelley Taylor-Smith, Dan Smith, Rada Owen, Nathan Adrian | technique films | 43, 27, 18, 10, 7 |
| Natalie Coughlin | technique film | 3, weak |

**Checked by eye.** For these swimmers the traced arm was drawn over the real frames and looked at: 133 strokes, four moments in each, up to eight strokes per race. Nearly all lie on the arm. Five strokes were thrown out: four of Zhang Lin (a caption hides the hand, or the elbow is marked too high) and one of Dolan (the wrist is marked in the middle of the forearm). The arms of both were worked out again without them.

Sjöström, Walsh and Huske (Paris 2024) keep an older trace from few pulls that has not been checked in this way.

**Arm not traced:** all other swimmer styles use the ideal model's arm (Jensen uses Counsilman's), with the swimmer's own stroke rate, timing, breathing or kick where these could be found. The text of each style says why.

**Corrected on this date.** Several clips turned out to show another swimmer than the caption says. The old Hackett arm was removed: it came from three pulls that did not pass the check. Finke, Short, Adlington, Friis, Bennett, Pellegrini and Quadarella are not traced, because the swimmer in the shot is somebody else, cannot be named, or gives too few clean pulls.

## What the traces show

- **The front arm waits.** Where both arms can be seen, the front arm is still stretched forward when the other hand finishes, within about 7 degrees of straight ahead. That is catch-up timing.
- **Depth is much like the ideal model's.** With the hand under the shoulder the wrists pass from 4 cm shallower to 8 cm deeper if the picture is scaled by arm length, and from 9 cm shallower to 5 cm deeper if it is scaled by the trunk. The choice of scale matters as much as the difference between swimmers.
- **The elbow can be read only roughly.** Against 48 frames judged by eye, the tracker is off by 8 degrees on average. It gives the angle seen in the picture, not the true bend.

**Not measurable from the side:** the sideways path of the hand, the direction of the palm, the true bend of the elbow, body roll, and left against right arm. In the model these come from the ideal.

All of these are approximations from broadcast video, not laboratory measurements.
