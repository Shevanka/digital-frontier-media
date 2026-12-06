# AI-Assisted Production System

## Purpose

A Python CLI that turns an editorial backlog item into a bilingual production package. It supports backlog listing, RSS trend discovery, AI-assisted research and drafting, storyboard generation, carousel copy, and platform-specific publication drafts.

## Workflow

1. **Backlog:** choose an evergreen idea from `content/ideas/` or a recent trend lead.
2. **Discover:** collect recent publisher RSS and Google News RSS entries (`discover`). Discovery output is a lead list, not evidence.
3. **Produce (3-stage LLM pipeline):** `produce` checks trend snapshot freshness (warning on stderr if the latest snapshot is older than 14 days without blocking offline runs) and executes three sequential JSON-only LLM stages:
   - **Stage 1 — Research Brief:** takes the backlog idea, brand guide, fact-check policy, and fenced untrusted trend leads (`<<<UNTRUSTED_LEADS_<random>>>>`) to produce `topic`, `pillar`, `editorial_angle`, `audience_value`, and `research_brief`. Immediately after Stage 1, deterministic `enforce_source_policy()` binds source metadata to exact trend-lead URLs, strips unmatched URLs (logging a note for each), and downgrades any `VERIFIED` claim not backed solely by `primary` or `primary_or_institutional` leads. Raw RSS leads never pass beyond Stage 1.
   - **Stage 2 — Bilingual Scripts & Carousels:** receives only the sanitized canonical Stage 1 brief and brand guide to produce `languages` (`id` and `en` short-video scripts and mobile-legible carousels).
   - **Stage 3 — Storyboard & Platform Packaging:** receives only the sanitized Stage 1 brief and Stage 2 scripts to produce `storyboard`, `platform_variants` (`tiktok`, `instagram_reels`, `youtube_shorts` in both languages), `derivative_ideas`, and `production_notes`.
4. **Validate & Render:** `validate_package()` checks schema shape, enums, IDs, and platform/legibility limits (including YouTube Shorts titles <= 100 chars and carousel slide limits). `prune_package()` removes unknown keys and `render_package()` writes `package.json` and escaped Markdown drafts under `content/production/`.
5. **Review:** a human verifies every factual claim against original sources and approves the package before publication.

## Requirements

- Python 3.10 or newer.
- Internet access for RSS discovery and model API calls.
- An OpenAI-compatible API key for AI generation.
- Zero third-party runtime Python dependencies (`pyproject.toml` keeps `dependencies = []`).

## Setup

```bash
python --version
python -m venv .venv
# Windows PowerShell (native Python): .venv\Scripts\Activate.ps1
# Windows MSYS2/MinGW Python: .venv\bin\python.exe -m ...
# macOS/Linux: source .venv/bin/activate
pip install -e .
cp production_engine/config/.env.example .env
```

Set `OPENAI_API_KEY` and optionally `OPENAI_BASE_URL`, `OPENAI_MODEL`, and `OPENAI_TIMEOUT_SECONDS` (1–600) in `.env`. `OPENAI_BASE_URL` must use `https://` without credentials, query, or fragment; hosts other than `api.openai.com` require `ALLOW_CUSTOM_OPENAI_BASE_URL=1`. Never commit credentials.

## CLI

```bash
python -m production_engine.cli backlog
python -m production_engine.cli discover --days 7
python -m production_engine.cli produce --idea 01_ai-agents
python -m unittest discover -s tests -v
```

The `produce` command creates a dated folder under `content/production/`. Review `research_brief.md` and any stripped-URL or downgraded-claim notes first, then both language scripts, storyboard, and publication drafts.

## Editorial safeguards

- RSS summaries and headlines are discovery metadata, not proof, and are fenced as untrusted data only in Stage 1.
- Sources must be opened and checked directly; unmatched model URLs are stripped and reported to stderr.
- Claims are marked `VERIFIED`, `NEEDS_VERIFICATION`, or `CONTEXT_ONLY`; `VERIFIED` is deterministically restricted to primary/institutional trend leads.
- Remove or resolve claims needing verification before narration.
- Indonesian and English versions derive from the same canonical Stage 1 brief and must preserve identical factual scope and caveats.
- AI-generated drafts are never automatically published.

## Scope and limitations

The system generates text-based production assets and metadata. It does not render finished video, synthesize voice, license footage, or publish to social platforms. Those remain separate production steps with human review.

## GitHub Actions

`.github/workflows/tests.yml` runs automated unit tests (`python -m unittest discover -s tests -v`) on Python 3.11 for pushes to `main` and `feature/**` and pull requests targeting `main`. The workflow pins actions to commit SHAs, sets `permissions: contents: read`, disables credential persistence (`persist-credentials: false`), and enforces a 10-minute timeout. No scheduled discovery or model-calling workflows are enabled; any future workflow calling a model API must use environment-protected secrets and an explicit base URL.
