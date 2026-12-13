---
type: reference
title: FliVideo — ecosystem map
description: "The one central map of the FliVideo suite: every app, what it does, its lifecycle bucket, which pipeline stage it owns, and where its own docs live. Points to per-app docs; never copies them."
created: 2026-09-23
timestamp: 2026-11-24
status: active
---

# FliVideo — ecosystem map

**Purpose**: One place that says which FliVideo apps exist, which are live, which pipeline stage each
owns, and where each app's own docs are. It points; it does not copy.

**For Agents**:
- Start here before working across more than one Fli app.
- Per-app detail lives in each app's `docs/` (see *Per-app docs*). Trust the code over any doc.
- Decisions and open problems live in the brain, not here:
  `/Users/davidcruwys/dev/ad/brains/video-as-code/open-problems-register.md`.
- This folder is **not a monorepo**. Each app is its own git repo; this root repo tracks only
  `.claude/`, `docs/`, `packages/` and this file (see `.gitignore`).

---

## The pipeline — four stages

| Stage | Owner | State |
|---|---|---|
| 1. Pre-production (scripting) | **Story Pilot** (a FliStudio extension: writes and keeps the script) → **Teletubby** (the teleprompter that displays it). Also Story Flyover and Storyboard, which show the story as pictures and shots | active. The script-writing *skills* (Showrunner → Story Editor → Scribe → Voice Coach, in `~/dev/ad/appydave-plugins/appydave/skills/`) and the agent **Sally** (`~/dev/agents/sally`) still do the thinking that Story Pilot stores |
| 2. Recording | **FliHub** (Ecamm takes) + **FliCast** (screen/webcam capture) + B-roll Pilot (the b-roll catalogue) | active |
| 3. Editing | **FliCut** (the cut) → **FliEdit** (brings everything together) → **Overlay Pilot** (on-brand text overlays on the finished video) | FliCut active · FliEdit early (v1) · Overlay Pilot active |
| 4. Launch and publish | **FliStudio**'s own **Launch** screen (titles, thumbnails, description, chapters, social posts, Start the launch team) and **Publish** screen (readiness check, YouTube upload) | active in FliStudio. **FliYLO** as a separate app is still not built: its spec and skills exist (`~/dev/ad/brains/brand-dave/app-requirements/app-02-youtube-launch-optimizer.md`, `~/dev/ad/appydave-plugins/ylo/skills/`) and FliStudio's Launch has taken the job over |

**Story Pilot writes; Teletubby displays.** They are two tools for two different problems. Story Pilot writes the
narration and sends the chosen script to Teletubby itself (`story.script.send`); Teletubby is the teleprompter: it shows
a script and does not write or edit one. "Scribe" as a future writing app is superseded by Story Pilot.

**FliStudio** sits over all four stages: brand → project → open the right app. Its project page shows six boxes (Script, Record, Edit, Overlay, Launch, Publish): the four stages above, with Overlay and Publish split out of editing and launch.

**FliTools** sits under all of them as a headless service (transcription first). The apps send audio and get a transcript back.

**Domain fact:** recordings in `hub/recordings/` are signed-off FINAL takes. Several takes in one chapter are **sequential parts that all go together**, not alternatives. That is why Start a cut includes all of them, in order.

## The hierarchy

Everything FliStudio shows hangs off one chain: **brand → project → video**. Settings, words and resources follow the same
chain with one level above it (**global**, then brand, then project; the lower level wins:
`docs/shared-data-levels.md`). Each level has its own screen in FliStudio and its own tools.

```mermaid
flowchart TD
  G["Global<br/>words, resources, settings everyone shares"]
  B["Brand<br/>FliStudio brand picker and Projects list · YouTube view<br/>brand settings, brand words, brand B-roll catalogue and guides"]
  P["Project<br/>FliStudio project page: the six stage boxes<br/>FliHub · FliCast · FliCut · FliEdit · Teletubby · FliTools (headless)<br/>Story Pilot · B-roll Pilot · Story Flyover · Storyboard · Overlay Pilot · Playable Timeline"]
  V["Video<br/>videos/NN-name/: the cut, the edit, overlay renders, the final<br/>FliCut and FliEdit documents · Overlay Pilot candidates · Launch and Publish for that video"]
  G --> B --> P --> V
```

- **Brand.** FliStudio's brand picker and the brand's project list; the brand's YouTube view. A brand's settings,
  words, B-roll taxonomy and Story Pilot guides live in `-` folders at the brand root.
- **Project.** `/b/<brand>/p/<folder>`: FliStudio's project page, with a box per stage. Every app is opened *at* the
  project. Story Pilot keeps one story per project.
- **Video.** A folder under the project's `videos/`. FliCut and FliEdit write their documents for it, Overlay Pilot adds
  candidates to it, and Launch and Publish work on one video at a time.
- **Check this against the code before relying on it:** the levels come from FliStudio's routes (`client/src/App.tsx`,
  `client/src/route.ts`) and project page (`client/src/screens/ProjectHome.tsx`); the live app was not driven for this map.

## The flow

How work passes from tool to tool, script to publish. **A solid line is confirmed in code** (the file and line are
listed under the diagram). **A dashed line is not confirmed**, and says so.

```mermaid
flowchart LR
  SP["Story Pilot<br/>writes the script"] -->|"story.script.send"| TT["Teletubby<br/>teleprompter"]
  TT -. "you read it while recording (a person, not data)" .-> EC["Ecamm<br/>records the take"]
  EC -->|"watch folder"| FH["FliHub<br/>takes, transcripts"]
  FH -->|"broll.register"| BP["B-roll Pilot<br/>catalogue"]
  FH -->|"Start a cut"| FC["FliCut<br/>the cut"]
  CA["FliCast<br/>screen capture"] -->|"Start a cut"| FC
  FC -->|"name-cut.mp4"| FE["FliEdit<br/>composes the edit"]
  FC -->|"export in videos/"| OP["Overlay Pilot<br/>text overlays"]
  FE -->|"export in videos/"| OP
  OP -->|"indirect: overlay render becomes the final"| LP["FliStudio Launch and Publish"]
  FE -->|"indirect: the final export"| LP
  FC -->|"indirect: the final export"| LP
```

Every arrow above is solid because each one is confirmed; the only non-data link is the dotted one (a person reads the
script, nothing is sent). No edge is left as "unconfirmed": the three the deck could not trace were traced for this map.
**Three of the solid lines are indirect** (labelled so): Launch and Publish never read an overlay render or an edit by
name. They read "the final", which fli-core's publish rules pick (a newer overlay render, else FliEdit's export, else
FliCut's). FliEdit also finds FliCut's `-cut.mp4` by the file-name rule, not by reading FliCut's document.

**Evidence for each hand-off** (paths are relative to each app's repo, on its `main`, checked 24 Nov 2026):

| Hand-off | Confirmed by |
|---|---|
| Story Pilot → Teletubby | `flistudio/modules/storypilot/server/index.ts:2422` (`story.script.send`) and `:2461` (`host.app('teletubby')`, then each handover call) |
| Ecamm → FliHub | `flihub/server/src/config/configManager.ts:33` (default watch folder `~/Movies/Ecamm Live/`) and `flihub/server/src/WatcherManager.ts:47` (`chokidar.watch`) |
| FliHub → B-roll Pilot | `flihub/server/src/utils/brollRegister.ts:105` (`method: 'broll.register'`); `flihub/server/src/index.ts:376` (the route) |
| FliHub, FliCast → FliCut | `flistudio/server/src/launch/edit-start.ts:18-21` (`edit.start`: FliStudio picks the files and hands FliCut the list; FliCut writes its own edit) |
| **FliCut → FliEdit** (`-cut.mp4`) | FliCut writes it: `flicut/src/main/edit-location.ts:99` (`videoFileName({ kind: 'cut' })`, under `videos/<name>/`). FliEdit finds it by the suite's file-name rule, not by reading FliCut's document: `fliedit/src/main/media/resolver.ts:91-106` (`listAssets` over `videos/<name>/`, kind and owner from fli-core's `parseVideoFile` / `wholeVideoOwner`), stated in `fliedit/docs/SYSTEM.md:28-29` |
| FliCut / FliEdit → Overlay Pilot | `flistudio/modules/overlay-pilot/server/sources.ts:70` ("videos/: one source per video folder: its newest whole export that is not itself an overlay or a part") |
| **Overlay Pilot → Launch and Publish** | Overlay Pilot places each render into `videos/<video>/` as kind `overlay` (`overlay-pilot/server/run.ts:599-604`, `export.place`). fli-core makes a newer overlay render the final (`fli-core/src/publish.ts:340-342`, rule R8). Launch's `publishCheck` reads that final (`flistudio/server/src/capabilities/launch.ts:2531, 2543`, `finalOf`), and Publish uses the same rule. Note: the overlay reaches Launch only through "the final", not as a file Launch reads by name |
| **FliEdit / FliCut → Launch and Publish** | Same path: `finalOf` (`flistudio/server/src/capabilities/best-transcript.ts:98`) picks FliEdit's export, else FliCut's, as the final. Launch's chapters and its launch-team transcript come from it (`launch.ts:2543`; `launch-team.ts:337` → `find-transcript.ts:96`) |

**What these checks did not establish.** They read code and file names; nothing was run, and the app was not driven. A
solid line means the code makes the hand-off possible and names the file it uses, not that a given project has gone
through it. FliCast's own hand-off into the edit is only via Start a cut (listed above); FliCast's output file
(`videos/<name>/<name>-cast.mp4`) was not traced into Overlay Pilot or Launch.

---

## The apps — four buckets

### Active

| App | What it does | Path |
|---|---|---|
| FliStudio | project home: brand → project → opens the right app | `/Users/davidcruwys/dev/ad/flivideo/flistudio` |
| FliHub | recordings hub: Ecamm takes, naming, transcripts | `/Users/davidcruwys/dev/ad/flivideo/flihub` |
| FliCast | screen and webcam capture | `/Users/davidcruwys/dev/ad/flivideo/flicast` |
| FliCut | editing: cuts a video from recordings and footage. The way in is FliStudio's **Start a cut**; a project with no cuts leads there | `/Users/davidcruwys/dev/ad/flivideo/flicut` |
| FliEdit | editing, after FliCut: composes cuts, overlays and captions into the final video. v1 (16/16 ACs, 2026-09-24); early. Gaps: `fliedit/docs/gap-ledger.md` | `/Users/davidcruwys/dev/ad/flivideo/fliedit` |
| Teletubby | teleprompter: shows a script as you read it. It does not write or edit one: Story Pilot writes | `~/dev/ad/flivideo/teletubby` |
| fli-core | shared library `@flivideo/core`: project layout, zones, naming contracts | `/Users/davidcruwys/dev/ad/flivideo/fli-core` |
| FliTools | headless service (launchd `com.appydave.flitools`, :7161) and the suite's one transcriber. Pass 1: Groq, with mlx-whisper as the fallback. Pass 2 (edit-grade, async): CrisperWhisper locally, or ElevenLabs if switched. Memory rules: one job at a time, a memory check first, unload when idle. Design: `docs/briefs/transcription-as-a-service.md` | `/Users/davidcruwys/dev/ad/flivideo/flitools` |

### Pilots — FliStudio extensions

Each pilot is an extension inside FliStudio (`flistudio/modules/`), opened from its project page under **Extensions**.

| Pilot | What it does | Path |
|---|---|---|
| Overlay Pilot | on-brand text overlays for finished talking-head videos | `/Users/davidcruwys/dev/ad/flivideo/flistudio/modules/overlay-pilot` |
| Story Pilot | writes and keeps the script: the story's settings, ordered sources, any number of scripts with versions, audio takes. An agent does the writing; Story Pilot sends the chosen script to Teletubby | `~/dev/ad/flivideo/flistudio/modules/storypilot` |
| B-roll Pilot | a catalogue of visual material, each item described on arrival | `~/dev/ad/flivideo/flistudio/modules/broll-pilot` |
| Story Flyover · Storyboard · Playable Timeline | Story Flyover: six pictures of one video's story route. Storyboard: a board for one video, with its lines, the shots under each line and a status on every shot (Script stage). Playable Timeline: a recorded run turned into a presentation you can play (Edit stage) | `~/dev/ad/flivideo/flistudio/modules/flyover` · `storyboard` · `show-pilot` |

Watch Pilot is separate: a standalone library of great videos and why they're great, shaped like a FliStudio extension (`/Users/davidcruwys/dev/ad/flivideo/watch-pilot`).

### Dormant — will be revived

| App | Why it is kept | Path |
|---|---|---|
| Storyline | content planning; its own GitHub org (`appydave-storyline`). "Kind of dead, but it's not — we've got to do something with it" (David, 2026-09-23) | `/Users/davidcruwys/dev/ad/flivideo/storyline-app` |
| FliLaunch | YouTube launch packaging; folds into FliYLO | `/Users/davidcruwys/dev/ad/flivideo/flilaunch` |
| FliStack | the catalogue of creator tools (agents, skills, plugins, apps), as schema, data and scripts. No app UI | `/Users/davidcruwys/dev/ad/flivideo/flistack` |

### Deprecated (ruled 2026-09-23) — kept on disk, not worked on

| App | Note | Path |
|---|---|---|
| FliBrief | built for the external video-editing company: Editor Briefs for an outside editor. Also held the original Dec-2025 vision. Useful parts harvested into `docs/prior-art-fli-brief.md` | `/Users/davidcruwys/dev/ad/flivideo/fli-brief` |
| FliGen | video generation; no real work since Feb 2026 | `/Users/davidcruwys/dev/ad/flivideo/fligen` |
| FliVoice | ElevenLabs voice agent; no git repo of its own | `/Users/davidcruwys/dev/ad/flivideo/flivoice` |
| flihub-disk-observability | not an app: empty folders (`client/…`), no files | `/Users/davidcruwys/dev/ad/flivideo/flihub-disk-observability` |
| `@flivideo/config` | shared lint config; superseded by fli-core | `/Users/davidcruwys/dev/ad/flivideo/packages/@flivideo/config` |

**Outside the pipeline:** FliDeck (`/Users/davidcruwys/dev/ad/flivideo/flideck`) is a general viewer
for folder-based HTML artefacts. Kept, but it is not a video-pipeline app.

### Missing — to build

| App | Job | Notes |
|---|---|---|
| FliYLO | a separate YouTube launch optimiser app | not built as an app. Its job now lives in FliStudio's Launch and Publish screens; whether a separate app is still wanted is unruled |
| Content Intelligence | graph-based search across published content | its own app, or part of FliStudio — unruled |
| Affiliate Management, Insight Explorer | brand-management tools | likely part of FliStudio |

---

## Research & direction

- **Ecosystem research (2026-11-03, B686/B687)**: where FliVideo sits among the four umbrellas, what each app and
  pilot does today, 19 outside tools rated absorb / add / replace / none, a *possible* target architecture, 9 planned
  experiments, and **21 decisions waiting for David**. Nothing in it is decided until its row in the approval register
  changes.
  - Start here: `/Users/davidcruwys/dev/ad/flivideo/docs/ecosystem-research/00-index.md`
  - Decisions: `/Users/davidcruwys/dev/ad/flivideo/docs/ecosystem-research/06-approval-register.md`
  - Map (published copy; the `.md` files are the source): https://claude.ai/artifact/FikDp9d9cn3MzQmo3zpqq6
  - Tracked in `docs/backlog.md` → *Ecosystem research: 21 decisions*.

---

## Per-app docs

Every active app is documented by one method, in three steps:
`/Users/davidcruwys/dev/ad/flivideo/docs/agent-comprehension-docs.md`.

- `docs/schema-mirror.md` + `.json` — data shapes, generated from code, with a drift check
- `docs/SYSTEM.md` — how it works and why (for people)
- `docs/AGENT-NOTES.md` — pitfalls and conventions (for agents; loaded through the app's `CLAUDE.md`)
- `README.md` — the front door

Coverage changes as runs land, so it is not recorded here. The 2026-09-23 refresh of every active app
is tracked in `docs/briefs/doc-skills-blind-review.md`; to see the real state, look in the app's
`docs/`. FliTools has `docs/architecture.md` and a checkpoint, but no SYSTEM/AGENT-NOTES yet. Check a mirror with:
`python3 /Users/davidcruwys/dev/ad/appydave-plugins/dev-team/skills/schema-mirror/scripts/verify_mirror.py <repo>/docs/schema-mirror.json`

---

## Machines

- **M2 (M2 Pro, 32 GB)**: code changes run here by default (ruling 2026-11-03). It is also the transcription worker for pass-2 jobs.
- **M4 Mini**: code changes run here only when the work is already in progress here. It hosts FliStudio and the video projects, and is the transcription server.
- **Roamy**: editing and using the apps; no code changes. It is synced after every merged fix (pull, install, restart, health check). It never runs pass 2.

## Running the apps

- **`my-app`** (`/Users/davidcruwys/dev/ad/apps/app-registry/bin/my-app`) is the **process door**: `my-app status|start|show|stop|restart|logs <app>`. It reads the `control` blocks in `~/.config/appydave/apps.json`.
- **FliStudio** is the **project door**: it opens an app AT a brand and project (`app.launch`, `edit.start`, `ui.open`).
- Each app's own `scripts/app.sh` sits under both. FliTools is launchd only.
- **Identity:** every desktop app has an AppyDave icon and its real Dock name. Picks and recipe: `/Users/davidcruwys/dev/ad/brains/brand-dave/app-icons/icon-system.md`. FliCast and FliEdit launchers are signed with a stable per-Mac certificate, so macOS permission grants survive launcher rebuilds. AppyCtrl's dev Dock label stays "Electron", by design upstream.

## Shared data — global / brand / project

Words (`fli.words.json`), video resources (`fli.resources.json`) and brand settings (`fli.brand.json`) follow one
pattern: the same file at global / brand / project, read through fli-core, lower level wins. Where each lives, who
reads and writes it, the merge rules, and the one locked write path for words:
`/Users/davidcruwys/dev/ad/flivideo/docs/shared-data-levels.md`.

## Temporary folders in a project

- **`-trash/`** — the one temporary area. A leading `-` marks a folder as "not content"; fli-core
  never reads a `-` folder as a video. Rule (David, 2026-09-23): trash is allowed only if it is
  **always visible** (count + size) and can be **emptied at any time**, in FliHub **and** FliStudio.
- **`recording-shadows/`** — retired (FR-83, deprecated 2026-09-04). No code creates or reads it. Not a
  first-class folder; remove it from any project that still has one.

---

## History

- **Original vision (Dec 2025)** — four stages, FliHub as the Stage-2 foundation, FliBrief for Stage 3,
  Gling as the external editor. Harvested: `docs/prior-art-fli-brief.md`.
- **Feb 2026 tech-stack docs** in `docs/archive/feb-2026-tech-stack/` (`flivideo-standard-architecture-v1.0.md`,
  `architecture-alignment-report.md`, `four-apps-progress-review-2026-02-14.md`,
  `replication-briefs-for-remaining-apps.md`) — superseded; they describe the first four apps' shared
  template, not today's suite.
- **Sept 2026** — the new suite: FliStudio, fli-core, FliCast, FliCut, Teletubby around FliHub.
  Cross-app plans: `docs/briefs/`.
- **2026-10-03** — FliCut is entered through Start a cut, and screens say "cut" (FliEdit owns "edit"). FliStudio gained Settings → Transcription (paused pending the transcription-as-a-service design). FliTools went two-pass. Real app icons and Dock names landed. ImageDrip (not FliVideo) retired in favour of the ThumbDrip skill.
