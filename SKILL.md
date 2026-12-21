---
name: vyomx-editing-skill
description: Edit and plan short-form vertical videos with the VyomX system — dark studio, direct-to-camera, engineered kinetic text, proof cutaways, one idea, one CTA. Use for agency Reels, founder videos, expert talking-head edits, kinetic-text edits, reference-video study, effect-catalogue planning, talk-plus-screen edits, long-video-to-Reel cuts, edit plans, shot lists, and AI-assisted video editing in Claude Code or Antigravity.
version: 2.1.0
license: MIT
---

# VyomX Editing Skill

> **Tools are shared. Taste is not.**
> Anyone can download the same editor, template, and AI. The advantage is
> judgment: **which line, which shot, when to stop.**

This skill turns an AI coding agent into a disciplined short-form editor.
It does not chase effects. It engineers attention: one idea, proved on
screen, in under 40 seconds, with text and cuts locked to speech.

---

## 0. How an AI Agent Must Use This Skill

### 0.1 Operating contract

1. **Read the whole brief before editing.** Identify: audience, one idea,
   proof available, speaker, language, brand accent colour, CTA, deadline.
2. **Never invent proof.** No fake numbers, fake screenshots, fake reviews,
   fake results, or borrowed creator lines. If proof is missing, mark it
   `PROOF NEEDED` and design the beat around what actually exists.
3. **One video = one idea = one CTA.** If the brief contains two ideas,
   split it into two videos and say so.
4. **Plan before rendering.** Always output the edit plan (Section 15)
   before generating or cutting anything, unless the user explicitly says
   "just render it."
5. **Verify before declaring done.** Run the QC gate (Section 16).
   A render that was not checked frame-by-frame and listened to end-to-end
   is not finished.
6. **Be honest about capability.** If you cannot watch the source video,
   work from transcript + timestamps + screenshots and state that limit.
   Never claim you "watched" footage you only received as text.
7. **No performance guarantees.** This system improves clarity and
   retention mechanics. It never guarantees views, skip rate, or sales.

### 0.2 Required inputs (ask only for what is missing)

| Input | Why it matters | Default if absent |
|---|---|---|
| Raw video / transcript with timestamps | Cut and text sync | Ask for it; do not guess dialogue |
| One idea in one sentence | Every decision serves it | Derive it, then confirm in one line |
| Audience | Hook language and proof type | General viewer, plain language |
| Proof assets (screenshots, numbers, footage) | Proof beat | `PROOF NEEDED` placeholders |
| Brand accent colour + logo | Text, end card | Accent `#E1062C`, text-only end card |
| CTA (comment keyword / DM / link) | Final beat | Comment keyword, one word |
| Language | On-screen text must match speech | Language of the audio |

### 0.3 Required outputs

Every job produces, in this order:

1. **Edit plan** — beat table with timestamps (Section 15.1)
2. **Text map** — every on-screen text block, exact words, in/out time
3. **Cut list** — every cut point with reason
4. **Caption** — using the formula in Section 12
5. **QC report** — pass/fail per gate (Section 16)
6. **Rendered file** — only if rendering tools are actually available

---

## 1. Philosophy — The Taste System

### 1.1 The three decisions

Every second of the edit answers three questions:

1. **Which line?** The spoken line must earn its place. If removing it
   does not weaken the idea, remove it.
2. **Which shot?** The visual must prove, contrast, or intensify the line.
   Decoration is deleted.
3. **When to stop?** The edit ends the moment the idea lands and the CTA
   is spoken. Padding kills retention.

### 1.2 Subtraction rule

> If an element can be removed without weakening the idea, it must be
> removed. An edit is finished not when nothing more can be added, but
> when nothing more can be taken away.

Apply this to: words, cuts, text blocks, effects, music, B-roll, logos.

### 1.3 Text is the visual

In this style, kinetic text is not a caption layer. It **is** the motion
design. The speaker provides trust; the text provides rhythm, emphasis,
and silent-viewing comprehension. Therefore:

- No karaoke subtitles running under the kinetic text. One text system only.
- Every text block must be readable muted, at arm's length, on a phone.
- If the text merely repeats filler words ("um", "so basically"), it fails.

### 1.4 Proof over claims

A claim without on-screen evidence is an opinion. Every strong claim gets
one of: a screen recording, a number, a before/after, a document, or a
physical demonstration. No proof available → soften the claim to match
what can be shown.

---

## 2. Format Specification

| Parameter | Specification |
|---|---|
| Aspect ratio | 9:16 vertical |
| Resolution | 1080 × 1920 px |
| Frame rate | 30 fps constant (match source if 25 fps; never mix) |
| Target duration | 28–38 s |
| Hard maximum | 45 s, only with written justification in the plan |
| Speaker | One person, direct to camera, eye-level lens |
| Framing | Head and shoulders; eyes on upper-third line (y ≈ 640 px) |
| Background | Dark, near-black, single accent wash; one chair/prop max |
| Lighting | Soft key on face, accent rim/back light, no blown highlights |
| Wardrobe | Solid colour contrasting background; no fine stripes/checks (moiré) |
| Safe zones | See Section 2.1 |

### 2.1 Safe zones (1080 × 1920 canvas)

Platform UI covers the edges. Keep all essential content inside:

- **Left / right:** 72 px margins (x from 72 to 1008)
- **Top:** nothing essential above y = 220 px (profile/UI overlay)
- **Bottom:** nothing essential below y = 1500 px (caption, CTA buttons)
- **Text band:** y from 288 px to 1440 px (15%–75% of height)
- **Face zone:** keep kinetic text clear of eyes and mouth

### 2.2 Composition rules

- Speaker centred horizontally, or offset to one side only when a proof
  asset occupies the other side.
- Headroom above the head is reserved for the hook text. Do not crop it away.
- One accent colour per series. Changing accent per video destroys recall.
- Background props: maximum one. A busy set competes with the text.

---

## 3. Beat Structure — The Six Beats

Every video follows six beats. Two timing maps are provided; pick one
based on script length and never stretch a beat to fill time.

### 3.1 Standard map — 35 seconds

| # | Beat | Time | Job |
|---|---|---|---|
| 1 | HOOK | 0.0–3.0 s | Contrarian claim or open loop; stop the scroll |
| 2 | PROOF | 3.0–10.0 s | Show evidence; cutaway every 2–3 s |
| 3 | TURN | 10.0–18.0 s | Reframe: "but here is what actually matters" |
| 4 | TASTE | 18.0–26.0 s | Three-part list; each item pops separately |
| 5 | CTA | 26.0–32.0 s | One action, spoken and shown |
| 6 | END CARD | 32.0–35.0 s | Logo, contact, website; static and clean |

### 3.2 Compact map — 30 seconds

| # | Beat | Time |
|---|---|---|
| 1 | HOOK | 0.0–2.5 s |
| 2 | PROOF | 2.5–8.0 s |
| 3 | TURN | 8.0–15.0 s |
| 4 | TASTE | 15.0–22.0 s |
| 5 | CTA | 22.0–27.0 s |
| 6 | END CARD | 27.0–30.0 s |

### 3.3 Beat rules

- **Hook is complete by 3.0 s.** The viewer must know the claim or the
  open question before any logo, greeting, or context.
- **No greetings.** Never open with "Hi guys", "Welcome back", or the
  speaker's name. The hook is the introduction.
- **Proof before explanation.** Show first, explain second.
- **The Turn contains a silence beat:** 0.3 s of near-silence immediately
  before the reframe line. Silence is an edit tool.
- **Taste list = exactly three items.** Two feels thin, four is forgotten.
  Each item gets its own pop and its own micro-pause.
- **CTA is one action.** Comment keyword **or** DM **or** link. Never two.
- **End card is static.** No animation longer than a 6-frame fade-in.
  Hold it long enough to read: minimum 2.0 s.

---

## 4. Hook Engineering

### 4.1 Hook laws

1. First frame already contains motion or text. Never a static blank frame.
2. First spoken word lands within 0.4 s.
3. The claim is specific: a number, a named enemy, a cost, or a deadline.
4. The hook opens a loop the video actually closes. Clickbait that the
   video does not pay off destroys trust and completion.
5. Hook text on screen ≠ full transcript. Show the sharpest 3–7 words.

### 4.2 Hook formulas (write original lines; never copy a creator verbatim)

| Formula | Pattern | Original example |
|---|---|---|
| Contrarian claim | "Everything you know about X is backwards." | "Your best Reel is the one you almost deleted." |
| Cost of delay | "You are losing X every week you wait." | "Every silent week costs you the clients watching today." |
| Named enemy | "X is not your problem. Y is." | "The algorithm is not your problem. Your first 3 seconds are." |
| Number + tension | "N things, only one matters." | "Five tools, one decision decides the result." |
| Confession | "I wasted N months doing X." | "I edited 200 Reels before I learned to cut the first line." |
| Direct challenge | "Stop doing X. Do this instead." | "Stop adding effects. Start removing lines." |
| Open loop | "Nobody tells you what happens after X." | "Nobody shows you the edit after the viral post." |

### 4.3 Hook test (must pass all four)

- [ ] Understandable muted, from text alone?
- [ ] Specific enough that a competitor could not say it unchanged?
- [ ] Paid off inside this video?
- [ ] Complete within 3.0 s?

Any "no" → rewrite the hook before touching the timeline.

---

## 5. Retention Science — Mechanics, Not Myths

Retention is engineered with pacing and information design. These are
mechanics to apply and then measure on the user's own analytics; they are
not guarantees and no universal percentage is promised.

### 5.1 The pacing rules

- **Cut every 2–3 s.** Never hold a static shot longer than 4.0 s.
- **New information every beat.** Each beat must add a fact, proof, or
  reframe. Repetition is a cut candidate.
- **Pattern interrupt at the Turn** (around 10 s): change shot scale,
  visual type (face → screen → clone), or sound (silence beat).
- **Open loops, closed on time.** Raise a question in the Hook, answer it
  in the Taste beat. Never leave the main loop open past the CTA.
- **End on the strongest line, then CTA.** Never end on a summary that
  repeats the Hook word for word.

### 5.2 What kills retention (delete on sight)

- Greetings, throat-clearing, "in this video we will…"
- Logo animation before the hook
- Explaining what the viewer can already see
- B-roll that illustrates nothing
- Music louder than the voice (see Section 9)
- Text blocks longer than 5 words (see Section 6)
- A second idea sneaking into the Taste beat

### 5.3 Measure, then adjust

After publishing, judge by the account's own data: skip rate in the first
3 s, average watch time against duration, shares and saves relative to
likes. Change **one variable per video** (hook, pacing, or CTA) so the
cause of any change is knowable.

---

## 6. Kinetic Text Engineering

### 6.1 Typography

| Parameter | Specification |
|---|---|
| Typeface | Bold geometric/grotesque sans-serif, one family per series |
| Weight | 700–900 (Bold to Black) |
| Size, hook | 92–120 px at 1080 px width |
| Size, body beats | 72–96 px |
| Size, minimum anywhere | 56 px |
| Line height | 1.05–1.15 |
| Letter spacing | 0 to +1% (never condensed tracking on uppercase) |
| Case | Sentence case default; UPPERCASE only for the key word |
| Colour | White `#FFFFFF` default; key word in accent colour |
| Shadow | Soft drop shadow, 0 px x / 4 px y / 16 px blur, 45% black |
| Alignment | Centre, or left aligned to the 72 px margin — pick one per series |

### 6.2 Block rules

- **Maximum 5 words per block.** Split longer lines into sequential blocks.
- **Maximum 2 lines per block.**
- **One accent word per block.** Two accent words = no accent.
- Numbers are digits, not words: "90 days", not "ninety days".
- Never place text over eyes or mouth. Move the block, not the face.
- Text language matches spoken language. Mixed-language speech keeps the
  key term in the language the audience searches in.

### 6.3 Animation (30 fps timeline)

| Move | Specification |
|---|---|
| Word pop-in | Scale 90% → 100% over 4 frames, ease-out `cubic-bezier(0.2, 0.8, 0.2, 1)` |
| Block entrance | Opacity 0 → 100% over 3 frames, simultaneous with first word pop |
| Sync | Each word pops on its spoken onset, tolerance ±2 frames |
| Hold | Block stays until next block or 0.4 s after line ends, whichever is sooner |
| Exit | Hard cut with the next block; no fade-out longer than 3 frames |
| Emphasis pulse | Key word scales 100% → 106% → 100% over 6 frames, once only |

### 6.4 Sync workflow for AI agents

1. Transcribe with word-level timestamps.
2. Group words into blocks of ≤5 following natural speech phrases.
3. Assign each block in/out from first/last word timestamps.
4. Mark exactly one accent word per block — the noun or number that
   carries the meaning.
5. Export the text map (Section 15.2) and check every block against
   Sections 6.1–6.3 before rendering.

---

## 7. Motion and Cutting

### 7.1 Cut rules

- **Hard cuts only.** No whip pans, glitch, spin, or template transitions.
  The text pop covers the cut; that is the transition system.
- Cut on a breath, a blink, or a stressed word — never mid-word.
- Remove every pause longer than 0.5 s except the deliberate Turn silence.
- Jump cuts on the same framing are allowed when shot scale changes
  (wide → close) or text block changes simultaneously.

### 7.2 Camera moves (applied in edit or in camera, not both)

| Move | Specification | Use |
|---|---|---|
| Push-in | Scale 100% → 108% across the Hook | Intensity |
| Punch-in | Instant scale to 115% on the Turn line | Reframe impact |
| Slow drift | Scale 100% → 103% across Proof | Prevents static feel |
| Static | No move | Taste list; let text carry motion |

- Never combine push-in with a text emphasis pulse in the same second.
- Digital zoom beyond 125% on 1080p source is forbidden (softness).

### 7.3 Shot scale plan

Alternate scales so no two consecutive beats share framing:
Hook = medium close-up, Proof = cutaway/screen, Turn = close-up,
Taste = medium, CTA = medium close-up, End card = graphic.

---

## 8. Clone Effect and Screen Recordings

### 8.1 Clone effect (one person, multiple roles)

Use to visualise roles or inner debate: writer / director / operator,
founder / editor / client, past self / present self.

1. Lock camera on tripod; record each role in a separate pass with
   identical lighting and background.
2. Mark floor positions so clones never overlap faces.
3. Composite with a clean vertical mask; feather edge 2–4 px.
4. Each clone speaks only its own line; others stay still or react subtly.
5. Maximum 3 clones. Beyond 3, the frame becomes a crowd, not an idea.
6. Label each role with one word of kinetic text as it first speaks.

### 8.2 Screen recordings

- Record at device native resolution; crop to the relevant region.
  A full phone screen shrunk into frame is unreadable — zoom to the
  exact button, number, or line being discussed.
- Present full-frame or in a rounded-corner card (radius 24 px) with a
  subtle 1 px border; slight tilt (≤2°) optional, never spinning.
- Cursor/finger movement must land on the discussed element within 0.5 s
  of the spoken reference.
- **Privacy gate:** blur or crop names, emails, phone numbers, account
  IDs, notifications, and any client data not cleared for publication.
- Speed up idle loading; never fake a result screen.

---

## 9. Audio Engineering

| Parameter | Specification |
|---|---|
| Voice | Close-mic, dry, intelligible above everything |
| Integrated loudness | −14 LUFS (platform-normalised target) |
| True peak | ≤ −1 dBTP |
| Music level | At least 18 dB below voice; typically −28 dBFS bed |
| Music choice | Original/licensed bed only; voice is the brand, no trend-chasing |
| Silence beat | 0.3 s before the Turn line |
| Room tone | Consistent across cuts; no audible noise-floor jumps |
| SFX | Optional single pop/whoosh under text entrance, −24 dBFS max; never on every word |

### Audio workflow

1. Clean: remove hum, clicks, and mouth noise; gentle de-ess.
2. Level: compress lightly (2:1–3:1), then normalise to −14 LUFS.
3. Duck music under speech automatically or by hand; check on phone speaker.
4. Final listen on phone speaker at 50% volume: every word must survive.

---

## 10. Colour

| Role | Value |
|---|---|
| Background | Near-black `#0A0A0C` to `#141416` |
| Default accent | Red `#E1062C` (replace with brand accent, then keep it fixed) |
| Text | White `#FFFFFF` |
| Secondary text | `#C9C9CE` |
| Skin | Natural; protect skin tones before stylising anything else |

Rules:

- High contrast, deep blacks, no lifted/faded "film" wash in this style.
- Accent wash on background matches the text accent colour exactly.
- White balance locked across all passes (critical for clone work).
- Check the export on a phone in daylight; if text needs squinting, it fails.

---

## 11. CTA Engineering

- **One CTA, one word where possible:** "Comment PLAN", "DM STUDIO".
- Spoken, shown as kinetic text, and repeated in the caption first line.
- Promise exactly what will be delivered. If automation is not live,
  say replies are manual — never promise an instant DM that does not exist.
- CTA sits after the value (Taste beat), never before the proof.
- End card repeats the CTA in small text under the logo.

---

## 12. Caption Formula

```text
Line 1: Hook restated as a question or sharp claim (searchable keywords here)
Line 2–3: Explanation in plain language, maximum two lines
Line 4: |• One-line truth •|
Contact block: email · website · handle
Hashtags: 3–5, specific to the niche, never a hashtag dump
```

Rules: caption language matches audience language; bilingual captions put
the primary audience language first. No fake urgency, no invented results,
no competitor names.

---

## 13. Export Specification

| Parameter | Specification |
|---|---|
| Container | MP4 |
| Video codec | H.264, High profile |
| Resolution / fps | 1080 × 1920, 30 fps constant |
| Video bitrate | 12–16 Mbps VBR, 2-pass where available |
| Audio codec | AAC, 48 kHz, 192–320 kbps stereo |
| Colour space | Rec. 709 |
| Filename | `YYYY-MM-DD_topic-slug_v1.mp4` |
| Cover frame | Hook text fully visible, face clear, no platform UI zones used |

Export once at full quality; let the platform recompress. Never upload a
screen recording of the edit as the master.

---

## 14. Worked Examples

### 14.1 Example A — Agency founder video (35 s map)

Idea: *Tools are equal; judgment is the difference.*
CTA: Comment `PLAN`.

| Time | Beat | Spoken line | On-screen text | Visual |
|---|---|---|---|---|
| 0.0–3.0 | Hook | "Your competitor uses the same AI you do." | SAME AI. SAME TOOLS. | Medium close-up, push-in |
| 3.0–10.0 | Proof | "Same editor, same templates, same trends page." | SAME EVERYTHING | Screen recordings, 3 cutaways |
| 10.0–18.0 | Turn | *(0.3 s silence)* "So why does one video look expensive?" | WHY? | Punch-in close-up |
| 18.0–26.0 | Taste | "Which line. Which shot. When to stop." | WHICH LINE / WHICH SHOT / WHEN TO STOP | Clone ×3, role labels |
| 26.0–32.0 | CTA | "Comment PLAN and I will send the framework." | COMMENT PLAN | Medium close-up |
| 32.0–35.0 | End card | — | Logo · email · website | Static card |

### 14.2 Example B — Expert educator video (30 s map)

Idea: *Parents do not need more time; they need one daily ritual.*
CTA: Comment `RITUAL`.

| Time | Beat | Spoken line | On-screen text | Visual |
|---|---|---|---|---|
| 0.0–2.5 | Hook | "Five minutes beats one guilty hour." | 5 MINUTES > 1 HOUR | Medium close-up, push-in |
| 2.5–8.0 | Proof | "Watch: copy the sound, wait, let the baby answer." | COPY. WAIT. ANSWER. | Demonstration cutaway |
| 8.0–15.0 | Turn | *(0.3 s silence)* "The magic is not the toy. It is the turn-taking." | NOT THE TOY | Close-up punch-in |
| 15.0–22.0 | Taste | "Same time. Same game. Every day." | SAME TIME / SAME GAME / EVERY DAY | Medium, text pops |
| 22.0–27.0 | CTA | "Comment RITUAL for the 7-day plan." | COMMENT RITUAL | Medium close-up |
| 27.0–30.0 | End card | — | Logo · handle | Static card |

Both examples: one idea, proof shown, three-item Taste list, one CTA,
no greeting, no second idea, hook complete inside 3 s.

---

## 15. Agent Workflows — Claude Code and Antigravity

### 15.1 Edit plan format (always output first)

```markdown
## Edit Plan — <topic> — <30s|35s> map
Idea: <one sentence>
Audience: <who> · Language: <lang> · Accent: <#hex> · CTA: <one action>

| Time | Beat | Spoken line | On-screen text | Visual | Audio note |
|---|---|---|---|---|---|
| 0.0–3.0 | Hook | ... | ... | ... | ... |
```

### 15.2 Text map format

```markdown
| # | In | Out | Block (≤5 words) | Accent word | Size px |
|---|---|---|---|---|---|
| 1 | 0.00 | 1.20 | SAME AI. | AI | 110 |
```

### 15.3 Claude Code instructions

- Install this skill at `.claude/skills/vyomx-editing-skill/SKILL.md`
  (project) or `~/.claude/skills/vyomx-editing-skill/SKILL.md` (personal).
- Invoke explicitly ("use the vyomx-editing-skill") or let the description
  trigger it for Reels/editing requests.
- For rendering, drive the tools actually present in the environment
  (for example FFmpeg for cuts/text burn-in, Remotion for programmatic
  kinetic text). Check tool availability before promising a render.
- Keep project files ordered: `raw/`, `assets/`, `plan/`, `export/`.
  The edit plan and text map live in `plan/` and are versioned with the video.
- After rendering, extract frames at each beat boundary and inspect them
  against Sections 2.1 and 6 before reporting success.

### 15.4 Antigravity instructions

- Install this skill at `.agent/skills/vyomx-editing-skill/SKILL.md`
  (workspace) or the agent's global skills folder for all workspaces.
  If your Antigravity version uses a different skills path, follow its
  current documentation and keep the folder name `vyomx-editing-skill`.
- Give the agent the transcript/assets plus this skill, and require the
  Section 15.1 plan as the first artefact for review before any render.
- Use its browser/preview tooling to inspect exported frames and the
  caption, not as a substitute for listening to the audio.
- Same rule as everywhere: verify, then report. Screenshots of the plan
  are not proof the video is correct.

### 15.5 Rendering honesty rules (both agents)

1. If no renderer is available, deliver plan + text map + caption and say
   rendering was not performed. Never fabricate an output file.
2. If source media is missing, deliver the plan with `PROOF NEEDED` /
   `FOOTAGE NEEDED` markers instead of inventing assets.
3. Report exactly what was checked: frames inspected, audio listened to,
   loudness measured — or state what could not be checked.

---

## 16. QC Gate — Zero-Defect Checklist

The edit ships only when **every** box passes. One failure = fix and re-check.

### Idea and structure
- [ ] One idea, stated in one sentence in the plan
- [ ] Six beats present, timing map followed
- [ ] Hook complete ≤3.0 s, passes the four-part hook test (4.3)
- [ ] No greeting, no logo before hook
- [ ] Taste list has exactly three items
- [ ] Exactly one CTA, spoken + shown + in caption

### Text
- [ ] Every block ≤5 words, ≤2 lines, one accent word
- [ ] Font sizes within Section 6.1; nothing below 56 px
- [ ] Word pops synced to speech within ±2 frames
- [ ] No text over eyes/mouth; all text inside safe zones
- [ ] Spelling checked in the spoken language; numbers as digits

### Picture
- [ ] Cut at least every 3 s; no static shot >4.0 s
- [ ] Hard cuts only; no template transitions
- [ ] Clone masks clean, no overlapping faces, labels present
- [ ] Screen recordings zoomed, readable, privacy gate passed
- [ ] Colour consistent; accent matches series; skin natural

### Sound
- [ ] −14 LUFS integrated, true peak ≤ −1 dBTP
- [ ] Music ≥18 dB below voice; words clear on phone speaker
- [ ] 0.3 s silence beat before the Turn
- [ ] No noise-floor jumps across cuts

### Export and honesty
- [ ] Export matches Section 13; filename convention followed
- [ ] Cover frame chosen from hook with text visible
- [ ] Caption follows Section 12; 3–5 hashtags
- [ ] No invented proof, numbers, reviews, or borrowed lines
- [ ] QC report states what was actually checked

---

## 17. Anti-Patterns — Never Do

1. Template transitions, visible CapCut presets, glitch/whip effects
2. Two ideas or two CTAs in one video
3. Karaoke subtitles under kinetic text
4. Decorative B-roll with no proof value
5. Trending-audio chasing instead of a voice-led brand
6. Logo watermark throughout (end card only)
7. Greetings, channel intros, "in this video we will…"
8. Fake screenshots, fake numbers, fake testimonials
9. Copying another creator's hook, script, or signature lines verbatim
10. Promising views, skip rates, sales, or instant DM automation that
    does not exist
11. Text blocks over 5 words, or two accent words in one block
12. Music competing with the voice
13. Digital zoom beyond 125% on 1080p source
14. Publishing without the Section 16 QC gate

---

## 18. Reference Study System — Measure, Don't Guess

When the user gives a reference video, do not copy its script, music,
footage, or signature lines. Study its *mechanics* and rebuild them with
original words and owned/licensed assets.

### 18.1 Breakdown pass

Create a breakdown table before designing anything:

| Field | Record |
|---|---|
| Shot / layer | Start, end, duration, hard cut or soft change |
| Picture | Speaker, screen, card, chart, photo, document, map |
| Text | Exact on-screen words, position, size, in/out time |
| Motion | What moves, first moving frame, peak frame, settle frame |
| Colour | Dominant colours as hex values at the settled frame |
| Sound | Hit time, kind (whoosh/click/impact/stroke), level vs voice |
| Speech | Spoken word each graphic is anchored to |
| Purpose | Hook, proof, turn, list, CTA, or decoration (delete decoration) |

- **Cut-based video:** detect shots, save one keyframe per shot, and build
  contact sheets (about 30 frames per sheet) for fast visual review.
- **One-take talking-head video:** shots will not reveal the edit. Sample
  the frame every 0.1 s and list each overlay layer with appearance time,
  disappearance time, position, and text. That layer list *is* the
  breakdown.
- Separate spoken captions from designed graphics; they obey different
  rules and must never be counted as the same layer.
- Verify soft changes (dissolve, flash, slide, zoom-blur) on frames; a
  slow camera move can be misread as a transition.

### 18.2 Pace fingerprint

Save these numbers for every reference; they recreate the *feel* on a new
topic better than any single effect:

- Shots per minute and median shot length
- Count of shots under 1 s and over 6 s
- Hook length in seconds
- How often the speaker's face returns
- Where music changes, stops, or ducks
- Average gap between visual events (cut, pop, card, ring, count)

### 18.3 Measuring one effect

For each effect worth rebuilding, measure — never eyeball:

1. **Frames:** extract every frame of the range; frame *k* sits at
   `start + (k-1)/fps`.
2. **Motion:** first moving frame, peak frame, settle frame, moving area.
   Fit easing from object position per frame: fast-in/slow-out, linear,
   or overshoot.
3. **Colour:** sample hex values at the settled frame, not mid-fade.
4. **Text:** OCR each line with its bounding box; convert boxes to
   fractions of frame width/height so they scale to any canvas.
5. **Sound:** list hit times and loudness; match each hit to the picture
   event at that instant.

Record which values were measured by a tool and which were judged from
stills. Never present a judged value as a measured one.

### 18.4 Several references at once

1. Note in one line what the user likes in each reference
   ("hook of A, screens of B, end card of C"). Ask once if unstated.
2. Study each reference separately; check every effect against its own
   source, never against a blend.
3. Reuse an existing catalogue effect (Section 19) before inventing a
   duplicate; add the new reference as another example of it.
4. If references share a look, define one theme: layers, colours, fonts,
   layout, motion, sound. One theme per finished look.
5. Keep reference clips short (the effect only, roughly 2–8 s, low
   resolution). Never store a whole reference video in a shared skill.

---

## 19. Effect Catalogue System — Name It, Then Reuse It

A named catalogue turns one-off edits into a reusable system. Every
effect the agent builds or studies gets one entry.

### 19.1 Entry schema

```yaml
id: E069                # sequential, never reused
slug: ring-on-the-number
name: "Ring on the number"   # plain words: what it looks like
aliases: [highlight ring, proof ring]
category: proof
summary: "One line: what happens on screen"
use_for: "When this effect earns its place"
themes: [dark-studio]
tags: [screen, number, proof]
status: draft | measured | built | checked | final
timing:
  length_s: 2.4
  beats: [{at: 0.00, what: "card lands"}, {at: 0.42, what: "ring draws"}]
look: {colours: ["#E1062C"], font: "bold sans", layout: "top third"}
sound: [{at: 0.42, kind: stroke, gain_db_vs_voice: -16}]
params: {ring_width_px: 6, draw_frames: 14}
steps: ["build steps an agent can repeat"]
references: [{source: "user reference", range: "0:12-0:15"}]
```

Rules:

- **Plain names only.** "Head rising over card", not "Parallax 3". A name
  must describe what a viewer sees.
- **Search before creating.** If the catalogue already has the effect,
  reuse the name and add the new example.
- **Status is earned.** `final` requires the cross-check in Section 23
  *and* the owner's approval after watching. Never self-promote.
- **Parameters, not baked copies.** Store sizes, colours, and timings as
  editable params so the same effect fits new footage and topics.

### 19.2 Effect families (starter taxonomy)

| Family | Effects to catalogue |
|---|---|
| Hook | punch-in title, two numbers compared, prompt-becomes-product, comment-turns-into-DM, wall of names with counter, big red number, twist word |
| Proof | ring on the number, count-up number, fact-check card, quote card, creator profile card, video card with counter, before/after with arrow |
| Document / news | newspaper marker, one line marked in a post, many articles one phrase, report table walk-down, news card with chip, layered story scenes, map state-by-state |
| Data | bars with bracket, columns that fill, height bars, effort curve, line-chart push, stock line chart, two cubes one sinks |
| Structure | chapter card, chapter card with giant number, three-step roadmap, numbered glass cards, numbered teaser tiles, lit glass rows |
| Screen / product | screen window with rings, prompt card with emptying bar, app logo chips, red step label, pause-and-show-steps, connector plug, e-book mock-up, link card |
| Speaker | cut to full face, speaker card beside screen, face grid pop-in, head rising over card, split graphic-top/face-below |
| Motion accents | punch-in zoom, camera shake, flash cut, whip-pan into ending (use sparingly; Section 17 still bans template transitions) |
| Text | typed word captions, typed keyword chips, pain pile that collapses |
| Ending | comment-keyword end card, coupon card fade-to-black, phone DM chat |

### 19.3 Applying an effect by name

When the user names an effect: load its entry, place it anchored to the
spoken word in `timing.beats`, render only that segment first as a
preview, cross-check it (Section 23), then compose the full video.
If the user's own editor is the destination, deliver an editable
template with params exposed — never a flattened clip they cannot adjust.

---

## 20. Precision Cutting and Talk-Plus-Screen

### 20.1 Word clock

- Transcribe with word-level timestamps; word times are the clock of the
  whole edit. Anchor every cut, graphic, ring, and sound to a word, not
  to a typed frame number.
- Transcription word times can drift 0.2–0.6 s. Confirm cut points on
  silences in the loudness envelope, not on word times alone.
- For Hinglish, transcribe in Hindi mode for words; use English mode
  only for rough cut timing.
- After cutting, re-transcribe the cut and use the new times for all
  graphics and sounds.

### 20.2 Cut hygiene (frame-exact)

- **Re-encode; never stream-copy.** Stream copy snaps to keyframes and
  drifts. Round segment lengths to whole frames; total drift must stay
  under one frame.
- **Audio fades:** 10–20 ms fade at every cut edge, or every join clicks.
- **Padding:** start a take about 0.06 s before the first word; end about
  0.12 s after the last word. Clipped word endings are the most common
  defect.
- **Pauses:** compress pauses over 0.3 s toward 0.2 s, unless the pause
  is the deliberate beat before a turn or punchline.
- **Room tone:** lay a few seconds of the same room's silence under gaps
  so the background does not switch on and off.
- **Hide jump cuts** by alternating framing on the cut (zoom 1.0 / 1.2 /
  1.32) or covering the join with a graphic.
- **J/L cuts:** let the next shot's sound start under the current picture
  (J) or current sound carry over the next picture (L), offset by a few
  frames.
- **Lip sync:** cut voice on exactly the frames each picture piece keeps.
  Rounding audio and video separately accumulates visible drift.

### 20.3 Retakes, stumbles, fillers

Cut in this order: retakes (keep last good take) → stumbles and repeated
starts → long pauses → tangents the segment does not need.

- Detect repeated 1–5 word phrases within about 7 s; lists
  ("events bhi, discord bhi") are not stumbles.
- A transcribed word longer than 0.8 s often hides untranscribed speech;
  re-transcribe that window before cutting.
- Cut fillers from the end of the previous word to the start of the next,
  with the same padding rules.
- Never cut: a word ending, a breath that starts a strong line, or a
  deliberate beat.

### 20.4 Talk over screen recording

1. OCR the screen recording once into a searchable index (about one read
   per second).
2. For each spoken sentence, find the recording second that shows it.
3. Build speed-ramp keys `[(edit second, recording second), ...]` so each
   screen moment lands on its word. Keys may jump back as an instant cut.
   Never display a "2x" badge.
4. **Never show an action before it is spoken** — no click, new chat, or
   result appearing ahead of its word.
5. Show the whole flow even if a step is unspoken; freeze the speaker
   (still frame + silence) and walk the steps when needed.
6. No blank screens: use process screens — tool calls, scrolling output,
   downloads — as living B-roll.
7. Keep the whole screen in a window shaped like the recording; zoom at
   most 1.3×, only where the speaker points, only then.
8. Rings track the named UI element and vanish the moment it leaves.
   Labels sit beside the window, never over the UI, 1–2 lines, no icons.
9. Prompt cards must be readable, with a bar that empties over 3–4 s so
   viewers know how long to read.
10. Keep hands and head in frame; nothing draws over the face; no bottom
    subtitles unless essential.
11. Work in chunks of 3–9 finished minutes; get each chunk approved
    before building the next.

---

## 21. Sound Design Map

One clean sound per picture event. Repeats get quieter. A sound lasts
while its picture moves. Sparse beats busy.

| Picture event | Sound | Placement |
|---|---|---|
| Object travels across frame | Whoosh, as long as the move | Loudest in first third |
| Text or card arrives | Small whoosh, or click/shutter on landing | Starts just before arrival |
| Card, logo, number appears | Shutter or click | On the appearance frame |
| Several items in a row | Same click, quieter each time | One per item |
| Number counts up | Soft ticks, one per step, or none | Locked to steps |
| Line, ring, highlight draws | Stroke | Ends when the drawing ends |
| Paper or page lands | Paper | On contact |
| Big reveal / punchline cut | Impact or boom | After a beat of silence |
| Flash frame | Flash + low impact | On the flash |

Engineering rules:

- Align the sound's **hit** (first loud moment) to the event, not the
  file's first sample; leading silence makes effects land late. Risers
  and swells are the exception: align their start.
- Effects sit 10–20 dB below voice; no effect peak louder than voice.
- Music bed about 18 dB under voice while speech plays; it may rise in
  gaps. Change music on structure (chapter, turn), dead-stop it on a
  punchline, and let it carry over cuts — steady music is why hard cuts
  feel smooth.
- Final mix: −14 LUFS integrated (profile may set −14.5), true peak
  ≤ −1 dBTP, two-pass loudness normalisation with true-peak limiting.
- **Music rights first.** Never use a reference's track or any song
  without rights; platforms mute, block, or demonetise. Record the
  track source and licence in the project. Safe sources: owner's paid
  licence, YouTube Audio Library (check credit terms), Pixabay Music
  (check track page), CC0/CC-BY libraries with credit, or the platform's
  own picker when posting inside that platform.
- An agent that cannot hear must report "measured, not heard": LUFS,
  true peak, hit times vs picture events. The owner judges taste.

---

## 22. Privacy and Rights Gate

Run before any screen recording enters the edit, and again on the final
render. A phone number visible for a few frames is a failed edit.

### 22.1 What to hide

- Email addresses and phone numbers wherever they appear: settings,
  checkout previews, profile pages, notifications.
- Personal chat titles in AI-app sidebars — blur only that line, never
  the whole sidebar.
- Never show at all (skip those seconds instead of blurring): buyer
  names/emails, bank/card/KYC/ID pages, private DMs, other people's
  private data, revenue the owner did not earn.

### 22.2 Tracked blur workflow

1. Keep the private-strings list only in the owner's local settings —
   never inside a shared skill, repo, or template.
2. Sample frames every 0.1 s (0.05 s for fast scrolling), OCR each frame,
   find every private string plus any email or 10+ digit number pattern.
3. Blur only the matching line segment, tracked as the page scrolls.
4. Sidebar chat titles: blur a measured zone (x, y, w, h as frame
   fractions) only in frames where sidebar markers appear; keep menu
   words sharp. Measure the sidebar's real width first — titles running
   past the zone leak letters.
5. Text OCR cannot read (tiny, stylised): add a fixed blur box manually.
6. Blur the recording **before** editing, then re-check the finished
   video every 0.2 s. Any readable private text = do not send.
7. If no OCR is available, step through contact sheets of every screen
   section by eye and state plainly that the check was by-eye.

### 22.3 Reference material hygiene

- Reference clips stored for study stay short, blurred at full quality
  first, then reduced (about 540p, no audio). Posters come from the
  blurred copy, never the original.
- Private media — the owner's videos, photos, and music — never enters a
  public repo or shared skill. Only text, code, schemas, and original
  documentation are shareable.

---

## 23. Long-Video-to-Reel and Cross-Check

### 23.1 Cutting a Reel from a long video (40–75 s shape)

1. **Opening (first 3–4 s) creates context:** the viewer must know what
   this Reel is about and what they get — a result, product, or
   automation. Build a new opening per Reel; never repeat the last
   Reel's pattern. A giant word behind the speaker is not context.
2. **One story:** merge clips into a connected arc; strip long-video
   connectors at piece starts ("aur in fact", "to", "lekin", "so now").
3. **Proof:** real screenshots with a ring on the number, count-ups.
4. **Screens stay 16:9** inside the Reel; crop only sides needing no
   attention. The click lands on the spoken word "click".
5. **Layout:** graphic or screen on top, face card below (zoom about
   1.25×, room around the person, no head pop-out). Captions keyed to
   words, one short chunk at a time.
6. **End card (last ~4 s):** big plain comment keyword, "full video"
   line, the long video's 16:9 thumbnail. The DM reward holds a real
   resource (prompt, guide, coupon) plus the full-video link — not only
   the link.

### 23.2 Cross-check tolerances (ours vs reference)

Align clips by motion first, then measure. Pass criteria:

| Check | Pass when |
|---|---|
| Length | Within ±1 frame |
| Motion timing | Every reference motion hit matched within ±1 frame |
| Position and size | Moving area edges within ~6 px at 1080p |
| Colour | Main colours within ΔE 5 (under 2 is invisible) |
| Text | Same words, only where words must match by design |
| Sound hits | Every hit within ±1 frame |

- "Not measurable" (no motion, no sound, whole frame moving, original
  words by design) is not a pass — inspect stills at effect start,
  middle, and end instead.
- Graphics over different footage: measure only the overlay region
  (x, y, w, h fractions). Opaque cards measure cleanly; see-through
  layers mix in the footage, so judge those from still crops and record
  which checks are red because of footage, not the effect.
- Timing off by 2–3 frames: re-check easing and start times against
  measured motion on both clips. Colour off on dark backgrounds: sample
  single points; compression inflates ΔE.
- Keep old versions; each fix becomes a new version, never an overwrite.
- **Final = every measurable check passes AND the owner watched the
  comparison and approved.** If the owner accepts a measured difference,
  record their words with the acceptance.

### 23.3 Whole-video verification

- [ ] Cut drift under one frame; no clicks at joins
- [ ] Loudness at target, true peak ≤ −1 dBTP
- [ ] Stills at every effect's start, middle, end inspected
- [ ] Privacy check passed on the final render (Section 22)
- [ ] First 3 seconds: context clear at phone size, hands/head in frame
- [ ] End card keyword readable at phone size
- [ ] Every effect's catalogue status listed; non-final items named
- [ ] Report states measured vs by-eye vs not checked — honestly


---

## 24. The One-Line Summary

**One idea. Hook in 3 seconds. Proof on screen. Three-item taste list.
One CTA. Text is the visual. Cut everything that does not serve the idea.**

Which line. Which shot. When to stop.
