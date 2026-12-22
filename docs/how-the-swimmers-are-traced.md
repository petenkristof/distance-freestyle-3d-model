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
7. **Broadcast video is short, compressed and often slowed down.** Repeated frames are skipped, and many clips give only one to three usable pulls.
8. **The tracer slowed down the longer it stayed open**, from about 8 to 25 minutes for clips of similar length. Starting it fresh for each clip avoids this.
9. **Elbow flicker.** Early models had an elbow that moved back, then forward, then back again in mid-pull. That was our own path fitting, not the swimmers. Every style is now tested for it.

## Which swimmer styles are really traced

- **Arm traced from footage:** Ledecky (Rio 2016), Manaudou (Budapest 2006), Hackett (Montreal 2005, 1500 m), Sun Yang (London 2012), Mellouli (Rome 2009), Paltrinieri (Rio 2016), Sjöström, Walsh and Huske (Paris 2024).
- **Arm not traced yet:** the other swimmer styles use the ideal model's arm (Jensen uses Counsilman's), with the swimmer's own stroke rate, timing, breathing or kick where these could be found.

All of these are approximations from broadcast video, not laboratory measurements.

## What comes next

- A hand check of 30 traced frames, to find where the joints are wrong.
- If needed, training on a few hundred hand-corrected real frames, with some swimmers kept aside for testing. It will be used only if it beats the standard model.
- Rebuilding each swimmer from their own traces, with "not measured" wherever a clip does not show something.
