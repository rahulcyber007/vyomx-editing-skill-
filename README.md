# VyomX Editing Skill

[![Version](https://img.shields.io/badge/version-2.1.0-blue.svg)](https://github.com/rahulcyber007/vyomx-editing-skill-)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/rahulcyber007/vyomx-editing-skill-)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-orange.svg)](https://github.com/rahulcyber007/vyomx-editing-skill-)
[![Antigravity](https://img.shields.io/badge/Antigravity-skill-purple.svg)](https://github.com/rahulcyber007/vyomx-editing-skill-)
[![Format](https://img.shields.io/badge/format-9%3A16%20vertical-red.svg)](https://github.com/rahulcyber007/vyomx-editing-skill-)

> **Tools are shared. Taste is not.**
> Which line. Which shot. When to stop.

An ultra-pro AI editing system for short-form vertical video. It teaches
Claude Code and Antigravity to edit like a disciplined agency editor:
dark studio, direct-to-camera, engineered kinetic text, proof on screen,
one idea, one CTA — with a zero-defect QC gate before anything ships.

## Why this skill

Every creator has the same AI, the same templates, the same editing apps.
What separates an expensive-looking Reel from a forgettable one is judgment.
This skill encodes that judgment as exact, checkable rules an AI agent can
follow without guessing:

- **Six-beat structure** with timestamp maps for 30 s and 35 s videos
- **Hook engineering** — seven formulas plus a four-part hook test
- **Kinetic text engineering** — sizes, safe zones, word-pop sync tolerances
- **Motion system** — hard cuts only, push-in/punch-in specs, shot-scale plan
- **Clone effect and screen-recording** playbooks, including a privacy gate
- **Audio spec** — −14 LUFS, true-peak ceiling, music-under-voice rule
- **Retention mechanics** — pacing rules to apply and measure, no fake promises
- **Caption formula, export spec, and worked examples** with full beat tables
- **Reference study system** — shot/layer breakdowns, pace fingerprints,
  measured motion/colour/sound, several references without blending
- **Effect catalogue** — 10 effect families, plain names, entry schema,
  status earned through cross-check plus owner approval
- **Precision cutting** — word clock, frame-exact joins, retake/stumble
  removal, talk-over-screen mapping that never shows an action early
- **Sound design map** — one sound per event, hit alignment, music rights
- **Privacy gate** — tracked blur and a final-render check before sending
- **Long-video-to-Reel** shape and cross-check tolerances (±1 frame,
  ~6 px, ΔE 5)
- **QC gate** — every box must pass before export is declared done
- **Honesty rules** — no invented proof, no borrowed lines, no view guarantees

## Install

### Claude Code

Project-level (this repo only):

```bash
mkdir -p .claude/skills/vyomx-editing-skill
curl -o .claude/skills/vyomx-editing-skill/SKILL.md \
  https://raw.githubusercontent.com/rahulcyber007/vyomx-editing-skill-/main/SKILL.md
```

Personal (all projects): use `~/.claude/skills/vyomx-editing-skill/SKILL.md`
instead.

### Antigravity

Workspace-level:

```bash
mkdir -p .agent/skills/vyomx-editing-skill
curl -o .agent/skills/vyomx-editing-skill/SKILL.md \
  https://raw.githubusercontent.com/rahulcyber007/vyomx-editing-skill-/main/SKILL.md
```

If your Antigravity version uses a different skills path, follow its
current documentation and keep the folder name `vyomx-editing-skill`.

### Manual

Clone the repo and copy `SKILL.md` wherever your agent loads skills from:

```bash
git clone https://github.com/rahulcyber007/vyomx-editing-skill-.git
```

## Usage

Ask your agent, for example:

```text
Use the vyomx-editing-skill. Here is my transcript with timestamps.
Give me the edit plan and text map first, then render if tools allow.
One idea: tools are equal, judgment wins. CTA: comment PLAN.
```

The agent must return, in order: edit plan → text map → cut list →
caption → QC report → rendered file (only if rendering is actually
available). It must never invent proof or promise performance.

## The system in one line

**One idea. Hook in 3 seconds. Proof on screen. Three-item taste list.
One CTA. Text is the visual. Cut everything that does not serve the idea.**

## Contents of SKILL.md

1. Agent operating contract, inputs, outputs
2. Philosophy — the taste system and subtraction rule
3. Format specification and safe zones
4. Six-beat structure with 30 s / 35 s timestamp maps
5. Hook engineering and retention mechanics
6. Kinetic text, motion, clone, and screen-recording systems
7. Audio, colour, CTA, caption, and export specifications
8. Two worked examples with complete beat tables
9. Claude Code and Antigravity workflows
10. Zero-defect QC gate and anti-patterns
11. Reference study, effect catalogue, precision cutting
12. Talk-plus-screen, sound design map, privacy gate
13. Long-video-to-Reel and cross-check tolerances

## License

MIT — use it, fork it, build your own series on it. Keep the honesty
rules: no fake proof, no copied creator lines, no guaranteed results.

---

Built by [VyomX](https://vyomx.in) · Skill version 2.1.0
