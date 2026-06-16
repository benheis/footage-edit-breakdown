---
name: footage-edit-breakdown
version: 1.0
description: >
  Turn raw footage + a finalized script into a beat-by-beat edit guide.
  Takes a campaign folder with talking-head clips and screen recording B-roll,
  reads packed transcripts, maps script beats to best takes, selects alternates,
  and outputs a production-ready edit-guide.md. Invoke when you have footage
  on disk and a locked (or near-locked) script. Outputs: takes_packed.md
  (if not yet generated) and edit-guide.md with full beat tables.
  Triggers on: footage edit, edit breakdown, shot list, cut list, edit guide,
  map script to footage, take selection, which clip should I use.
---

# /footage-edit-breakdown

Turn raw footage into a production-ready cut list.

This skill reads your footage directory, your packed transcripts, and your
finalized script — then produces a beat-by-beat edit guide that tells an
editor exactly which clip to use, at what timestamp range, for every beat
of the video.

---

## Why This Exists

The gap between "footage shot" and "editor sitting down to cut" is a black
box. Without a structured breakdown:

- Best takes get missed because the editor is guessing from filenames
- VO timing gets eyeballed instead of mapped to actual transcript ranges
- B-roll cue points aren't documented, so cuts happen in the wrong place
- There's no record of why a take was chosen (or skipped)
- Version history of script beats vs. footage becomes impossible to track

This skill eliminates that gap. The output (`edit-guide.md`) is a handoff
document an editor can open, follow top-to-bottom, and produce a first cut
without watching all the raw footage.

---

## What You Need Before Running

```
Required
├── Footage directory         talking-head clips + screen recording B-roll
│                             following the naming convention (see below)
├── Script file               finalized or near-final video script
│                             structured into beats (see below)
└── Transcripts               per-clip JSON files OR takes_packed.md
                              (if neither exists, this skill walks you through it)

Optional
└── Campaign brief            provides target duration + format context
```

---

## Naming Convention (Required)

Every clip must follow this format before the skill can select takes:

```
{number}_{slug}_{grade}.mp4

number   Two-digit sequence: 01, 02, 03...
slug     Short kebab-case description of what's in the clip
grade    Single letter: A, B, C, or D

Examples:
  03_hook-healthy-or-surviving_A.mp4     best take of the hook
  07_tool-intro-and-build-context_B.mp4  good take, minor issue
  10_setup-questions-cutoff_C.mp4        partial — got cut off mid-sentence
  05_identity-fragment_D.mp4             unusable fragment, wrong angle
```

**Grade definitions:**

| Grade | Meaning | Use |
|-------|---------|-----|
| A | Best available take. Complete, clean, preferred delivery | Primary select |
| B | Good take, minor issue (slight stumble, energy slightly off, alt angle) | Alternate if A has a problem |
| C | Partial take — cut off, wrong start, incomplete sentence | Use only for specific phrases you can cut around |
| D | Unusable — wrong framing, audio error, fragment, wrong subject | Skip |

**Apply grades while organizing footage, before running this skill.**
Grading happens in your file manager or during first playback review.
Do not wait for the skill to grade clips — you are the only one who knows
what happened on set.

---

## Folder Structure

```
campaigns/{campaign}/video/
├── footage/
│   ├── talking head/
│   │   ├── 01_{slug}_A.mp4
│   │   ├── 02_{slug}_D.mp4
│   │   └── edit/
│   │       ├── transcripts/           per-clip JSON files (one per .mp4)
│   │       └── takes_packed.md        packed phrase-level transcript
│   └── screenrecords/
│       ├── {session name}/
│       │   ├── 01_{slug}_A.mp4
│       │   └── ...
│       └── {session name 2}/
│           └── ...
├── video-script-v{n}.md               finalized script with beats
├── edit-guide.md                      OUTPUT of this skill
└── Final edit/
    └── {Campaign Name}/
        ├── {Campaign Name}.mp4
        └── {Campaign Name}.srt
```

---

## How to Invoke

```
/footage-edit-breakdown
```

Then answer the two setup questions:

```
1. What is the path to your campaign's video folder?
   (e.g. ./campaigns/my-campaign/video/)

2. What is the filename of your finalized script?
   (e.g. video-script-v9.md)
```

The skill will then scan the folder, report what it found, and proceed
through the phases below.

---

## Phase 1 — Footage Inventory

Scan the footage directory and produce a structured inventory report.

**What to scan:**

1. `footage/talking head/` — all `.mp4` files in the root of this folder
2. `footage/screenrecords/` — all `.mp4` files across all session subfolders
3. `footage/talking head/edit/transcripts/` — all `.json` transcript files
4. `footage/talking head/edit/takes_packed.md` — if it exists

**Inventory output format:**

```
FOOTAGE INVENTORY
─────────────────────────────────────────────────────

Talking Head Clips: {N} total
  A-grade: {N}    B-grade: {N}    C-grade: {N}    D-grade: {N}

  01_hook-cutoff_D.mp4                         6.1s
  02_hook-cutoff_D.mp4                         6.6s
  03_hook-healthy-or-surviving_A.mp4           7.8s    ← primary
  ...

Screen Recordings: {N} total across {N} sessions

  Session: first screen record ({N} clips)
    01_github-repo-file-structure_A.mp4        4.2s
    02_github-readme-install-command_A.mp4     3.8s
    ...

  Session: second screen record ({N} clips)
    01_dashboard-priority-action-recommendations_A.mp4   5.1s
    ...

Transcripts: {N} JSON files found
Takes Packed: ✓ found / ✗ not found

─────────────────────────────────────────────────────
GRADE SUMMARY:  A: {N}  B: {N}  C: {N}  D: {N}
TRANSCRIPT STATUS: {status}
```

**Flag immediately if:**
- D-grade clips outnumber A+B-grade clips (possible grading error or heavy re-shoot needed)
- Transcripts exist but `takes_packed.md` is missing (run Phase 2 before continuing)
- Any clip in the script's slug map has no corresponding file in the folder

---

## Phase 2 — Transcript Verification

Before mapping beats, transcripts must be packed into `takes_packed.md`.

**If `takes_packed.md` already exists:**

```
takes_packed.md found — {N} clips, {N} phrases.
Proceeding to Phase 3.
```

**If individual JSON transcripts exist but `takes_packed.md` does not:**

Generate `takes_packed.md` from the JSON files. The format is:

```markdown
# Packed transcripts

Phrase-level, grouped on silences ≥ 0.5s or speaker change.
Use `[start-end]` ranges to address cuts in the EDL.

## {FILENAME}  (duration: {N}s, {N} phrases)
  [000.00-000.00] S0 {phrase text}
  [000.00-000.00] S0 {phrase text}

## {FILENAME}  (duration: {N}s, {N} phrases)
  [000.00-000.00] S0 {phrase text}
```

Rules for packing:
- Group phrases separated by ≥ 0.5 seconds of silence
- One group per line with its `[start-end]` range
- Omit D-grade clips (flag them in a SKIPPED section at the bottom)
- Sort by filename (the numeric prefix keeps them in shoot order)
- Round timestamps to two decimal places

**If no transcripts exist at all:**

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│  ✗ NO TRANSCRIPTS FOUND                             │
│                                                      │
│  This skill requires per-clip transcripts to map    │
│  script beats to exact timestamp ranges.            │
│                                                      │
│  Recommended: Run Whisper on your talking head clips │
│                                                      │
│  whisper footage/talking\ head/*.mp4                │
│    --model medium                                   │
│    --output_format json                             │
│    --output_dir footage/talking\ head/edit/transcripts/ │
│                                                      │
│  After transcripts are generated, re-run this skill. │
│                                                      │
└──────────────────────────────────────────────────────┘
```

Do not proceed past Phase 2 without transcripts. The edit guide without
timestamp-level data is just clip names — not useful for an editor.

---

## Phase 3 — Script Beat Parsing

Read the script file and extract beats.

**What is a beat?**

A beat is a discrete unit of the video with its own:
- Name / label (e.g. HOOK, IDENTITY, DEMO TRANSITION)
- VO line(s) — the exact words spoken
- Visual type — on-camera talking head, B-roll overlay, or mixed

**Beat detection rules:**

1. If the script has explicit beat headers (e.g. `### BEAT 3 — TOOL INTRO`), use them directly
2. If the script has scene breaks (`[SCREEN: ...]` or `---`), treat each break as a beat boundary
3. If the script is continuous prose, segment by topic shift + VO line count (~2-4 sentences per beat)
4. Ask the user to confirm the beat list before proceeding to take selection

**Beat confirmation output:**

```
SCRIPT BEATS DETECTED — {N} beats
─────────────────────────────────────────

  1. HOOK / PROBLEM           ~{N} words / ~{N}s
     "{first few words of VO}..."

  2. IDENTITY                 ~{N} words / ~{N}s
     "{first few words of VO}..."

  3. TOOL INTRO               ~{N} words / ~{N}s
     "{first few words of VO}..."

  ...

─────────────────────────────────────────
Target duration: {N}s ({N} min {N}s)
Estimated raw beat time: {N}s

Does this beat breakdown look right?
Proceed, or tell me what to adjust.
```

**Duration calculation:**
- ~150 words per minute at natural conversational pace
- ~2.5 words per second is the baseline for VO timing
- Use the actual transcript timing (from takes_packed.md) to override estimates
  once clips are matched

---

## Phase 4 — Take Selection

For each beat, find the best available clip from `takes_packed.md`.

**Matching logic:**

1. **VO match first.** Search `takes_packed.md` for phrases that match the
   VO line of the beat (fuzzy match on key nouns/verbs, not exact string).
   The matching clip's filename reveals the take grade.

2. **Grade priority.** Among clips containing matching phrases:
   - Prefer A-grade clips
   - Use B-grade as alternate (note what the issue is)
   - Use C-grade only if the needed phrase falls within a clean range
   - Never select D-grade clips

3. **Timestamp extraction.** From the matching clip entry in `takes_packed.md`,
   extract the exact `[start-end]` range for the VO phrase.

4. **VO continuity.** Some beats span multiple phrases from a single long clip
   (e.g. the demo walkthrough clip covers beats 5-10). Note the full clip and
   the specific range per beat.

5. **B-roll assignment.** B-roll clips (screen recordings) are assigned by
   matching the VO cue word to what should be on screen at that moment.
   For each B-roll cut, specify:
   - Clip filename
   - Trigger cue (the word in the VO where the cut happens)
   - Approximate hold duration

**Take selection output (per beat):**

```
BEAT {N} — {NAME}
VO: "{script line}"
─────────────────────────────────────
Primary TH:   {clip filename}
              Range: [{start}-{end}]   ~{N}s
              Grade: A
              Why: Cleanest delivery of the agency line.

Alternate:    {clip filename}
              Range: [{start}-{end}]   ~{N}s
              Grade: B
              Why: Use if primary has a framing issue.

B-Roll:       none / {clip filename}
              Cue: on "{word}"
              ~{N}s hold

Status: ✓ covered
```

**Flag when:**
- No A or B clip contains the VO phrase (needs re-shoot or script adjustment)
- The best matching clip is C-grade and the needed phrase is near a cutoff
- Two adjacent beats use VO from the same long clip (note continuity)

---

## Phase 5 — Edit Guide Output

Produce `edit-guide.md` in the campaign's video folder.

The edit guide is the primary deliverable. An editor should be able to open
this file and cut the video without watching all the raw footage first.

### Header

```markdown
---
campaign: {campaign-name}
version: v1
script-ref: {script filename} ({version label})
status: selects locked, ready to cut
---

# Edit Guide — {Campaign Name}

## Format

{Describe the video format: e.g. talking head on-camera for hook + identity,
screen recording B-roll for demo section, VO continuous throughout.}
```

### B-Roll Best Selects Section

Group all B-roll selects by scene category before the beat-by-beat guide.
This gives the editor a single place to find every B-roll clip, separate from
the beat tables.

```markdown
## B-Roll Best Selects

Consolidated from `footage/screenrecords/`.
One pick per scene. Alternates noted where the gap is close.

### {Scene Category — e.g. GitHub / Install Flow}

| Scene | Pick | Session | Note |
|-------|------|---------|------|
| {description} | `{filename}` | {session name} | {why this one} |

Skip: `{filename}`, `{filename}` — {reason (duplicates / low value / blurry)}
```

### Beat-by-Beat Section

One section per beat, in script order.

```markdown
## Beat-by-Beat Edit Guide

Script reference: {script filename}.
TH = talking head (on-camera). B-roll = screen recording cutaway.

---

### BEAT {N} — {NAME}
**VO:** "{exact script line}"

| Layer | Clip | Range | Duration |
|-------|------|-------|----------|
| TH (on-camera) | `{clip}` | full / [{start}-{end}] | ~{N}s |
| B-roll | `{clip}` | on "{cue word}" | ~{N}s |
| TH audio (VO) | `{clip}` | [{start}-{end}] | continuous |

**Notes:** {Why this clip was chosen. What to watch for. Alternate option if primary has an issue. Whether to stay on camera or cut to B-roll and when.}

---
```

### Timeline Summary Table

```markdown
## Timeline Summary

| Beat | On-Camera | B-Roll Primary | Est. Duration |
|------|-----------|----------------|---------------|
| 1 Hook | `{clip}` | — | ~{N}s |
| 2 Identity | `{clip}` | — | ~{N}s |
| 3 Tool intro | `{clip}` | {clip} | ~{N}s |
...
| **Total** | | | **~{N}s** |

{If total exceeds target}: Target is {N}s — tighten by {specific suggestion:
e.g. trim diagnostics list to 4 of 7 B-roll cuts, compress install walkthrough
to 3 cuts instead of 5}.
```

---

## Duration Guidance

| Target | What to cut |
|--------|-------------|
| Over target by < 15% | Trim long beats at the phrase level (use `[start-end]` ranges) |
| Over target by 15-30% | Remove 1-2 lowest-value beats entirely; collapse adjacent similar beats |
| Over target by > 30% | Script needs another pass before editing — flag to writer |
| Under target | Add B-roll holds, slow reveal cuts, or restore trimmed phrases |

**Word-count baseline:** ~150 words/min natural speech. Use actual transcript
timestamps where available — they always win over estimates.

---

## Common Issues and Fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| No A-grade clip covers a key beat | Re-shoot needed | Flag the beat in the guide as NEEDS RESHOOT |
| Two beats need VO from the same clip | Long demo clip covers multiple beats | Split into sub-ranges — note the break point in the beat tables |
| B-roll is blurry or the grade is C/D | Screen recording was low quality | Swap for the alternate; if no alternate, re-record the screen |
| Transcript timing is off | Whisper drift on long clips | Use a short reference phrase near the target line to anchor the search |
| Script changed after clips were shot | Late script revision | Re-check VO match for changed lines; flag as UNMATCHED if no clip covers the new wording |
| C-grade clip is the only option for a key line | Nothing else was shot | Note the cutoff point; if the needed phrase is before the cutoff, it's usable — extract that range |
| Multiple clips cover the same beat equally | Two A-grade takes of the same line | Compare energy, framing, and pacing — pick the one that flows best with the beats before and after |

---

## Output Files

```
campaigns/{campaign}/video/
├── footage/talking head/edit/
│   └── takes_packed.md         ✓ generated by Phase 2 (if missing)
└── edit-guide.md               ✓ generated by Phase 5
```

`edit-guide.md` is the primary handoff document. Share it with the editor
alongside the raw footage folder.

---

## What's Next After the Edit Guide

```
WHAT'S NEXT

Your edit guide is ready. Next moves:

→ Cut the video          Open your NLE, load edit-guide.md,
                         work beat by beat top-to-bottom

→ /content-atomizer      Once the final cut is exported,
                         atomize the video into platform posts,
                         captions, clips, and a content calendar

→ Re-shoot flagged beats If any beats are marked NEEDS RESHOOT,
                         schedule a pickup session before editing

Or tell me what you're working on.
```

---

## Quick Reference

| Phase | What happens | Output |
|-------|-------------|--------|
| 1. Ingest | Scan footage directory, catalog clips by type and grade | Inventory report |
| 2. Transcripts | Verify or generate takes_packed.md | takes_packed.md |
| 3. Beat parsing | Extract beats from script, confirm with user | Beat list |
| 4. Take selection | Match VO phrases to transcript entries, pick grades | Per-beat selects |
| 5. Edit guide | Write edit-guide.md with beat tables + timeline summary | edit-guide.md |
