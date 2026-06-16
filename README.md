# footage-edit-breakdown

A Claude Code skill (`/footage-edit-breakdown`) that turns raw footage + a finalized script into a production-ready beat-by-beat edit guide.

## What it does

1. Scans your footage folder (talking head clips + screen recording B-roll)
2. Reads packed transcripts with phrase-level timestamps
3. Maps every script beat to the best available clip
4. Selects primary takes and alternates using your A/B/C/D grade system
5. Outputs `edit-guide.md` — a handoff doc an editor can follow top-to-bottom

## How to use

Install the skill by copying `SKILL.md` into your Claude Code commands folder:

```bash
cp SKILL.md ~/.claude/commands/footage-edit-breakdown.md
```

Then invoke it in any Claude Code session:

```
/footage-edit-breakdown
```

## Naming convention

Clips must be named: `{number}_{slug}_{grade}.mp4`

- `A` = best take, clean, preferred delivery
- `B` = good take, minor issue
- `C` = partial — cut off or incomplete
- `D` = unusable (skip)

## Folder structure expected

```
campaigns/{campaign}/video/
├── footage/
│   ├── talking head/
│   │   ├── 01_{slug}_A.mp4
│   │   └── edit/
│   │       ├── transcripts/     (per-clip JSON from Whisper)
│   │       └── takes_packed.md  (packed phrase-level transcript)
│   └── screenrecords/
│       └── {session}/
│           └── 01_{slug}_A.mp4
└── video-script-v{n}.md
```

## Outputs

- `footage/talking head/edit/takes_packed.md` — if transcripts exist but pack file doesn't
- `edit-guide.md` — the full beat-by-beat cut list

## Built from

The Curtis Howland Meta Diagnostics campaign (`/dev/linkedin-content-planner/campaigns/curtis-howland-meta-diagnostics/`). That campaign's `takes_packed.md` and `edit-guide.md` are the reference implementation this skill is based on.
