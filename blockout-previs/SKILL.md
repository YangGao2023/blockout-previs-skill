---
name: blockout-previs
description: Use before generating an AI video shot that has two or more people, real movement, or must connect to neighbouring shots (where things sit, who stands where). Build a grey-box 3D previs in Blender, render a small reference clip, and attach it to the video model. Skip it for one person talking, close-ups and empty shots.
---

# Grey-box previs for AI video shots

Idea: instead of hoping the video model chooses a good camera and blocking, decide camera, positions and timing in a cheap 3D scene, render a small clip, and give it to the model as a reference video. A creator who publishes this method reports that camera movement, subject position and rhythm then follow the reference closely (second-hand report, not verified here). Our own tests agree on what is and is not controlled; they are one shot compared once, so treat them as leads.

## When to use it

Use for shots with two or more people, travel through space, or objects that the next shot depends on. Skip for one person speaking, close-ups, and empty shots.

## What previs controls and what it does not (one A/B test: same prompt, with and without previs)

Controlled: camera position and move, where people stand, where objects are placed, the second each cut happens (the cut times in the generated clip matched the previs within a few hundredths of a second), which side of frame someone is on, which way they look.

Not controlled:
- Fine hand work: a broom tapped with its head instead of the handle. For hand and object shots, make the object unmistakable in the grey box (thin handle, big head), and check the frame where it touches. State in the prompt which end, which hand, where.
- Background objects that exist only in the previs may not appear in the video.
- Height of occluders: a roller door that is two metres high in the previs hid nobody's head, while the prompt and scene image said "half open"; the generated shutter opened only to chest height and the face was gone. Previs, prompt and scene image must agree on the height of any door, counter or car roof that hides someone. Build it at the height you want, render, check whether faces that should show do show, then change the prompt and scene image to match.
- People who do not move in the previs do not move in the video. A listener standing still for five seconds stays frozen. Give listeners a visible small move (head turn, step back) and write it in the prompt.
- Sliding: a figure that glides without leg swing, or an object that slides by itself, is copied. Walking is about half a metre per step, about 0.7 second; give the steps the seconds they need, move legs, and let objects move only with a hand that has reached them (within half a metre).

## Cost note

Platforms may bill reference-video seconds as well as generated seconds. In one test the same clip cost noticeably more with a reference video of equal length. Rendering only the complicated part of the shot (a few seconds) may cut that, but whether the other part of the clip then drifts was not tested; try it once and report it as a trial.

## Workflow

1. Read the shot notes: for each shot, positions and things (who, what, where at start and end), the camera move and the second of every action, and what should be visible at the end.
2. Write a scene script: the set (boxes from the floor plan and the master image; one scene, one axis), simple figures, camera animation tools, one function per shot (duration, start/hold/end camera, who is where doing what), and one render entry per shot.
3. Render with Blender in the background (`--background`, Workbench engine; it needs no GPU path tracing and shows no window).
4. Look at every shot yourself: extract a frame every 0.5 seconds into a contact sheet. Check that the person stays in frame, the move direction is right, nobody leaves frame at the end, there is no grid, selection box or text, and that each object leaves the hand only after the hand has reached it.
5. For a scene, make one continuous review reel with a short title card before each shot, for your own checking only (do not send the whole reel to a human who wants to see finished work).
6. Name files for hand-off, for example `previs-shot-07.mp4`; write `@video1`-style references into the prompt according to the platform's syntax. In the prompt add a short "previs" paragraph; the camera sentence is copied from your notes, because previs is the source of the camera move.

Per shot deliver: a clip (for example 1280x720, 24 fps, the length of the shot), a camera data file (position, orientation, look-at point, focal length per frame), and a notes file (how the camera moves, who does what, start and end framing, what you confirmed in the frames, what you are unsure about).

## Rules

- One axis per scene: all cameras on the same side; reverse shots change front and back, not side. If a roof, street and room belong to one building, windows and doors must line up.
- Lock camera, focal length and duration; write per-frame camera data so later effects can use it.
- Bookend shots (first and last, the same framing) use exactly the same camera.
- Figures: one colour per character (written in the notes), a small block for a nose so head turns show. Previs controls position, camera and timing, not acting or picture quality.
- Last frame must still contain the person; do not push a figure into filling the frame.
- No grid, selection box, helper line, text or axes: the model draws them as real objects (a blue selection box became a blue crate).
- Indoor shots: if shadows turn the whole room black (for example because a screen in the set is not a real light source), turn shadows off.
- If the storyboard contradicts itself, follow the line "what the viewer should feel" and write down which you chose.
- For fights, previs proves distances, positions and rhythm only; blocks moving together do not prove a move. The move comes from prompt and references.
- When focal length, distance, shot size and "must be visible" cannot all fit, write the conflict in the notes instead of quietly changing one.
- If two shots share a 15-second previs with an inside cut, make the subject and framing clearly different across the cut, and note the cut second.

## Say how big the subject is, then compute metres

Do not hand over distances and lenses first. For every shot write: how tall the person is in frame at start, middle and end (a fraction of frame height, or the face as a fraction), and which part of the frame the background occupies (street in the lower half up to shoulder line, building above, sky at upper right). Derive distance, lens and camera height from those two lines. A first attempt that gave metres first produced figures only a few dozen pixels high and a camera move that never showed the street below. After rendering, measure the subject's pixel height and position every 0.25 second; redo the shot if it differs from the written size by more than about 30 percent, if the subject leaves frame, or if it is under a twelfth of frame height (unless a distant shot or a point of light was intended).

## Plan the joins before placing cameras

For each pair of neighbouring shots write the join: hard cut (say so, never leave blank), or a transition (match cut on eyes or shape or action, occlusion, whip pan into whip pan, passing through an object, flash or cut to black, mirror, same camera at a different time, sound first). For a designed transition, write the out-frame (what the last frame holds, how big, where) and the in-frame (what the next starts on), and build both frames in both previs clips. Pick a stable, filled frame, not the instant the transition happens; blur, flash and dissolves are made in post. Consider a transition whenever place, time, character, reality layer or screen-to-world changes.

## Enrich the coverage (list "possible added shots", let the human choose)

Establishing shot that shows scale; insert close-ups of hands and objects; reaction shots for heavy lines; foreground layers (look through a parapet, door frame, car roof, rain); one low and one high camera per scene; real movement for people; light as a character (a shadow lengthening, a lamp going out); things in the scene that move (reflection in a puddle, flag, flickering sign); matching first and last framing. Every added shot costs money, so list them and wait for the human to pick. Neighbouring shots should differ in shot size; do not shoot the same spot twice.

## Camera heuristics

See [references/camera-placement-heuristics.md](references/camera-placement-heuristics.md).

## Known limits

Crude figures cannot show "raise an eyebrow"; acting comes from the prompt and sheets. Small rooms need a wide lens (about 20 mm full-frame equivalent), which distorts the edges. Scene sizes estimated from images are not measurements; measured location notes win.
