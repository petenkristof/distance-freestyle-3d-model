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

1. **Training on computer-made swimmers made it worse.** See the next section. The trained version is not used.
2. **Swimmers lie flat; the model expects people standing up.** Turning each picture so the swimmer's head points up raised the largest model from 82 % to 88 % with no training. The angle is worked out for every frame from the hips and shoulders.
3. **The elbow is the weakest arm joint** (78 %). Bubbles and the body hide it in mid-pull, and it is the joint that matters most for the pull shape.
4. **Left and right get swapped.** From the side, both ankles or both wrists can land on the same visible limb. Kick beats are therefore counted by hand, not by the tracker.
5. **Side view only gives two dimensions.** Forward and depth can be read. Distance from the midline cannot, and it is filled in from other sources.
6. **Camera tilt changes the body angle.** Only level shots are used for body and leg angles.
7. **Broadcast video is short, compressed and often slowed down.** Repeated frames are skipped, and many clips give only one or two usable pulls.
8. **The tracer slowed down the longer it stayed open**, from about 8 to 25 minutes for clips of similar length. Starting it fresh for each clip avoids this.
9. **Elbow flicker.** Early models had an elbow that moved back, then forward, then back again in mid-pull. That was our own path fitting, not the swimmers. Every style is now tested for it.

## The trained version, and why it is not used

*Added 24 December 2026.*

RTMPose medium was trained further on crawl pictures from [SwimXYZ](https://arxiv.org/abs/2310.04360) (Fiche et al., 2023), a set of computer-made swimmers.

| Test (joints within 5 % of the swimmer's length) | Before training | After training |
|---|---|---|
| New computer-made pictures, wrists | 38 % | 89 % |
| Real film, all joints | 81 % | 68 % |
| Real film, knees | 81 % | 38 % |

In a blind test on 98 clear pictures from real film, the trained version was judged good in 8. RTMPose-x as released was judged good in 72. RTMPose-x is also a larger model, so the fair same-size comparison is the 81 % against 68 % above.

**Likely reasons.** These come from looking at the pictures and the training set. They were not tested one by one.

- **Bubbles and foam.** In the training pictures they are drawn effects. In real water a cloud of air hides the hand after the entry and the feet during the kick, and its edge can look like a limb.
- **One way of swimming.** All the computer-made crawl comes from one animation. Real swimmers differ in reach, elbow, roll and kick.
- **Few bodies.** The training set had only four body types. Its makers name the lack of variety in swimmers and pools as a limit.
- **Real film.** Blur, low light, reflections under the surface, lane ropes and captions. Drawn bubbles, blur and poor picture quality were added in training, but that was not enough.
- **Hidden arms.** The computer knows where a hidden arm is, so the model learned to draw one even where nothing can be seen.

The next step would be real frames with the joints marked by hand, tested on swimmers the model has not seen.

## What was tuned by eye

The tracking model never learned from pictures judged by eye. The step after it did: the rule that chooses which of the found arms are real.

1. Every clip is traced twice, once as it is and once mirrored.
2. From all arms found, the program keeps the pair that fits how crawl arms work together: catch-up, opposition or superposition. An arm that cannot be seen is left out, not guessed.
3. The arms are joined into strokes. The hand angle around the shoulder may only grow, from in front to behind.
4. Strokes with gaps, jumps or impossible arm lengths are dropped.
5. For every 10 degrees of hand angle, the median of all clean strokes gives the hand and elbow path.

The rule in step 2 was tuned on 136 pictures judged by eye. On 74 new pictures it was right in 81 %, against 58 % for a single plain pass (95 % ranges 73 to 89 and 47 to 69; one judge). That test used eight passes over each picture; two passes later gave the same answer in 94 % of the judged pictures, so two are used.

## Which swimmer styles are really traced

*Updated 24 December 2026.*

The clips were run through the tracker twice, once as they are and once mirrored, and single frames were joined into full strokes. On 22 December that gave 853 strokes in 32,427 frames; Wiffen, Wellbrock and Horn were added later. A swimmer is used only with at least three clean pulls and with a shot that supports the name: a cap, a name graphic, a national suit, or a caption with nothing in the picture against it.

| Swimmer | Race or film | Clean pulls |
|---|---|---|
| Katie Ledecky | 800 m, Rio 2016 (Tokyo, Paris and Kazan agree) | 54 |
| Sun Yang | 1500 m, London 2012 | 33 |
| Gregorio Paltrinieri | 1500 m, Rio 2016 | 24 |
| Oussama Mellouli | 1500 m, Rome 2009 | 19 |
| Laure Manaudou | 400 and 800 m, Athens 2004 | 3, near arm, marked by eye with the hand (14 by the tracker before) |
| Ian Thorpe | 400 m, Athens 2004 | 6 |
| Tom Dolan | medley, freestyle leg, Sydney 2000 | 4, blurred film |
| Zhang Lin | 800 m, Rome 2009 | 3, weak |
| Ariarne Titmus | 800 m, Birmingham 2022 | 3, weak |
| Mel Benson, Shelley Taylor-Smith, Dan Smith, Rada Owen, Nathan Adrian | technique films | 43, 27, 18, 10, 7 |
| Natalie Coughlin | technique film | 3, weak |
| Daniel Wiffen | 800 m, Paris 2024 | 7 |
| Florian Wellbrock | easy swimming in a flume | 6 |
| Tobias Horn, 1.6 m/s | his own flume film, 2012 | 12, near arm only |
| Tobias Horn, 1.8 m/s | his own flume film, 2012 | 10, near arm only |

**Checked by eye.** For these swimmers the traced arm was drawn over the real frames and looked at: 133 strokes, four moments in each, up to eight strokes per race. Nearly all lie on the arm. Five strokes were thrown out: four of Zhang Lin (a caption hides the hand, or the elbow is marked too high) and one of Dolan (the wrist is marked in the middle of the forearm). The arms of both were worked out again without them.

**Manaudou, corrected 24 December 2026.** The model started her pull about a tenth of a cycle too late. The tracker does not mark the hand, and an automatic timing step had replaced an earlier reading by eye. Shoulder, elbow, wrist and fingertip were marked by eye on three pulls instead. She tips the hand and forearm down at once and does not glide. The clip also shows other swimmers; only the one in the dark long suit with the goggle strap over the cap is used.

**Timing read from the entry, 24 December 2026.** For Ledecky, Sun, Paltrinieri, Dolan, Benson and Taylor-Smith the frame in which the hand enters was read by eye, twice and independently, for two to six strokes each. The hand passes under the shoulder this long after it entered: Dolan and Benson 45 % of a cycle, Ledecky 53 %, Taylor-Smith 54 %, Paltrinieri 55 %, Sun 58 %. Single strokes differ by up to 9 %. The models of Dolan and Benson moved most, by about a tenth of a cycle.

**Palm in the catch and pull, read by eye, 24 December 2026.** The tracker does not mark the hand. For the fourteen swimmers from race and technique films (all except Manaudou, Wellbrock, Wiffen and Horn) the direction of the fingers was read from enlarged frames at arm angles of about 20, 32, 45, 60, 90 and 120 degrees. A reading can be wrong by about 10 degrees, and small steps backwards between stages were levelled out. Dolan and Titmus are weak: the film is blurred, or shows two strokes only.

**Still assumed.** For Mellouli, Thorpe, Titmus, Zhang, Owen, Adrian and Coughlin the entry could not be read often enough, so the time from entry to catch rests on an assumed exit at 71 % of the cycle. The single strokes that could be read in Thorpe, Titmus, Owen and Coughlin lie within 3 % of it. Dan Smith has no timing of his own.

Sjöström, Walsh and Huske (Paris 2024) keep an older trace from few pulls that has not been checked in this way.

**Arm not traced:** all other swimmer styles use the ideal model's arm (Jensen uses Counsilman's), with the swimmer's own stroke rate, timing, breathing or kick where these could be found. The text of each style says why.

**Corrected on this date.** Several clips turned out to show another swimmer than the caption says. The old Hackett arm was removed: it came from three pulls that did not pass the check. Finke, Short, Adlington, Friis, Bennett, Pellegrini and Quadarella are not traced, because the swimmer in the shot is somebody else, cannot be named, or gives too few clean pulls.

## What the traces show

- **The front arm waits.** Where both arms can be seen, the front arm is still stretched forward when the other hand finishes, within about 7 degrees of straight ahead. That is catch-up timing.
- **Depth is much like the ideal model's.** With the hand under the shoulder the wrists pass from 4 cm shallower to 8 cm deeper if the picture is scaled by arm length, and from 9 cm shallower to 5 cm deeper if it is scaled by the trunk. The choice of scale matters as much as the difference between swimmers.
- **The elbow can be read only roughly.** Against 48 frames judged by eye, the tracker is off by 8 degrees on average. It gives the angle seen in the picture, not the true bend.
- **The elbow leads the hand a little at mid-pull.** With the hand under the shoulder the forearm leans about 3 to 20 degrees, with the elbow nearer the feet. A slanted camera can create or hide such a lean, so it was checked where the view is square: in the flume Wellbrock's forearm leans about 12 degrees and Horn's about 10. In a race film of Wellbrock from an almost square camera five pulls gave 10 to 19 degrees. Coughlin's sharp technique film shows more: 24 to 26 degrees in three pulls, with both arms. The forearm stays steep, so this is not a fully dropped elbow, but authors ask for hand and elbow to move back together, and the lead is not something to copy. Race film can be wrong by 10 degrees or more.

**Not measurable from the side:** the sideways path of the hand, the sideways tilt of the palm, the true bend of the elbow, body roll, and left against right arm. In the model these come from the ideal.

All of these are approximations from broadcast video, not laboratory measurements.
