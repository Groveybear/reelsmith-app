<p align="center">
  <img src="media/hero-banner.png" alt="ReelSmith — Local AI Story Studio" width="100%" />
</p>

<p align="center">
  <strong>Turn a single prompt into a fully illustrated, narrated story video — rendered locally on your own hardware.</strong>
</p>

<p align="center">
  <a href="#product-trailer">Trailer</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#desktop-app-tour">App Tour</a> ·
  <a href="#consistent-artwork">Artwork</a> ·
  <a href="#capabilities">Capabilities</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

**ReelSmith** is a private, local-first Windows desktop studio designed for long-form visual storytelling. Give it a one-line premise, pick your narrator, length, and art style, and it handles the entire production pipeline locally: planning chapters, locking consistent character designs, illustrating every scene, synthesizing narration on CPU, animating the final 1080p film, and packaging thumbnails alongside vertical Shorts ready for review.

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
2. **Script & Consistent Cast** — A local language model (via Ollama) plans the title, chapter outline, and fixed character look sheets. Sequels automatically carry established character, world, and plot canon forward.
3. **Scene Illustration & Visual QA** — Z-Image Turbo draws one cohesive 1344×768 panel per scene. A calibrated vision review pass checks composition, framing, and cast consistency, automatically redrawing weak panels in batches.
4. **Parallel CPU Narration** — Kokoro narrates each scene on the CPU while panels continue rendering on the GPU, saving progress after every completed scene.
5. **1080p Film & Shorts Package** — FFmpeg animates every panel with gentle pans and zooms, burns timed word-level captions, generates three thumbnail options, and builds vertical Shorts with dedicated full-bleed 9:16 hero covers and ready-to-paste upload copy.

Every stage writes its checkpoint directly to disk. If you stop a run or restart your PC, resuming picks up from the exact scene where it stopped without redoing finished work.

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

Queue multiple prompts to render sequentially overnight, tweak per-story options in place, or launch a new draft directly from locally generated story premises.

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
| **100% Local-First Engine** | Runs story planning, panel illustration, narration, and video assembly locally with Ollama, Z-Image Turbo, Kokoro TTS, and FFmpeg. |
| **Consistent Cast & Sequels** | Fixed character descriptions, anti-cloning staging rules, and canon carryover across multi-part stories. |
| **Multi-Format Release Package** | Outputs a 1920×1080 film, 3 selectable thumbnail candidates, timed captions, chapters, and standalone 62–80s vertical Shorts. |
| **Dedicated 9:16 Hero Covers** | Generates full-bleed vertical cover art with crisp curiosity hooks designed inside profile-grid safe zones. |
| **Resumable Checkpoints** | Every completed chapter, image, and narration clip is saved to disk so interrupted runs never lose progress. |
| **Low-Impact Mode** | Lets you pause or defer heavy GPU work whenever you need your graphics card back. |
| **Review-First Publishing** | Stops cleanly for human review before anything is uploaded or scheduled. |

---

## Recent Highlights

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
