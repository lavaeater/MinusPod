# Migrating the MinusPod backend to Rust

Status: rough plan, not started. Written 2026-11-26.

## Scope

What exists today:

| Part | Size | Plan |
|---|---|---|
| Backend `src/` (Python 3.12, Flask, gunicorn) | ~137k lines | Rewrite in Rust |
| Backend tests `tests/` | ~215k lines, ~930 files | Do not port 1:1; see Testing |
| Frontend `frontend/src` (React/TS) | ~104k lines | **Keep as is.** It only talks to `/api/v1`, which is specified in `openapi.yaml` (232 paths) |
| SQLite schema | 45 tables | Keep identical, so Python and Rust can run against the same file during migration |
| FFmpeg, ffprobe, yt-dlp | external binaries | Keep as subprocesses (yt-dlp has no Rust replacement) |

Biggest backend areas: `api/` 22.5k, `database/` 21.5k, `main_app/` 13.8k (incl. pipeline),
`utils/` 9k, `ad_detector/` 8.5k, `systemone/` 4.5k, plus ~47k lines of top-level modules
(`llm_client`, `config`, `ad_reviewer`, `ad_validator`, `text_pattern_matcher`, `rss_parser`,
`audio_fingerprinter`, `pattern_cleanup`, `storage`, ...).

## The big caveat: upstream velocity

This is a fork of `ttlequals0/MinusPod`, which ships about 80 commits a month (multiple releases a
day), much of it fine-tuning of detection edge cases (reviewer holds, pass-2 boundaries, cue snapping).
A Rust rewrite is a fork in the hard sense: every upstream fix after the start has to be re-implemented
by hand. Over a migration measured in months, that backlog alone is a significant job. Decide up front
whether to (a) freeze at a version and diverge for good, or (b) port only parts that rarely change
upstream (see "Cheaper alternatives").

## Approach: strangler fig, not big bang

1. Put a Rust server (axum + tokio) in front of gunicorn. Routes that have been ported are served by
   Rust; everything else is reverse-proxied to the Python app.
2. Both share the same SQLite file (WAL mode) and the same `data/` directory layout, so either side
   can serve any episode at any time.
3. Move route groups and then pipeline stages over one at a time, each behind a switch, until gunicorn
   serves nothing and can be removed from the image.

That keeps the app shippable throughout and lets the frontend, Docker setup and on-disk data stay
unchanged.

## Crate choices

| Python | Rust |
|---|---|
| Flask, flask-limiter, flask-compress, sessions/CSRF | `axum`, `tower-http` (compression, tracing), `tower_governor`, custom session/CSRF middleware (must read existing session cookies, or force one re-login at cutover) |
| sqlite3 + mixins | `rusqlite` (sync, matches the current model) or `sqlx`; schema migrations ported from `database/schema/` |
| requests/httpx | `reqwest` |
| anthropic, openai SDKs | `reqwest` + hand-written clients, or `async-openai` for OpenAI-compatible; streaming, retries, rate-limit holds, cost ledger ported from `llm_client.py`/`failover.py` |
| feedparser, defusedxml | `feed-rs` for parsing, `quick-xml` for feed output (Podcasting 2.0 tags) |
| beautifulsoup4, nh3 | `scraper`, `ammonia` |
| faster-whisper (CTranslate2) | `whisper-rs` (whisper.cpp) or `ct2rs`; or keep a small Python transcription sidecar (recommended at first) |
| onnx-asr (Parakeet) | `ort` (ONNX Runtime) + own pre/post-processing |
| pyacoustid/Chromaprint | `rusty-chromaprint` or FFI to libchromaprint; fingerprints must stay byte-compatible with stored ones |
| rapidfuzz | `rapidfuzz` crate / `strsim` |
| scikit-learn TF-IDF | small hand-written TF-IDF + cosine (only `TfidfVectorizer` is used); must match scores closely or pattern matching shifts |
| numpy | `ndarray` or plain `Vec<f32>` |
| cryptography (keys at rest, encrypted backups) | `aes-gcm`, `hkdf`, `argon2`/`pbkdf2` per existing format; **must decrypt existing data** |
| pyjwt | `jsonwebtoken` |
| redis (optional limiter storage) | `redis` crate |
| gunicorn workers + threads, background queue | single tokio process; queue and scheduler as tasks; this removes the per-worker state issues `gunicorn.conf.py` works around |

## Phases and effort

Estimates assume one experienced Rust developer, full time, working with a coding agent, with the
Python version as the executable reference. Without agent help, multiply by roughly 2 to 3.

| # | Phase | What | Estimate |
|---|---|---|---|
| 0 | Scaffolding | Cargo workspace, axum proxy in front of gunicorn, config/env parsing (`config.py` is 2.9k lines), logging, Docker build with both runtimes | 2-3 weeks |
| 1 | Data layer | All 45 tables, migrations, the ~25 mixins' queries, settings registry, crypto compatible with stored secrets | 5-7 weeks |
| 2 | Feeds and read API | RSS ingest/output, feed auth/keys, audio serving (range requests), read-only `/api/v1` routes, OpenAPI conformance | 6-8 weeks |
| 3 | Write API and ops | Remaining routes, auth/CSRF/lockout, backups, retention, notifications/webhooks, OPML, config import/export, podping, community pattern sync, System One | 6-9 weeks |
| 4 | Audio | FFmpeg cutting, MP3 stream copy, loudness, peaks, audio analysis/cues, fingerprinting | 4-6 weeks |
| 5 | Detection pipeline | Pipeline stages, LLM clients and prompts, `ad_detector`, validator, reviewer, verification pass, recut, text patterns, pattern cleanup, YouTube/SponsorBlock | 12-18 weeks |
| 6 | Transcription | Port faster-whisper/Parakeet paths into Rust, or formalize the Python sidecar | 3-6 weeks (0 if sidecar kept) |
| 7 | Parity and cutover | Shadow runs against real feeds, fix diffs, remove gunicorn from the image | 4-6 weeks |
| | **Total** | | **~42-63 weeks, i.e. about 10-15 months** |

Phase 5 is the risk: it is where most of the domain knowledge lives (hold reasons, boundary snapping,
merge rules, many of them encoding fixes for specific real episodes), it has the most tests, and it is
what upstream changes most often.

## Testing strategy

The Python tests mostly import internals, so they cannot be reused directly. Instead:

- **API parity:** run the HTTP-level integration tests (`tests/integration`) and the `smoke/` harness
  against both backends; validate responses against `openapi.yaml`.
- **Pipeline parity:** build golden fixtures from the Python version: transcript + recorded LLM
  responses + audio features in, final cut list and hold reasons out. `tests/prod_replay` is a starting
  point. The Rust pipeline must reproduce them exactly; this is the main gate for phase 5.
- **Shadow mode:** in phase 7, process the same episodes with both and diff the cut lists before
  switching each feed over.
- Port the unit tests for the trickiest pure functions (boundaries, merge, snapping) alongside the code.

## Cheaper alternatives

If the goal is lower memory/CPU or a single binary rather than "everything in Rust":

- **Rust for the hot paths only** (via PyO3 or as a sidecar): fingerprint matching, text pattern
  matching, audio feature extraction. A few weeks, no fork divergence for the rest.
- **Rust edge server only:** feed and audio serving plus auth in Rust, Python keeps the pipeline.
  About phases 0-2, roughly 3-4 months.
- **Stay in Python** and contribute performance fixes upstream.

## Recommendation

Do not start the full rewrite without a concrete reason (performance, deployment size, or wanting to
own the codebase outright) that outweighs losing upstream's fixes. If the reason is real, start with
phases 0-2 (the edge server), which deliver something useful in about a quarter and keep the option of
stopping there.
