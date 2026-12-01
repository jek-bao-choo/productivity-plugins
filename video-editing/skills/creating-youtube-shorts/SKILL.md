---
name: creating-youtube-shorts
description: >-
  This skill should be used when the user wants to turn a video .mp4 they have
  (a finished long-form video, a talking-head recording, or a locked cut from
  the video-editing pipeline) into one or more standalone YouTube Shorts at
  1080x1920. It applies when the user says "make Shorts from this video", "cut
  a YouTube Short", "turn this into reels", "find the best clip for a Short",
  "make a vertical version", "short-form edit", or "repurpose this video for
  Shorts", even if they don't name the skill. It has three modes: a takeaway
  Short built around the one moment a first-time viewer can understand alone
  (30-45 s, the user's words and audio kept), a vertical adaptation that keeps
  a full sequence and focuses on framing, captions and phone readability, and
  a produced Short with open loops, graphics, B-roll, music and SFX. It stops
  after each phase: pre-flight, ranked candidates and mode, a framing preview
  or animatic, then the build, checks, a separate MP4 and a VERIFY.md per
  Short, leaving the original intact.
version: "0.1.0"
author: productivity-plugins
---

# Creating YouTube Shorts

Turn one source video into finished YouTube Shorts. This is agent 8 (creating-youtube-shorts) of the video editing pipeline, the last step: the orchestrator runs it after finishing-video on the delivered MP4, with the source, transcript and settings in its Run settings. It also runs on its own for any talking-head or screen-and-camera MP4.

Work in four phases and stop after each for the user's approval. Everything stays on this machine except paid calls the user approves.

## What makes a Short work

One question outranks every other check: **in the first 3 seconds, is a viewer convinced they need to watch to the end?** Earn that with a specific reason to stay, and pay it off inside the Short. Polish, effects and asset count come after. This is editorial judgment, not a measurement: never report a retention score, a percentage of viewers convinced, or a guaranteed viral result.

Every shot needs a reason to exist. The Short tells the speaker's story through image, timing and sound, and it must still make sense with the sound off, because most viewers start muted.

A Short has to stand alone. Most viewers never saw the long video, so the Short carries its own setup.

## Three modes

Recommend a mode for each Short in Phase 1; the user decides.

- **Takeaway Short** (default for a finished video). Build it around the one moment that delivers the main takeaway, plus just enough setup for a first-time viewer. Aim for 30 to 45 s, and run longer only as far as needed to show the result. Keep the speaker's exact words and reuse the existing audio: no new narration, no rewording, no new music. Use the export's own visuals; add graphics, B-roll or SFX only if the user asks.
- **Vertical adaptation.** When the whole sequence is needed (say all 90 s), keep every word in its original order and trim only the head and tail. The work is framing, caption placement and readability on a phone. Reuse the audio as it is.
- **Produced Short.** The full re-edit: open loops, three openings, new graphics, B-roll, a music bed and SFX. Use it for raw or talking-head footage, or when the user asks for it.

Sections marked *(produced)* apply only to produced Shorts unless the user asks for that element in another mode.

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

In takeaway and adaptation Shorts, keep the export's own look and apply the channel look only to what you add (captions, a context line). Choose the visual direction from the subject, audience and source material, and record why it fits. Documentary footage, product demos, designed objects and visual comedy are options, not quotas. Keep colours, type and transitions coherent across the Short.

## Phase 0: Pre-flight (read-only)

1. Check tools: ffmpeg and ffprobe, Node.js 22+, Python 3, Chrome or Chromium, and the HyperFrames and GSAP skills. Read the hyperframes, hyperframes-core and gsap-core skills before any composition work. If something is missing, give the install command and stop.
2. Probe the source: duration, resolution, frame rate, audio streams, sample rate and md5. Note the layout (full camera, screen plus camera panes, screen only).
3. Find a transcript with word timestamps.
   - Pipeline project: reuse the transcript that matches the source. raw.clean.mp4 pairs with raw.mistakes-transcript.json, raw.silenced.mp4 with raw.silence-transcript.json, raw.mp4 with transcript.json. Check the transcript's audio duration is within 0.1 s of the video before trusting it.
   - A pipeline final (the MP4 in deliver/): reuse deliver/transcript.json. It is on the final's timeline and has the approved spelling fixes. Check its duration against the video first.
   - Any other render, such as renders/final-v<N>.mp4 without a matching deliver/ copy: its timeline may differ, so check durations; if they don't match, transcribe it.
   - Otherwise run the converting-speech-to-text-elevenlabs skill on the source (a paid call). Never substitute a transcript from another take.
4. Find out what the export already carries:
   - **Captions.** Check for subtitle streams with ffprobe, then look at frames across speech for burned-in text and note its position and size. Pipeline finals have no burned-in captions (they ship captions.srt and captions.vtt beside the video) but may carry overlay cards and lower-thirds with text.
   - **Music and SFX.** Listen if possible. Otherwise compare levels in stretches without speech, and say that a signal shows presence, not quality. In a pipeline project, an approved music bed in PIPELINE.md or separate audio tracks in film/ mean the mix has music, and those tracks can rebuild it cleanly.
   - **Picture.** Where the screen, the camera and any overlays sit, and the smallest on-screen text the story needs.
5. Report the probe, the transcript used and why, what the export carries, and the project folder. Stop.

## Phase 1: Find the Shorts

If the source is already a single Short-length sequence (under about 3 minutes and one idea), treat it as one candidate, usually a vertical adaptation.

Otherwise read every spoken line, not just a skim, and propose 3 to 8 candidates. Rank first the strongest takeaway a first-time viewer can understand on its own. A good candidate:

- stands alone: a viewer who hasn't seen the full video understands the topic by second 3;
- carries its own setup. If the takeaway refers back to something said earlier, include that setup line (or two) in the speaker's exact words, and list each join;
- has a specific tension the speech actually resolves (a surprising result, a common mistake, a trade-off, a before and after);
- has its payoff inside the selection, with the qualifications that make it true, and keeps enough footage to show the result on screen;
- has something to show: a screen action, a result, an expression, a diagram;
- runs 30 to 45 s for a takeaway Short, longer only as far as the result needs. An adaptation runs as long as its sequence (YouTube allows up to 3 minutes).

Show a ranked table: rank, slug, recommended mode, source in and out (plus any setup line's source time), length, the hook line (verbatim), the viewer's question, where it pays off, visual evidence available, and the risk (missing context, weak ending, dense UI). Save the table as `shorts/CANDIDATES.md` (mode "x") and cut a low-resolution preview of each candidate into `shorts/reviews/candidates/` so the user can watch them.

Ask in one batch: which candidates to make, the mode for each, and, when the export already has them, how to handle its captions and music. Recommended defaults:
- **Audio:** reuse the export's audio as it is; add no second music bed.
- **Captions, export has none:** add one layer of word-synced captions, since most viewers start muted.
- **Captions, export has burned-in captions:** keep them and add none if they stay whole, readable and inside the safe zone after reframing. Otherwise crop or mask them out completely and add one new layer.

Stop.

## Phase 2: Plan each Short

Do this for each chosen Short. Shorts are independent, so several can be planned and built in parallel with helper agents, one per Short. Only the lead (this skill's main run, or the orchestrator in the pipeline) asks the user and writes shared files; helpers return to it at every stop. Only one video render runs at a time: a helper creates `shorts/render.lock` with mode "x" (its slug and start time) before rendering and deletes it afterwards, and waits while it exists. Takeaway and adaptation Shorts use 2.1, 2.2 and 2.5; produced Shorts use 2.1 to 2.4.

### 2.1 Cut the speech

Read the selection word by word. In a takeaway Short, cut only between sentences or at clean pauses, never inside a phrase, and never reorder lines in a way that changes their meaning. In an adaptation, make no cuts inside the sequence except dead air the user approves. In a produced Short, remove abandoned takes, stutters and dead air. In every mode keep the qualifications, the payoff and natural breaths around joins. A tool reporting zero mistakes can still miss an obvious retake, so review the text yourself. Save `assets/edit-decisions.json` (format below) with a reason for every removal. Render the clean cut once, then derive every word time from the frame-aligned keeps, never from rounding words one by one.

The cut locks after the rough animatic is approved. Any later timing change rebuilds captions, graphics events and sound cues from the same keep map.

### 2.2 Inspect assets before the concept

Before locking the idea, look at the footage itself: contact sheets, full-size frames and short frame strips. Save an asset shortlist in DESIGN.md with exact usable intervals, the visible action, its consequence, provenance, and a possible story role. Let a distinctive source moment shape the idea. Prefer what reads at a glance on a phone: show the complete action and its result before considering a tighter crop. A filled frame is useless if the viewer can't see what's happening.

If the user supplies a reference Short, watch the whole thing, then again with timestamps. Measure its actual resolution, duration and frame rate. Write `REFERENCE-ANALYSIS.md` as a table: time | spoken idea | visual change | sound cue | viewer question | payoff. Separate what you saw from why you think it works, and state limits honestly (a waveform is not listening). A fast montage doesn't mean every Short needs that many cuts. Borrow mechanisms, never its script, copy or assets. Mechanisms that usually transfer:
- an opening visual that backs a truthful promise in the spoken hook;
- a brief crop or caption emphasis on one specific word, then a return to rest;
- a cut to moving footage when it supplies evidence or explains something concrete;
- a visible event for every sound cue, aligned on its audible impact, not its file start;
- curiosity that the retained speech actually resolves;
- an ending right after the payoff, with enough room for the intended action to register.

Note which mechanisms fit this recording and which would distract from it, then design new copy, scenes and motion from the user's own transcript and brief.

### 2.3 Design the journey *(produced)*

Write `DESIGN.md` before any HTML. It names the audience, the visual direction and why, the asset shortlist, the hook, the open loop, escalation, evidence, payoff and CTA, and for each sequence: the viewer's expectation, what develops, the consequence, the single attention target, the rhythm, and the sound.

**Open loops.** Save `OPEN-LOOPS.json` (format below). Plant a specific unresolved state the viewer understands immediately (an empty slot, a broken request, two parts that don't fit), give partial answers, and close it with spoken evidence before the CTA. Default to one main loop and at most one secondary loop open at once. A recurring object is a callback, not a loop, unless its state visibly changes. Don't withhold the topic, fake a failure, or say "wait for it". A comment request is never the answer to the loop. In a list, showing every answer on the first card closes the loop too early. A deliberately incomplete model built for the edit must never be presented as a real product failure or output.

**Three openings.** Draft three materially different openings from the same truthful speech: problem first, result glimpse, or recognition first. For each, record the viewer benefit, the unresolved question, the evidence visible by second 3, and the exact payoff scene. Reject vague teasing and any promise the footage can't keep. Make the first frame meaningful on its own. A surprising action, contradiction, result glimpse or revealing expression beats a logo bumper, added silence, a mandatory flash or a stamp effect. A quiet result that looks impossible can beat a loud montage. Vary the device from Short to Short.

**Rhythm.** Work in sequences: a short burst of discoveries, a brief anticipation, a payoff, room to breathe. The 1 to 2 second visual-event guide is a diagnostic, not a metronome; hold longer when a developing action or the speaker's conviction earns it, and record the reason. Assign transitions by purpose, never by rotation.

**Duplication.** Narration and captions already carry the words. Graphics should show the example, relationship, evidence or consequence. Cut a third restatement of the same sentence as a headline unless the emphasis is deliberate.

### 2.4 Rough animatic *(produced)*

Render the first 3 seconds of each opening cheaply into `reviews/openings/` and compare them for topic clarity, curiosity, muted comprehension and follow-through. Don't pick the loudest one by default. Then build the whole Short as a low-resolution moving animatic with speech and rough sound, using simple shapes and existing assets, and render it to `reviews/animatic/`. Judge story before shadows: fix predictability, missing context and weak payoffs here.

Write `assets/plan.json` (format below). Stop: ask the user to pick an opening (recommend one, with the reason) and approve the animatic.

### 2.5 Framing preview (takeaway and adaptation)

Write a short DESIGN.md: the takeaway in one sentence, the setup line and why a first-time viewer needs it, the viewer's question, where the result shows, and the framing per beat (3.1). For a takeaway Short, compare up to three openings that use the same words, such as starting on the setup line or opening on the result visual while the setup line plays. For an adaptation the opening is fixed: check that the first frame means something and the topic is clear by second 3. If the speech alone can't set up the context, propose one short on-screen context line; it must not repeat a caption.

Render a low-resolution preview of the reframed Short with its captions into `reviews/framing/`, write `assets/plan.json`, and stop for approval of the framing, captions and opening.

## Phase 3: Build, mix and render

### 3.1 Frame for vertical

- Choose full speaker, split, or full supporting footage per beat by where attention should be. Keep expressions and gestures visible.
- For a screen-plus-camera source, build face crops from the native-resolution source, never a downscaled proxy.
- Text safe zone for 1080x1920: x 90 to 930, y 200 to 1600. The right edge and the bottom are covered by the Shorts interface. Adjust caption height to the actual face position in each layout so text never covers the mouth.
- Default to containing the full source frame when a crop would hide context. Avoid a blurred duplicate of the video as automatic vertical fill.
- If the user also wants 1920x1080, compose it separately with its own framing and text placement, and verify it independently.
- For a 16:9 export, pick a framing per beat and change it only at a cut or a motivated move:
  - **Speaker:** crop to the face and gestures.
  - **Stacked:** the screen across the top at full width, the speaker below, captions between them or in the lower safe area.
  - **Punch-in:** a crop on the region of the screen where the action happens. Ease every move, hold still while text is being read, and never drift without a reason.
  - **Full frame:** contained with captions in the free space, only when the whole screen matters and stays readable.
- Readability: the smallest text the story needs should be at least 28 px tall in the 1080x1920 output. Don't upscale a crop more than 1.5x. If a pipeline final is too soft to crop, take that beat's screen or camera pane from the locked cut at native resolution (deliver/transcript.json is on the final's timeline, so check the locked cut's duration matches before using its timestamps). Those panes don't carry the final's overlays.
- Overlay cards and lower-thirds in the export stay fully inside the frame or are cropped out entirely; never leave half-cut text at an edge.

### 3.2 Captions and graphics

- Captions use short phrase groups with each word on its exact onset. Keyword emphasis keeps the speaker's wording.
- **Captions appear once.** Use one caption layer only. Either keep the export's burned-in captions and add none, or remove them completely by crop or mask and add one new layer; never stack two sets or leave fragments at a crop edge. Where an overlay card already shows the exact spoken words, hide the new captions for that moment. If captions are burned in, don't also upload a sidecar caption file for the Short, or viewers who turn on CC see them twice.
- Choose caption contrast from the actual background behind each caption, including qualifiers and small secondary text. Recheck it whenever a graphic scene is replaced with footage.
- Anchor each shot to a spoken phrase and store the phrase and time. Bind sub-element reveals to their own spoken nouns, not fixed staggers. Land captions and impact events within 2 frames of the word onset, with at most 0.15 s of deliberate anticipation.
- Give every extended graphic beat an action with an outcome: criteria turn into checks, a card opens to reveal a result, parts assemble into a system. Avoid title cards that settle and freeze, and identical idle bobbing on every object.
- Give the eye one clear target. Use depth, occlusion, light and camera moves only when they make the action easier to follow.
- Review adjacent shots as silhouettes with headings hidden. If two look like the same card reveal, redesign the weaker one. Vary the mechanism (reveal, unfold, press, connect, process) and spend the strongest action on the most important idea.
- For a minimal premium brief: a coherent material family, one focal action, restrained type, negative space, readable silhouettes, real thickness and bevelled edges, occlusion, directional light and soft contact shadows. Use real 3D when a camera rotation or assembly needs it. Avoid heavy text outlines, arbitrary glowing panels, fake chrome, uniform idle bobbing and repeated flat cards. Negative space should focus attention, not leave the key object too small at phone size. A small object on a blank slide is not premium design.
- Physical materials, when the brief calls for them: paper shows fibres, imperfect edges, folds, perspective and contact shadows; ceramic or metal shows its form through light, not noisy texture. Check these in the encoded close-ups, since texture that vanishes at phone size adds nothing.
- Dimensional headings, when chosen: readable at full and phone size, with a clean edge or bevel and a cast shadow. Flat titles floating above dimensional objects, muddy extrusion and glowing text fail.

### 3.3 Footage and B-roll *(produced)*

- Choose the mix from the story; there is no fixed graphics to footage ratio. Keep a duration ledger: authentic footage, generated footage, designed graphics and speaker-only time. Captions over footage still count as footage. A still with a camera move is a photographic layer, not moving B-roll.
- Use each distinct footage scene once per Short. A new crop, filename, speed, reverse or grade doesn't make it a new scene. Record every insert in `assets/footage-ledger.json` (format below).
- Prefer a specific action with a readable consequence over generic typing footage. Dense on-screen text must not be the only way to understand a quick insert.
- Inspect the first encoded frame of every screen-recording insert: a fractional seek into the source must not leave an empty viewport before the footage appears. Check the source clip is long enough for its slot at the chosen speed, so it doesn't run out early.
- Generated inserts only with a provider the user names and approves. Save the model, prompt, job id and chosen output; reuse finished jobs instead of resubmitting. Download and inspect the whole selected interval at full size for malformed hands, gibberish text, stray marks and implausible actions. Generated B-roll must really move, and it can add surprise but never stand in for captured evidence.
- Product stories: prefer real material (official pages and docs, authentic screen recordings). Keep source URLs, and label authentic, illustrative and generated footage separately. Never show real credentials or private data in a capture.
- Named people: audit the transcript for people, products and places before storyboarding. When recognising a real person matters, use a verified photo from their own site or another attributable source, save provenance, and never generate a likeness.

### 3.4 Brand assets

Use the exact asset the user supplies first; otherwise the brand's official site or media kit. Save the source URL or path, the original file and its sha256. Preserve shape and proportions, and animate the surface carrying the logo rather than altering its geometry. If no verified asset exists, use the brand name as plain text. Check every logo occurrence in the final encode against its source.

### 3.5 Sound

- **Existing audio (takeaway and adaptation).** Reuse the export's audio. Add no bed when the mix already has music, and no SFX unless asked. When cutting a mixed track, cut at the end of a phrase on a low point, crossfade 10 to 30 ms on voice alone and 100 to 250 ms when music runs underneath, and listen to every join. If the music jumps or a beat doubles, move the cut. If film/ has separate voice and music tracks, rebuild the Short's mix from them at the same levels for cleaner joins. Measure loudness and true peak, and change only gain if they're out of range; don't re-master a finished mix.
- **Voice first.** Normalise the voice before mixing. Voice stays dominant throughout.
- **Music.** Use a bed the user supplies, or one from the media-use skill if installed. Save its source and licence, since unlicensed music can block or claim the Short. Start it 14 to 20 dB under the voice, duck under speech, and fade cleanly. If the user says it's too loud, lower the bed relative to the reviewed version and prove the bed-to-voice gap grew after mastering; a quieter master alone is not a fix.
- **Sound effects.** Build them from the visual-event map: contact on object landings, swipes on movement, restrained tones on checks. Align the audible onset or impact peak, not the file start (trim leading silence). Score anticipation, contact and release separately, vary density, and let some cuts pass without a whoosh. "More SFX" means a richer event score, not louder music or a whoosh on every cut.
- **Opening hit.** Land its impact within 2 frames of the visual, shape its tail around the first word, and dip the bed briefly if needed. The first spoken word must survive the hit.
- **Master** *(produced)*. About -16 LUFS integrated and -1 dBTP or lower, adapted to the source's dynamics rather than crushed.

### 3.6 Render

Use the HyperFrames timeline contract: one registered paused timeline per composition covering the full duration, local assets only, muted video with audio on separate tracks, and the animation on the footage wrapper. Run `hyperframes check`, inspect the live preview, render a draft into `reviews/draft/`, review it, revise, then render the final into `renders/short-v<N>.mp4`. Wait for fonts before capture. Normalise every video input to the same frame time base before overlaying. If framework capture stalls, a deterministic graphics export plus ffmpeg assembly is acceptable. A takeaway or adaptation Short with no new graphics can be built with ffmpeg alone: crops, scaling, captions as a styled subtitle overlay, and the audio trims and crossfades above.

Final file: 1080x1920, H.264 High, yuv420p, AAC 48 kHz, constant frame rate matching the plan, `-movflags +faststart`.

## Phase 4: Checks and delivery

### 4.1 Structural checks

Build or reuse `short_checks.py` (Python 3 standard library only). Look for it in a previous Short's folder or the pipeline's `tools_from` folder; reuse it only if its self-test passes. Otherwise write it from this spec and run its self-test first.

`python3 short_checks.py <short-folder>` reads `assets/plan.json`, `assets/transcript.json`, `assets/edit-decisions.json` and, if present, `assets/footage-ledger.json`, prints a JSON result `{ok, errors, metrics}` and exits 1 on any error.

Plan and timing checks (tolerance 0.005 s unless stated):
- fps is a positive number, there is at least one scene, `mode` is takeaway, adaptation or produced, and `captionSource` is new, burned-in or none.
- `source.md5` matches the source file now, so the original is untouched.
- With `captionSource` new: caption words equal retained transcript words (ignoring `spacing` entries) in count, text and order, and each caption word's start and end match its transcript word. With burned-in or none, `captions` is empty.
- Every word lies inside the timeline and has end > start.
- Every word falls inside one kept range (0.016 s slack) without crossing a cut, and its edited start equals `keep.start + (word.sourceStart - keep.sourceStart)` within 0.006 s.
- Scene ids are unique, scenes are contiguous from 0 with no gap or overlap, each has positive duration, each start is frame-aligned, and the last end equals the duration.
- Each scene has an `anchor` and `anchorTime`, and `anchorTime - start` is between -0.15 and +0.2 s.
- B-roll layouts point to a moving asset that exists.
- Every event references a real scene and sits inside the timeline. In produced mode, any gap between visual events over 2.2 s needs a `holdReason` on its scene; other modes only report the longest gap.
- In adaptation mode, every removal between the first and last keep has `approved: true`.
- Caption groups don't truncate their first or last word and don't overlap each other.
- Metrics: duration, retained words, scene count, average shot length, event count, longest event gap, and speaker share (face, split, stacked and broll-split time over duration).

Footage checks:
- Every row has a `sourceSceneId`, and no scene id repeats.
- `sha256` is 64 lowercase hex characters and matches the local file, which must sit inside the Short's folder.
- Each interval has `sourceStart >= 0` and `sourceEnd > sourceStart`. Two rows with the same hash must not overlap.
- Every B-roll scene in the plan has exactly one row, and every row belongs to a B-roll scene.

Self-test with negative controls: a caption shifted by 0.3 s, a one-frame gap between scenes, an omitted spoken word, a repeated footage scene, overlapping intervals from the same file, captions present when `captionSource` is burned-in, an unapproved removal inside an adaptation, and a changed source md5 must each fail. Never loosen a check to make the current Short pass.

The checks catch structure only. They can't judge taste, motion or the listening pass, so an empty error list is not a quality pass.

### 4.2 Review the encoded final

Check the encoded file, not the composition:

| Gate | Evidence | Fails when |
|---|---|---|
| Reason to stay (priority 1) | Specific benefit, open question, evidence visible by 3 s, and the real payoff | Attention grabbed with no reason to stay, vague tease, promise not kept |
| First 3 seconds | Encoded first frame, impact, reveal and return to the edit, frame by frame; first word clear | Caption-only opening, audio lead-in, masked first consonant, unrelated bumper |
| Stands alone | A first-time viewer gets the setup, the takeaway and the result without the full video | Starts mid-thought, refers to "as I said", ends before the result shows |
| Wording and audio kept (takeaway, adaptation) | Short's words match the source words for every keep; audio reused; every join listened to | Reworded or reordered line, a new bed over existing music, a jump at a join |
| Captions once | Frames across speech show exactly one caption layer; no sidecar file when captions are burned in | Two caption sets, old captions cut at an edge, a card and a caption showing the same words |
| Phone readability | Smallest needed text at least 28 px tall, crops upscaled 1.5x or less, checked at phone size | Unreadable screen text, soft upscaled crop, half-cut overlay |
| Original intact | Source md5 matches the pre-flight value; the Short is a separate MP4 | Source re-encoded, moved or overwritten |
| Story | Exact retained script, hook, full argument, payoff, CTA | Leftover retake, lost qualification, unrelated insert |
| Open loops | Planted unresolved state, timed partial answers, earned closure before the CTA | Random question mark, decoration posing as a loop, context withheld, loop never answered |
| Asset discovery | Shortlist inspected before the concept locked, exact intervals, readable action and consequence | Storyboard locked before looking at the footage, dense UI shown too briefly to read |
| Rough edit | Three distinct openings and a moving animatic reviewed before polish | Opening chosen for loudness, a predictable slideshow polished anyway |
| Rhythm and reading load | Density changes by sequence, anticipation then payoff, captions versus headings audited | Metronome cuts, three copies of one sentence, competing reveals at once |
| Cadence | Shot lengths and the visual-event map | Repeated template, a gap over 2.2 s with no story reason |
| Entertainment review | Timestamped critique kept apart from technical checks, review mode stated | Playback completion reported as engagement, an invented retention score |
| Word timing | Words derived from the keep map, fresh transcription of the final audio, spot checks at joins | Clipped consonant, missing word, caption ahead of speech |
| Layout | Every hero frame at full size and phone size, caption contrast against its real background | Face cropped, mouth covered, text outside the safe zone, low-contrast qualifiers |
| Motion | Contiguous encoded frames across every cut and transition | Black flash, one-frame pop, freeze, clashing moves |
| Layered entertainment | Encoded action-to-result sequences, foreground and background separated, moving contact shadows | Same idle bob on every card, title swaps with no consequence, settle-and-freeze beats |
| Editorial variety | Adjacent silhouettes and mechanisms compared with headings hidden | The same card reveal with new words, activity with no story outcome |
| Product authenticity | Saved source URLs, real page interactions or official marks where used | Invented logo, fabricated product evidence, private data in a capture |
| Named entities | Transcript audit, verified photo or authentic source where recognition matters, provenance saved | Name-only treatment for a central person, synthetic portrait passed off as real |
| Logo fidelity | Exact supplied or official asset, its sha256, and every encoded occurrence compared to it | Generic stand-in mark, traced or generated logo, distorted proportions |
| Footage balance | Duration ledger by type over the total runtime, story-based reasons, authentic and generated kept apart | Shot-count percentages, facecam or still zooms counted as B-roll, a run of repetitive diagrams |
| B-roll | Probed moving footage long enough for its slot, the selected interval reviewed, exact frame count per segment, first frame of each screen insert | Still with a zoom, irrelevant action, synthetic proof, clip running out early, empty first frame |
| No repeated footage | Scene identity plus hash and interval ledger, with negative controls | The same scene replayed, renamed, recropped, reversed or regraded |
| Action framing | Start, middle, end and action peaks in each ratio at phone size | Enlarged B-roll hides context, captions over the evidence, unreadable UI as the only explanation |
| Paper depth (paper briefs only) | Close inspection of edges, shadows and perspective | Flat rectangles used as decorative slide boxes |
| Dimensional type (when chosen) | Major headings at full and phone size: edge, cast shadow, readable perspective | Flat titles above dimensional objects, muddy extrusion, glowing text |
| Material realism (physical briefs) | Encoded close-ups and motion: fibres, imperfect edges, contact and cast shadows, directional light | Flat fills with blur shadows, texture lost at phone size, noise over the words |
| Minimal craft (when requested) | Readable focal object, thickness, perspective, restrained type, light and contact shadows, sequence variety | Tiny object on an empty slide, harsh strokes, repeated flat cards, decorative motion |
| Audio revision | Measured bed reduction against the reviewed version, varied SFX with checked contact times | Master merely quieter, bed still masks the voice, more music in place of SFX |
| Sound | A real listening pass when possible, plus stem and mix measurements | Voice buried, loud repeated whoosh, cue off its landing, clipping |
| Delivery | Every requested ratio framed and reviewed on its own, correct duration, fast-start MP4, final sha256 | Wrong size, missing last syllable, stale export |

The artistic test: every shot advances the story or shifts the emotional emphasis. Cut any effect that only shows off the renderer. Most graphics should show an object doing something (a spec filling, a test resolving, a workspace assembling), and at least one metaphor should return with a changed meaning or a completed state.

State honestly which review modes were available. A waveform shows levels, not whether the music feels right. Transcription shows words, not whether a join sounds natural. Contact sheets and successful playback are visual evidence, not an uninterrupted viewing. When real-time viewing isn't possible, review chronological samples every 0.25 to 0.5 s plus contiguous strips at every action, and say so.

Write `ENTERTAINMENT-REVIEW.md` separately from the technical checks: timestamped attention drops, predictable stretches, unresolved promises and reading overload. Fix the weakest sequences, then recheck them in context. Ask of each sequence what makes it entertaining beyond looking professional; a new heading or caption alone isn't an answer. Keep audience data and editorial judgment apart: if the user later shares retention data, tie each drop-off to the exact edit moment without assuming the edit caused it.

### 4.3 Deliver

Write `VERIFY.md` per Short: the final file's absolute path and sha256, duration and spec, the check results, the gate table with evidence, every revision, review modes used, and anything unresolved. Never claim a pass from code inspection, file existence or an empty error list. Archive superseded renders instead of deleting them, and never label a draft final.

Report for each Short: the absolute path of the final MP4 (a separate file in `renders/`), the source md5 unchanged, whether to upload a caption file with it, a suggested Short title (the hook in plain words, under 60 characters), and the open decisions. Keep the composition, assets, transcripts, keep map, plan, stems, reference analysis and QA evidence in the Short's folder. Stop.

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
{"duration": 42.5, "fps": 30, "mode": "takeaway", "captionSource": "new",
 "source": {"path": "deliver/final-v3.mp4", "md5": "<md5 at pre-flight>"},
 "scenes": [{"id": "s00", "start": 0, "end": 2.4, "layout": "face", "kind": "hook",
             "anchor": "Most teams get this wrong", "anchorTime": 0.10}],
 "events": [{"time": 0.10, "type": "slot-empties", "visual": "s00", "anchor": "Most teams"}],
 "captions": [{"start": 0.10, "end": 0.80,
               "words": [{"text": "Most", "start": 0.10, "end": 0.32, "sourceStart": 611.30, "sourceEnd": 611.52}]}]}
```

Layouts: `face`, `split`, `stacked`, `punch-in`, `full-frame`, `graphic` (or `paper` for a paper brief), `broll`, `broll-split`. `captionSource` is `new` (one new layer; any burned-in captions cropped or masked out, noted in DESIGN.md), `burned-in` (the export's own captions kept) or `none`. In adaptation mode, a removal inside the sequence carries `"approved": true`. For B-roll scenes, `kind` names the asset `assets/<kind>.mp4`. Events are real visual actions, never filler added to satisfy pacing. A long hold carries `holdReason` on its scene.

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
