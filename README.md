<p align="center">
  <img src="media/hero-banner.png" alt="ReelSmith — Local AI Story Studio" width="100%" />
</p>

<p align="center">
  <strong>Turn a single prompt into a fully illustrated, narrated story video — rendered locally on your own hardware.</strong>
</p>

<p align="center">
  <a href="#product-trailer">Trailer</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#automated-scene-reviewer--refiner">Review &amp; Refine</a> ·
  <a href="#desktop-app-tour">App Tour</a> ·
  <a href="#consistent-artwork">Artwork</a> ·
  <a href="#capabilities">Capabilities</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

**ReelSmith** is a private, local-first Windows desktop studio designed for long-form visual storytelling. Give it a one-line premise, pick your narrator, length, and art style, and it handles the entire production pipeline locally: planning chapters, locking consistent character designs, **reviewing and refining every script beat, rendered scene panel, and cover through a built-in editorial and vision quality loop**, synthesizing narration on CPU, animating the final 1080p film, and packaging thumbnails alongside vertical Shorts ready for review.

No cloud subscriptions. No per-minute render bills. Everything stays on your machine until you decide to publish.

> *Note: This public repository is a product showcase containing documentation, screenshots, and media only. The ReelSmith application source code is kept private.*

---

## Product Trailer

[![Watch the ReelSmith Product Trailer](media/trailer-preview.gif)](media/trailer.mp4)

**[▶ Watch the full 1080p HD trailer with narration (`media/trailer.mp4`)](media/trailer.mp4)**

The trailer walks through the live ReelSmith desktop studio — composing a prompt, inspecting a finished story package with thumbnails and vertical Shorts, browsing the batch queue, watching a live checkpointed run, and opening the command palette — followed by an unedited excerpt from a story rendered 100% locally.

---

## How It Works

<p align="center">
  <img src="media/pipeline-how-it-works.png" alt="Five-stage local AI story pipeline" width="100%" />
</p>

1. **One-Line Prompt** — Enter a story premise inside the Stories composer and choose duration, narrator voice, speaking pace, art style (*Manhwa* or *Anime*), and optional ambient sound.
2. **Script, Continuity & Editorial Refiner** — A local language model (via Ollama) plans the title, chapter outline, and fixed character look sheets—carrying canon forward across sequels—while a rolling editorial critic checks continuity and repairs weak beats before drawing begins.
3. **Scene Illustration & Vision Refiner** — Z-Image Turbo draws one cohesive 1344×768 panel per scene. A multimodal vision reviewer scores every image 0–100 against canonical character portraits and neighboring shots, automatically redrawing defective panels across bounded multi-pass batches.
4. **Parallel CPU Narration** — Kokoro narrates each scene on the CPU while panels continue rendering on the GPU, saving progress after every completed scene.
5. **1080p Film & Shorts Package** — FFmpeg animates every panel with gentle pans and zooms, burns timed word-level captions, generates three thumbnail options, and builds vertical Shorts with dedicated full-bleed 9:16 hero covers and ready-to-paste upload copy.

Every stage writes its checkpoint directly to disk. If you stop a run or restart your PC, resuming picks up from the exact scene where it stopped without redoing finished work.

---

## Automated Scene Reviewer & Refiner

<p align="center">
  <img src="media/scene-review-refiner.png" alt="ReelSmith Automated Scene Reviewer and Refiner" width="100%" />
</p>

Most AI video tools generate once and ship whatever comes out—leaving broken hands, drifted characters, mismatched eras, or plot contradictions in the final render. ReelSmith runs a two-stage local **Review & Refine** loop before FFmpeg ever assembles the video:

- **Editorial Script & Continuity Refiner** — Maintains a rolling continuity notebook of established canon, character motives, secrets, possessions, and open payoffs across chapters and sequels. A dedicated low-temperature critic flags plot contradictions, premature knowledge, repetitive beats, and stiff read-aloud rhythm, executing surgical **Scene**, **Chapter**, or full **Arc** repairs without losing voice or target duration. It also assigns camera motion, emotional pacing (*urgent / reflective / reveal*), and phonetic pronunciations for difficult names.
- **Multimodal Vision Scene Reviewer & Panel Refiner** — Compares every drawn 1344×768 panel side-by-side against labelled canonical character portraits and neighboring shots on a 0–100 scale with a strict **70+ acceptance gate**. Scene prompts keep artwork text-free (no AI-rendered speech bubbles or gibberish signage) and reinforce era/setting grounding to avoid modern drift. Any panel with mangled anatomy, cloned or missing cast, anachronisms, stray text or watermarks, or stale framing triggers up to **5 redraw attempts**, keeping the highest-scoring image across the original and every redraw and flagging unresolved shots for inspection instead of halting the story.
- **Thumbnail & Cover Quality Gate** — Independently scores all three thumbnail candidates on **title pairing**, **emotional hook**, and **phone-size readability**, redesigning weak covers automatically before packaging.

---

## Desktop App Tour

### Stories Studio

<p align="center">
  <img src="media/screen-stories.png" alt="ReelSmith Stories Studio screen" width="100%" />
</p>

The home studio pairs a clean prompt composer with your finished story library. Pick art style, voice, length, and Shorts format up front, or browse finished stories by artwork and duration.

### Story Detail & Packaging

<p align="center">
  <img src="media/screen-story-detail.png" alt="ReelSmith Story Detail screen" width="100%" />
</p>

Open any finished story to watch the assembled 1080p video, compare and switch between three generated thumbnails, review chapters and descriptions, and copy distinct captions for vertical Shorts and full-length uploads.

### Queue & Story Ideas

<p align="center">
  <img src="media/screen-queue.png" alt="ReelSmith Queue and Story Ideas screen" width="100%" />
</p>

The unified queue ledger shows waiting count and total runtime at a glance, opens an inline **Add stories** drawer for multi-line batch prompts or multi-select saved ideas, pins live **Now making** progress when a queue run is active, and lets you reorder, edit, clear waiting items, or remove any story with one-click **Undo**.

### Live Runs & Checkpointed Logs

<p align="center">
  <img src="media/screen-runs.png" alt="ReelSmith Live Runs and Logs screen" width="100%" />
</p>

Watch every chapter, panel redraw, and narration step as it happens with severity filtering and a slim live-only status strip in the sidebar. Toggle **Low-Impact Mode** anytime to pause heavy GPU work while gaming or multitasking.

### Command Palette

<p align="center">
  <img src="media/screen-palette.png" alt="ReelSmith Command Palette modal" width="100%" />
</p>

Press `Ctrl+K` from anywhere in the desktop app to jump to a story, switch screens, start a new prompt, launch the queue, or stop an active job without lifting your hands from the keyboard.

---

## Consistent Artwork

<p align="center">
  <img src="media/sample-panels-strip.png" alt="Real locally generated ReelSmith story panels" width="100%" />
</p>

All artwork above was rendered locally on consumer hardware using ReelSmith's **Manhwa** visual preset. By repeating deduplicated character look sheets across every panel prompt—and filtering out off-frame character tags on close-ups—protagonists stay recognizable from opening hook through finale and into future sequels.

---

## Capabilities

| Capability | What It Delivers |
| --- | --- |
| **Automated Scene Reviewer & Refiner** | Two-stage local QA loop combining an editorial continuity/rewrite critic with a 70/100 multimodal vision reviewer that redraws defective panels and covers across bounded passes. |
| **100% Local-First Engine** | Runs story planning, panel illustration, narration, and video assembly locally with Ollama, Z-Image Turbo, Kokoro TTS, and FFmpeg. |
| **Consistent Cast & Sequels** | Fixed character descriptions, anti-cloning staging rules, and canon carryover across multi-part stories. |
| **Multi-Format Release Package** | Outputs a 1920×1080 film, 3 selectable thumbnail candidates, timed captions, chapters, and standalone 62–80s vertical Shorts. |
| **Dedicated 9:16 Hero Covers** | Generates full-bleed vertical cover art with crisp curiosity hooks designed inside profile-grid safe zones. |
| **Resumable Checkpoints** | Every completed chapter, image, and narration clip is saved to disk so interrupted runs never lose progress. |
| **Low-Impact Mode** | Lets you pause or defer heavy GPU work whenever you need your graphics card back. |
| **Review-First Publishing** | Stops cleanly for human review before anything is uploaded or scheduled. |

---

## Recent Highlights

- **v0.27.0** — Unified story queue ledger with live active progress, inline batch prompts and saved ideas drawer, reorder/edit/remove with Undo, and cleaner editorial quote grounding.
- **v0.26.0** — Text-free story panels (no stray AI speech bubbles) and up to 5 keep-best redraw attempts during visual review so stories finish cleanly.
- **v0.25.0** — Slim live-only sidebar run strip that opens straight into Runs, distinct platform copy buttons for Shorts, and clean 3:4 cover fitting.
- **v0.23.0** — Dedicated full-bleed 9:16 hero covers with unique curiosity hooks for standalone Shorts.
- **v0.22.0** — Default 62–80 second standalone Shorts formatted for both YouTube Shorts and long-form vertical platforms.
- **v0.21.0** — Dedicated Runs activity view with per-job logs, multi-select severity filters, and multi-pass redraw batching.
- **v0.20.0** — Sequel canon carryover, cleaner panel staging, and calibrated vision review.

See the full curated release history in [CHANGELOG.md](CHANGELOG.md).

---

## About This Repository

- **Purpose:** Showcase ReelSmith's local AI story generation workflow, desktop studio design, and sample output.
- **Source Code:** Private — no application code is published in this repository.
- **License:** All rights reserved. See [LICENSE](LICENSE).
