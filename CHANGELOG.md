# Changelog

Curated release highlights for ReelSmith's **local AI story generation** workflow and desktop studio.

---

## v0.27.0 — December 23, 2026

**Unified story queue ledger and reliable editorial critique quote grounding**

- **Feature (Stories):** Replaced the stacked queue cards with a unified story queue ledger featuring live active-story progress, waiting count and runtime totals, an inline **Add stories** drawer for multi-line batch prompts or saved ideas, one-click reorder/edit/remove with **Undo**, and **Clear waiting** confirmation.
- **Polish (Stories):** Measured real text overflow before showing the `Full prompt` toggle so two-line premises stay clean at desktop width, and refined tooltip accessibility for enabled and disabled queue controls.
- **Fix (Editorial review):** Normalized critique quotes with Unicode NFC and whole-word matching so omitted inner dialogue quotes and leading scene numbers no longer trigger false quality holds; rejected bare scene prefixes and invalid ellipses.

---

## v0.26.0 — December 23, 2026

**Text-free story panels and 5-redraw keep-best visual review**

- **Feature (Visual review):** Allowed up to 5 redraw attempts per panel, kept the highest-scoring image across the original and every redraw, logged unresolved panels to `work/flagged-panels.txt`, and continued rendering instead of halting the story.
- **Fix (Stories):** Stopped injecting AI-rendered speech bubbles into scene prompts, stripped legacy speech-bubble clauses on redraw, and reinforced fantasy and historical setting grounding to avoid modern drift.

---

## v0.25.0 — December 23, 2026

**Live-only sidebar run strip, cleaner Shorts copy controls, and fitted covers**

- **Polish (Sidebar):** Replaced the persistent Last run card with a slim live-only run strip during active jobs that opens directly into Runs without shifting the sidebar footer.
- **Polish (Stories):** Deduplicated identical vertical-part captions and introduced distinct icons and labels for per-platform titles and captions.
- **Fix (Packaging):** Fitted 3:4 and 9:16 cover images cleanly across vertical publishing surfaces.

---

## v0.23.0 — December 23, 2026

**Dedicated full-bleed hero 9:16 covers for standalone Shorts**

- **Feature (Stories):** Generated dedicated full-bleed 9:16 key-art, unique 2–4 word curiosity hooks, and hero typography for every standalone Short cover inside profile-grid safe zones.
- **Fix (Stories):** Preserved compatibility with pre-upgrade standalone Shorts by deriving clean title-hook covers when legacy metadata is absent.

---

## v0.22.0 — December 22, 2026

**One-minute standalone Shorts**

- **Feature (Stories):** Defaulted newly generated standalone Shorts to 62–80 seconds (8–10 story beats) so every vertical clip qualifies for long-form vertical platforms as well as YouTube Shorts.
- **Fix (Stories):** Maintained full recovery compatibility for earlier 30–45 second Shorts and widened speed-scaled word targets.

---

## v0.21.0 — December 22, 2026

**Runs activity view, cleaner close-ups, and multi-pass redraw batching**

- **Feature (Desktop):** Added the Runs activity page with a per-job log drawer and multi-select severity filters.
- **Fix (Stories):** Skipped face portraits on hand, palm, and object close-ups while preserving garment cues, and stripped off-frame traits from panel prompts.
- **Fix (Stories):** Committed passing redraws per batch across bounded multi-pass visual review instead of discarding whole batches on resume.

---

## v0.20.0 — December 22, 2026

**Sequel canon carryover, cleaner panel staging, and calibrated vision review**

- **Feature (Stories):** Carried established character, world, and plot canon forward automatically across sequel stories.
- **Fix (Stories):** Prevented cast cloning in panel prompts by removing conflicting screen-axis staging, deduplicating character look sheets, and calibrating panel and cover vision review.
- **Fix (Stories):** Hardened image server recovery, PNG integrity validation, chapter/cast validation, and queue recovery.

---

## v0.19.0 — December 22, 2026

**More reliable standalone Shorts and shared cast cleanup**

- **Fix (Stories):** Moved standalone Short reviews onto a dedicated low-temperature critic with a calibrated 1–5 score gate and separate schema retries.
- **Fix (Stories):** Scaled Short word targets to narration speed with exact word-count delta reporting and expanded retries.
- **Fix (Stories):** Unified cast normalization across editorial repair and Shorts generation.

---

## v0.18.0 — December 22, 2026

**In-app Changelog and calmer editorial critique**

- **Feature (Desktop):** Added an offline bundled Changelog timeline accessible from the sidebar footer or `Ctrl+K`.
- **Fix (Stories):** Tuned editorial quality checks on a dedicated low-temperature critic and filtered unnamed background roles from script rewrites.

---

## v0.17.0 — December 21, 2026

**Configurable Shorts counts and resilient script recovery**

- **Feature (Stories):** Added choice of 1 to 5 standalone Shorts per story.
- **Feature (Stories):** Preserved epithet titles during casting and refreshed character name lists.
- **Fix (Stories):** Split oversized script revisions and hardened resume from completed scenes.

---

## v0.16.0 — December 21, 2026

**Directed story arcs and visual panel direction**

- **Feature (Stories):** Added directed story arcs, narration pacing, and mobile-friendly thumbnails.
- **Feature (Stories):** Added script repair, guided visual panel direction, and review-first approval before publishing.

---

## v0.15.0 — December 19, 2026

**Standalone Shorts for new and existing stories**

- **Feature (Stories):** Added standalone Short generation for both new stories and completed library stories.

---

## v0.12.0 — December 14, 2026

**Premise-driven thumbnails**

- **Feature (Stories):** Designed thumbnail candidates directly around each story's premise with guaranteed readable hooks.

---

## v0.11.0 — December 14, 2026

**Shared vertical series packaging**

- **Feature (Stories):** Unified numbered vertical parts for clean multi-platform distribution alongside the main 1080p film.
