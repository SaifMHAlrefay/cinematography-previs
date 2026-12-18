# Cinematography and Previs

**Shot design, lenses, camera moves, storyboards, animatics, editing rhythm and delivery specs for 3D films, trailers and social video.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(3D cinematography). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Platform specs change — dated December 2026.

## What's inside

```
cinematography-previs/
├── SKILL.md        # when to use it, method, rules (loaded first)
├── scripts/        # small standard-library Python calculators (run with --help)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/delivery-specs.md` | Delivery specs (checked December 2026 — platforms change specs; verify before delivery) |
| `references/editing-sound.md` | Editing and sound hand-off |
| `references/shot-grammar.md` | Shot grammar |
| `references/sources.md` | Sources |
| `references/storyboard-animatic.md` | Storyboards, animatics and shot lists |
| `references/unreal-sequencer.md` | Unreal cinematics (UE 5.8/5.9, December 2026) |

| Script | What it does |
|---|---|
| `scripts/animatic_builder.py` | Build a sequencer animatic from still images and durations (seconds). |
| `scripts/camera_rig.py` | Camera rigs with eased keys: orbit, dolly (push-in/pull-out), crane, truck. |
| `scripts/fov_converter.py` | Focal length <-> field of view <-> sensor, crop factors and equivalent lenses. |
| `scripts/safe_zones.py` | Safe-zone rectangles (pixels) for social vertical video and broadcast title/action safe. |
| `scripts/shot_list_markers.py` | Shot list CSV -> timeline markers (bound to cameras when names match) + runtime report. |

Every script uses only the Python standard library, makes no network calls and has a `--selftest` flag.

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/cinematography-previs ~/.claude/skills/cinematography-previs
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/cinematography-previs .claude/skills/cinematography-previs
```

**Claude.ai / Claude desktop app**: download [`dist/cinematography-previs.skill`](dist/cinematography-previs.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Which lens and camera move for a hypercar reveal?

> Turn this shot list into timeline markers.

> Build an animatic from these storyboard frames.

> What are the safe zones for a vertical Reel?

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
