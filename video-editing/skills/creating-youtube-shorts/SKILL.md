---
name: creating-youtube-shorts
description: >-
  This skill should be used when the user wants to turn a video .mp4 they have
  (a finished long-form video, a talking-head recording, or a locked cut from
  the video-editing pipeline) into one or more YouTube Shorts: vertical
  1080x1920 edits with a hook that earns the first 3 seconds, an open loop
  that pays off, word-synced captions, motion graphics, moving B-roll, a
  subtle music bed and sound effects. It applies when the user says "make
  Shorts from this video", "cut a YouTube Short", "turn this into reels",
  "find the best clips for Shorts", "make a vertical version", "short-form
  edit", or "repurpose this video for Shorts", even if they don't name the
  skill. It works in phases with a stop after each: read-only pre-flight and
  transcript reuse, ranked candidate moments for the user to pick, a plan per
  Short with three rough openings and a moving animatic, then the HyperFrames
  build, mix, checks, final render and a VERIFY.md per Short. It usually
  follows finishing-video; the orchestrator doesn't run it.
version: "0.1.0"
author: productivity-plugins
---

# Creating YouTube Shorts

Turn one source video into finished YouTube Shorts. This is a standalone skill in the video editing plugin. It usually runs after finishing-video on the delivered MP4, but any talking-head or screen-and-camera MP4 works. The orchestrator doesn't run it.

Work in four phases and stop after each for the user's approval. Everything stays on this machine except paid calls the user approves.

## What makes a Short work

One question outranks every other check: **in the first 3 seconds, is a viewer convinced they need to watch to the end?** Earn that with a specific reason to stay, and pay it off inside the Short. Polish, effects and asset count come after. This is editorial judgment, not a measurement: never report a retention score, a percentage of viewers convinced, or a guaranteed viral result.

Every shot needs a reason to exist. The Short tells the speaker's story through image, timing and sound, and it must still make sense with the sound off, because most viewers start muted.

## Rules

- **Originals are read-only.** Never move, re-encode in place or overwrite the source MP4 or any pipeline file. Write new files with mode "x"; new renders get a new version number.
- **Project folder.** If the source sits in a pipeline project (it has PIPELINE.md), work in `<project>/shorts/`. Otherwise create `shorts/` next to the source. Each Short gets `shorts/<slug>/` with `assets/`, `film/` (the HyperFrames project), `reviews/` and `renders/`. Scratch files go to /tmp.
- **Privacy.** Frames, renders, audio and transcripts never leave the machine. Run every HyperFrames snapshot and render with `env -u GEMINI_API_KEY`, and every snapshot with `--describe false` (render has no `--describe` flag; never pass it to render). If PIPELINE.md exists, reuse its privacy setting, pinned `hyperframes_cli` and `render_workers`.
- **Paid calls need approval.** Transcription and any generated image, video or music are paid calls. Say what is sent, the size and that it costs money, and wait for approval. A user who asks for generated B-roll has approved those generations; don't ask again at each draft.
- **Authorization persists.** "Make the Shorts and iterate" authorizes ordinary local editing and rendering. Ask only for what isn't yet approved. Never post, upload or contact anyone.
- **Honest evidence.** Never invent a product result, a failure, a statistic or a quote to make a better hook. Never generate a real person's likeness and present it as a photo. Never invent, trace or approximate a brand's logo (see Brand assets).
- **Decisions.** Ask with AskUserQuestion, recommended option first, labelled "(Recommended)", with one or two sentences on why. Batch every decision pending at a stop into one call. If the user replies only "approve", take each recommendation and say so.
- **Review handoff.** Put every file the user should look at in `shorts/<slug>/reviews/<phase>/`, never /tmp. End the message with a Review block: absolute file path, duration and resolution, sound on or off and why, a timecode table (time | what happens | what to check), and the exact reply that approves.

## Look

Default to the channel look from creating-youtube-custom-thumbnails so Shorts and long-form uploads match: `#0A0A0A` base, white Inter Bold type, the electric amber accent `#F59E0B` (filled sharp-cornered box with `#0A0A0A` lettering, or amber text), and the `90s` badge only where it doesn't compete with the hook. The user's brief always wins. Use no logos unless the user supplies them or asks for official ones.

Choose the visual direction from the subject, audience and source material, and record why it fits. Documentary footage, product demos, designed objects and visual comedy are options, not quotas. Keep colours, type and transitions coherent across the Short.

## Phase 0: Pre-flight (read-only)

1. Check tools: ffmpeg and ffprobe, Node.js 22+, Python 3, Chrome or Chromium, and the HyperFrames and GSAP skills. Read the hyperframes, hyperframes-core and gsap-core skills before any composition work. If something is missing, give the install command and stop.
2. Probe the source: duration, resolution, frame rate, audio streams, sample rate and md5. Note the layout (full camera, screen plus camera panes, screen only).
3. Find a transcript with word timestamps.
   - Pipeline project: reuse the transcript that matches the source. raw.clean.mp4 pairs with raw.mistakes-transcript.json, raw.silenced.mp4 with raw.silence-transcript.json, raw.mp4 with transcript.json. Check the transcript's audio duration is within 0.1 s of the video before trusting it.
   - A finished render (deliver/ or renders/final-v<N>.mp4) has its own timeline, so the pipeline's transcripts don't line up with it. Transcribe it fresh.
   - Otherwise run the converting-speech-to-text-elevenlabs skill on the source (a paid call). Never substitute a transcript from another take.
4. Report the probe, the transcript used and why, and the project folder. Stop.

## Phase 1: Find the Shorts

If the source is already a single Short-length idea (under about 75 s), treat it as one candidate and go to Phase 2.

Otherwise read every spoken line, not just a skim, and propose 3 to 8 candidate moments. A good candidate:

- stands alone: a viewer with no context understands the topic by second 3;
- has a specific tension the speech actually resolves (a surprising result, a common mistake, a trade-off, a before and after);
- has its payoff inside the selection, with the qualifications that make it true;
- has something to show: a screen action, a result, an expression, a diagram;
- runs 20 to 60 s by default. YouTube allows Shorts up to 3 minutes, but shorter usually holds better; go longer only when the payoff needs it.

Show a ranked table: rank, slug, source in and out, length, the hook line (verbatim), the viewer's question, where it pays off, visual evidence available, and the risk (missing context, weak ending, dense UI). Cut a low-resolution preview of each candidate into `shorts/reviews/candidates/` so the user can watch them. Ask which to make, recommending the top two or three. Stop.

## Phase 2: Plan each Short

Do this for each chosen Short. Shorts are independent, so several can be planned and built in parallel with helper agents, one per Short; only one render runs at a time.

### 2.1 Cut the speech

Read the selection word by word. Remove abandoned takes, stutters and dead air, but keep the qualifications, the payoff and natural breaths around joins. A tool reporting zero mistakes can still miss an obvious retake, so review the text yourself. Save `assets/edit-decisions.json` (format below) with a reason for every removal. Render the clean cut once, then derive every word time from the frame-aligned keeps, never from rounding words one by one.

The cut locks after the rough animatic is approved. Any later timing change rebuilds captions, graphics events and sound cues from the same keep map.

### 2.2 Inspect assets before the concept

Before locking the idea, look at the footage itself: contact sheets, full-size frames and short frame strips. Save an asset shortlist in DESIGN.md with exact usable intervals, the visible action, its consequence, provenance, and a possible story role. Let a distinctive source moment shape the idea. Prefer what reads at a glance on a phone: show the complete action and its result before considering a tighter crop. A filled frame is useless if the viewer can't see what's happening.

If the user supplies a reference Short, watch the whole thing, then again with timestamps. Write `REFERENCE-ANALYSIS.md` as a table: time | spoken idea | visual change | sound cue | viewer question | payoff. Separate what you saw from why you think it works, and state limits honestly (a waveform is not listening). Borrow mechanisms, never its script, copy or assets.

### 2.3 Design the journey

Write `DESIGN.md` before any HTML. It names the audience, the visual direction and why, the asset shortlist, the hook, the open loop, escalation, evidence, payoff and CTA, and for each sequence: the viewer's expectation, what develops, the consequence, the single attention target, the rhythm, and the sound.

**Open loops.** Save `OPEN-LOOPS.json` (format below). Plant a specific unresolved state the viewer understands immediately (an empty slot, a broken request, two parts that don't fit), give partial answers, and close it with spoken evidence before the CTA. Default to one main loop and at most one secondary loop open at once. A recurring object is a callback, not a loop, unless its state visibly changes. Don't withhold the topic, fake a failure, or say "wait for it". A comment request is never the answer to the loop.

**Three openings.** Draft three materially different openings from the same truthful speech: problem first, result glimpse, or recognition first. For each, record the viewer benefit, the unresolved question, the evidence visible by second 3, and the exact payoff scene. Reject vague teasing and any promise the footage can't keep. Make the first frame meaningful on its own. A surprising action, contradiction, result glimpse or revealing expression beats a logo bumper, added silence, a mandatory flash or a stamp effect. A quiet result that looks impossible can beat a loud montage. Vary the device from Short to Short.

**Rhythm.** Work in sequences: a short burst of discoveries, a brief anticipation, a payoff, room to breathe. The 1 to 2 second visual-event guide is a diagnostic, not a metronome; hold longer when a developing action or the speaker's conviction earns it, and record the reason. Assign transitions by purpose, never by rotation.

**Duplication.** Narration and captions already carry the words. Graphics should show the example, relationship, evidence or consequence. Cut a third restatement of the same sentence as a headline unless the emphasis is deliberate.

### 2.4 Rough animatic

Render the first 3 seconds of each opening cheaply into `reviews/openings/` and compare them for topic clarity, curiosity, muted comprehension and follow-through. Don't pick the loudest one by default. Then build the whole Short as a low-resolution moving animatic with speech and rough sound, using simple shapes and existing assets, and render it to `reviews/animatic/`. Judge story before shadows: fix predictability, missing context and weak payoffs here.

Write `assets/plan.json` (format below). Stop: ask the user to pick an opening (recommend one, with the reason) and approve the animatic.

## Phase 3: Build, mix and render

### 3.1 Frame for vertical

- Choose full speaker, split, or full supporting footage per beat by where attention should be. Keep expressions and gestures visible.
- For a screen-plus-camera source, build face crops from the native-resolution source, never a downscaled proxy.
- Text safe zone for 1080x1920: x 90 to 930, y 200 to 1600. The right edge and the bottom are covered by the Shorts interface. Adjust caption height to the actual face position in each layout so text never covers the mouth.
- Default to containing the full source frame when a crop would hide context. Avoid a blurred duplicate of the video as automatic vertical fill.
- If the user also wants 1920x1080, compose it separately with its own framing and text placement, and verify it independently.

### 3.2 Captions and graphics

- Captions use short phrase groups with each word on its exact onset. Keyword emphasis keeps the speaker's wording.
- Anchor each shot to a spoken phrase and store the phrase and time. Bind sub-element reveals to their own spoken nouns, not fixed staggers. Land captions and impact events within 2 frames of the word onset, with at most 0.15 s of deliberate anticipation.
- Give every extended graphic beat an action with an outcome: criteria turn into checks, a card opens to reveal a result, parts assemble into a system. Avoid title cards that settle and freeze, and identical idle bobbing on every object.
- Give the eye one clear target. Use depth, occlusion, light and camera moves only when they make the action easier to follow.
- Review adjacent shots as silhouettes with headings hidden. If two look like the same card reveal, redesign the weaker one. Vary the mechanism (reveal, unfold, press, connect, process) and spend the strongest action on the most important idea.
- For a minimal premium brief: one focal action, restrained type, negative space, real thickness, directional light and soft contact shadows. A small object on a blank slide is not premium design.

### 3.3 Footage and B-roll

- Choose the mix from the story; there is no fixed graphics to footage ratio. Keep a duration ledger: authentic footage, generated footage, designed graphics and speaker-only time. Captions over footage still count as footage. A still with a camera move is a photographic layer, not moving B-roll.
- Use each distinct footage scene once per Short. A new crop, filename, speed, reverse or grade doesn't make it a new scene. Record every insert in `assets/footage-ledger.json` (format below).
- Prefer a specific action with a readable consequence over generic typing footage. Dense on-screen text must not be the only way to understand a quick insert.
- Generated inserts only with a provider the user names and approves. Save the model, prompt, job id and chosen output; reuse finished jobs instead of resubmitting. Download and inspect the whole selected interval at full size for malformed hands, gibberish text, stray marks and implausible actions. Generated B-roll must really move, and it can add surprise but never stand in for captured evidence.
- Product stories: prefer real material (official pages and docs, authentic screen recordings). Keep source URLs, and label authentic, illustrative and generated footage separately. Never show real credentials or private data in a capture.
- Named people: audit the transcript for people, products and places before storyboarding. When recognising a real person matters, use a verified photo from their own site or another attributable source, save provenance, and never generate a likeness.

### 3.4 Brand assets

Use the exact asset the user supplies first; otherwise the brand's official site or media kit. Save the source URL or path, the original file and its sha256. Preserve shape and proportions, and animate the surface carrying the logo rather than altering its geometry. If no verified asset exists, use the brand name as plain text. Check every logo occurrence in the final encode against its source.

### 3.5 Sound

- **Voice first.** Normalise the voice before mixing. Voice stays dominant throughout.
- **Music.** Use a bed the user supplies, or one from the media-use skill if installed. Save its source and licence, since unlicensed music can block or claim the Short. Start it 14 to 20 dB under the voice, duck under speech, and fade cleanly. If the user says it's too loud, lower the bed relative to the reviewed version and prove the bed-to-voice gap grew after mastering; a quieter master alone is not a fix.
- **Sound effects.** Build them from the visual-event map: contact on object landings, swipes on movement, restrained tones on checks. Align the audible onset or impact peak, not the file start (trim leading silence). Score anticipation, contact and release separately, vary density, and let some cuts pass without a whoosh. "More SFX" means a richer event score, not louder music or a whoosh on every cut.
- **Opening hit.** Land its impact within 2 frames of the visual, shape its tail around the first word, and dip the bed briefly if needed. The first spoken word must survive the hit.
- **Master.** About -16 LUFS integrated and -1 dBTP or lower, adapted to the source's dynamics rather than crushed.

### 3.6 Render

Use the HyperFrames timeline contract: one registered paused timeline per composition covering the full duration, local assets only, muted video with audio on separate tracks, and the animation on the footage wrapper. Run `hyperframes check`, inspect the live preview, render a draft into `reviews/draft/`, review it, revise, then render the final into `renders/short-v<N>.mp4`. Wait for fonts before capture. Normalise every video input to the same frame time base before overlaying. If framework capture stalls, a deterministic graphics export plus ffmpeg assembly is acceptable.

Final file: 1080x1920, H.264 High, yuv420p, AAC 48 kHz, constant frame rate matching the plan, `-movflags +faststart`.

## Phase 4: Checks and delivery

### 4.1 Structural checks

Build or reuse `short_checks.py` (Python 3 standard library only). Look for it in a previous Short's folder or the pipeline's `tools_from` folder; reuse it only if its self-test passes. Otherwise write it from this spec and run its self-test first.

`python3 short_checks.py <short-folder>` reads `assets/plan.json`, `assets/transcript.json`, `assets/edit-decisions.json` and, if present, `assets/footage-ledger.json`, prints a JSON result `{ok, errors, metrics}` and exits 1 on any error.

Plan and timing checks (tolerance 0.005 s unless stated):
- fps is a positive number and there is at least one scene.
- Caption words equal retained transcript words (ignoring `spacing` entries) in count, text and order, and each caption word's start and end match its transcript word.
- Every word lies inside the timeline and has end > start.
- Every word falls inside one kept range (0.016 s slack) without crossing a cut, and its edited start equals `keep.start + (word.sourceStart - keep.sourceStart)` within 0.006 s.
- Scene ids are unique, scenes are contiguous from 0 with no gap or overlap, each has positive duration, each start is frame-aligned, and the last end equals the duration.
- Each scene has an `anchor` and `anchorTime`, and `anchorTime - start` is between -0.15 and +0.2 s.
- B-roll layouts point to a moving asset that exists.
- Every event references a real scene and sits inside the timeline. Any gap between visual events over 2.2 s needs a `holdReason` on its scene.
- Caption groups don't truncate their first or last word and don't overlap each other.
- Metrics: duration, retained words, scene count, average shot length, event count, longest event gap, and speaker share (face, split and broll-split time over duration).

Footage checks:
- Every row has a `sourceSceneId`, and no scene id repeats.
- `sha256` is 64 lowercase hex characters and matches the local file, which must sit inside the Short's folder.
- Each interval has `sourceStart >= 0` and `sourceEnd > sourceStart`. Two rows with the same hash must not overlap.
- Every B-roll scene in the plan has exactly one row, and every row belongs to a B-roll scene.

Self-test with negative controls: a caption shifted by 0.3 s, a one-frame gap between scenes, an omitted spoken word, a repeated footage scene and overlapping intervals from the same file must each fail. Never loosen a check to make the current Short pass.

The checks catch structure only. They can't judge taste, motion or the listening pass, so an empty error list is not a quality pass.

### 4.2 Review the encoded final

Check the encoded file, not the composition:

| Gate | Evidence | Fails when |
|---|---|---|
| Reason to stay | Benefit, open question and evidence visible by 3 s, payoff inside the Short | Attention grabbed with no reason to stay, vague tease, promise not kept |
| First 3 seconds | First frame, impact, reveal and return to the edit inspected frame by frame | Caption-only opening, audio lead-in, masked first word, unrelated bumper |
| Story | Exact retained script, hook, full argument, payoff, CTA | Leftover retake, lost qualification, unrelated insert |
| Open loops | Planted state, timed partial answers, closure before the CTA | Loop never answered, decoration posing as a loop, basic context withheld |
| Word timing | Fresh transcription of the final audio compared to the plan, spot checks at joins | Clipped consonant, missing word, caption ahead of speech |
| Rhythm | Shot lengths and the event map; density changes by sequence | Metronome cuts, over 2.2 s with no reason, three copies of one sentence |
| Layout | Every hero frame at full size and at phone size | Face cropped, mouth covered, text outside the safe zone |
| Motion | Contiguous frames across every cut and transition | Black flash, one-frame pop, freeze, clashing moves |
| Footage | Ledger plus start, middle, end and action peak of each insert at phone size | Repeated scene, still posing as B-roll, captions over the evidence, source clip too short for its slot |
| Authenticity | Provenance for logos, portraits, product footage and generated inserts | Invented logo, synthetic evidence, private data on screen |
| Sound | A real listening pass when possible, plus stem and mix measurements | Voice buried, loud repeated whoosh, cue off its landing, clipping |
| Delivery | Spec above, correct duration, last syllable intact, final sha256 | Wrong size, stale export, cut-off ending |

State honestly which review modes were available. A waveform shows levels, not whether the music feels right. Transcription shows words, not whether a join sounds natural. Contact sheets and successful playback are visual evidence, not an uninterrupted viewing. When real-time viewing isn't possible, review chronological samples every 0.25 to 0.5 s plus contiguous strips at every action, and say so.

Write `ENTERTAINMENT-REVIEW.md` separately from the technical checks: timestamped attention drops, predictable stretches, unresolved promises and reading overload. Fix the weakest sequences, then recheck them in context. Ask of each sequence what makes it entertaining beyond looking professional; a new heading or caption alone isn't an answer.

### 4.3 Deliver

Write `VERIFY.md` per Short: the final file's absolute path and sha256, duration and spec, the check results, the gate table with evidence, every revision, review modes used, and anything unresolved. Never claim a pass from code inspection, file existence or an empty error list. Archive superseded renders instead of deleting them, and never label a draft final.

Report for each Short: the absolute path of the final MP4, a suggested Short title (the hook in plain words, under 60 characters), and the open decisions. Keep the composition, assets, transcripts, keep map, plan, stems, reference analysis and QA evidence in the Short's folder. Stop.

When the user gives a note on a draft, fix the Short, then offer to add the note as a rule to this skill so the next Short starts from it.

## File formats

Times are seconds on the edited timeline unless the field starts with `source`. Quantise cuts and scene boundaries to 1/fps; keep precise word times.

`assets/edit-decisions.json`:

```json
{"duration": 42.5, "fps": 30,
 "keeps": [{"sourceStart": 611.20, "sourceEnd": 626.40, "start": 0, "end": 15.2}],
 "removals": [{"sourceStart": 626.40, "sourceEnd": 628.10, "reason": "abandoned take: restarts the sentence"}]}
```

`assets/transcript.json`: `{"text": "...", "words": [{"text": "Most", "start": 0.10, "end": 0.32, "sourceStart": 611.30, "sourceEnd": 611.52}]}`. `sourceStart` may be absent only when nothing was cut; the checks must handle that case explicitly, not guess.

`assets/plan.json`:

```json
{"duration": 42.5, "fps": 30,
 "scenes": [{"id": "s00", "start": 0, "end": 2.4, "layout": "face", "kind": "hook",
             "anchor": "Most teams get this wrong", "anchorTime": 0.10}],
 "events": [{"time": 0.10, "type": "slot-empties", "visual": "s00", "anchor": "Most teams"}],
 "captions": [{"start": 0.10, "end": 0.80,
               "words": [{"text": "Most", "start": 0.10, "end": 0.32, "sourceStart": 611.30, "sourceEnd": 611.52}]}]}
```

Layouts: `face`, `split`, `graphic`, `broll`, `broll-split`. For B-roll scenes, `kind` names the asset `assets/<kind>.mp4`. Events are real visual actions, never filler added to satisfy pacing. A long hold carries `holdReason` on its scene.

`OPEN-LOOPS.json`:

```json
{"opening": {"benefit": "Know which of three settings actually cuts the bill",
             "evidenceBy3": "Bill total visibly jumps as a label is added", "payoffTime": 34.0},
 "loops": [{"id": "main", "question": "Which setting fixes it?",
            "object": "Three unlabelled switches beside the bill",
            "setup": 1.2, "updates": [{"time": 12.5, "state": "First switch ruled out"}],
            "closure": 34.0, "resolution": "Third switch flips and the bill drops",
            "supportingSpeech": "the one that matters is the third"}]}
```

Keep `supportingSpeech` verbatim, or label it as a paraphrase.

`assets/footage-ledger.json`:

```json
[{"scene": "s04", "sourceSceneId": "dashboard-filter-click", "asset": "assets/dashboard.mp4",
  "sha256": "<64 lowercase hex characters>", "sourceStart": 0.5, "sourceEnd": 2.1,
  "provenance": "screen pane of the source, 12:41 to 12:43",
  "framing": {"9x16": "Full screen contained; cursor and result visible"}}]
```

Intervals refer to that exact local file before any speed change. Scene identity survives crops, grades, speed changes and re-encodes, so visual review still has to catch a re-encoded duplicate the hash misses.
