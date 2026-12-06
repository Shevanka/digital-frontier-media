# Content Package Data Model

Each generated package is written to `content/production/<YYYYMMDD-HHMMSS>-<idea_stem>/` with a machine-readable `package.json` and human-readable Markdown drafts (`research_brief.md`, `scripts/{id,en}.md`, `storyboard.md`, `publication/{id,en}-{tiktok,instagram_reels,youtube_shorts}.md`, `source_backlog_idea.md`, and `README.md`).

## Canonical `package.json` fields

Required top-level keys (populated across the 3-stage pipeline and pruned to the allowlist before writing):

- `topic`: short topic name (Stage 1).
- `research_brief`: canonical `thesis`, `claims`, `sources`, `open_questions`, and `editorial_disclaimer` (Stage 1, sanitized by `enforce_source_policy()`).
- `languages`: `id` and `en` adaptations, each containing `short_video` (`title`, `hook`, `narration`, `cta`) and `carousel` (`slides`: array of `{headline, body, visual_direction}`) (Stage 2).
- `storyboard`: ordered vertical scenes with `start`, `scene`, `visual`, and `overlay` (Stage 3).
- `platform_variants`: `id` and `en` metadata for `tiktok`, `instagram_reels`, and `youtube_shorts`, each with `title`, `caption`, and `hashtags` (Stage 3).

Optional top-level keys (preserved when present):

- `pillar`, `editorial_angle`, `audience_value` (Stage 1).
- `derivative_ideas`, `production_notes` (Stage 3).

Unknown top-level keys, extra languages, and unknown platform keys are stripped by `prune_package()` before writing `package.json` or rendering files.

## Validation limits

Enforced deterministically by `validate_package()` in `production_engine/engine.py`:

- **Top-level text:** `topic` <= 200 chars; `pillar`, `editorial_angle`, `audience_value` <= 500 chars; `derivative_ideas` <= 20 items (<= 500 chars each); `production_notes` string <= 2000 chars or array <= 20 items (<= 500 chars each).
- **Research brief:** `thesis` and `editorial_disclaimer` <= 1000 chars; `open_questions` <= 20 items (<= 500 chars each); up to 30 `sources` and 30 `claims` with unique IDs (`^[A-Za-z0-9_.-]{1,64}$`); `claim` and `caveat` <= 1000 chars; source `title` <= 300, `url` <= 2048, `publisher` <= 200, `published_at`/`source_type`/`source_trust` <= 64, `what_it_supports` <= 500.
- **Short video (`languages.{id,en}.short_video`):** `narration` required (<= 3000 chars); `title` <= 200 chars; `hook` and `cta` <= 300 chars.
- **Carousel (`languages.{id,en}.carousel.slides`):** 5–12 slides (target 5–8); mobile legibility limits per slide: `headline` <= 100 chars, `body` <= 350 chars and <= 50 words, `visual_direction` <= 500 chars.
- **Storyboard:** 1–30 scenes; `start` <= 64 chars, `scene` and `visual` <= 500 chars, `overlay` <= 150 chars.
- **Platform variants (`platform_variants.{id,en}.{tiktok,instagram_reels,youtube_shorts}`):** `caption` required (<= 2200 chars); `tiktok` and `instagram_reels` `title` <= 200 chars; **`youtube_shorts` `title` required and <= 100 chars**; up to 30 `hashtags` matching `^#?\w{1,100}$`.

## Claim status

- `VERIFIED`: backed solely by `primary` or `primary_or_institutional` trend leads during generation, and verified against original sources by a human editor before publication.
- `NEEDS_VERIFICATION`: default status; not ready for narration or publication until independently verified or removed.
- `CONTEXT_ONLY`: useful background or interpretation, not a standalone factual claim.

## Invariants

Both language versions must derive from the same policy-enforced Stage 1 research brief. Localization may adapt hooks, phrasing, and examples, but must not broaden claims, remove caveats, or invent evidence or URLs. Every generated package remains a `DRAFT` until human editorial approval is explicitly recorded.
