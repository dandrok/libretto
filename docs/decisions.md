# Alignment — before the first line of code

Working name: **libretto** (free on crates.io; `quire`, `sotto`, `tome`, `folio` are taken).
Rename is one `sed` if you prefer `aloud` (also free) — everything else stays.

## 1. Language and toolchain

- Rust, edition 2024, `rust-version = "1.99"` (what is installed), single binary
- MSRV is a promise: CI has an `msrv` job that builds on the pinned version
- No `unsafe`: `#![forbid(unsafe_code)]` in `main.rs`
- Dependencies: clap (derive), serde, serde_json, toml, directories, ureq (blocking + rustls),
  zip, blake3, anyhow, thiserror. ten dependencies, no frameworks
- Rejected on purpose: `confy` (no atomic write, no lock, stale), `rodio`/`symphonia`
  (decoding in-process is more code and worse device handling than mpv), any async runtime
  (nothing here is concurrent enough to pay for tokio)

## 2. Scope of v1

Reads EPUB v2/v3 and text-layer PDFs aloud from a local library, remembers the position,
works offline after first play.

- `libretto add <path>` — index an EPUB
- `libretto ls` — library with progress
- `libretto read <id|prefix>` — play from the stored position
- `libretto follow <id|prefix>` — the same, with the sentence on screen and the word underlined
- `libretto rm <id>`
- `libretto refresh <id|prefix>` — re-index a book whose file changed, keeping the position
- `libretto doctor` — mpv present? endpoint reachable? cache size?
- bare `libretto` — resume the last book
- Flags: `--voice --speed --endpoint --model --player --prefetch --chapter --skip --rewind --sentences --for --quiet --width --sync-offset`

Not: MOBI/AZW3, m4b export, sync, accounts, telemetry, any engine that is not
OpenAI-compatible HTTP. (PDF was in the v1 cut line and arrived in 1.1.0 as an adapter
beside the EPUB reader, which is why sentence splitting, cache keys, position and playback
needed no change.)

## 3. CLI only. No TUI.

A TUI costs ratatui + crossterm, an event loop, raw-mode and panic-hook handling, resize logic,
and tests that cannot be written against a terminal — 300–600 lines and a permanent bug class,
to show text that is already being spoken.

What we do instead: one status line on stderr, updated in place (`ch 4/12 · 37/210 · af_heart 1.25x · 04:12/19:40`),
plus `follow` when the reader wants the current sentence on screen.

The rule: the terminal is for status, not for layout, and the keyboard belongs to the player
(`mpv`), not to libretto.

## 4. Architecture

Single crate, modules with a one-way dependency order:

```
lib.rs      the crate root, so tests can reach every module
cli.rs      clap types only
main.rs     dispatch, and the one place an error becomes an exit code
config.rs   one TOML file, every field optional, flags win
store.rs    library.json: load, save, lock            -> paths.rs  (every XDG path)
epub.rs     EPUB -> Book                               -> text.rs   (splitting, furniture)
pdf.rs      PDF  -> Book            (pdftotext, pdfinfo)
play.rs     the playback loop, and the Player trait (mpv)
cache.rs    content-addressed audio                    -> tts.rs    (TtsEngine, Kokoro)
follow.rs   the read-along view                      -> captions.rs (per-word timings)
ui.rs       the wordmark, one live status line, the breath
estimate.rs time-left arithmetic, no request to the engine
doctor.rs   the five things that make a reader silent
```

Both readers return the same `Book`, so splitting, cache keys, position and playback are
written once. `TtsEngine` and `Player` live in the module they serve rather than in a
`traits.rs`, so a fake is a two-line impl in the test that needs one.

- Errors: `thiserror` in each module, `anyhow` only in `main.rs`; every user-facing failure has an
  exit code (0 ok, 1 unknown book, 2 usage error or ambiguous, 3 tts down, 4 bad book, 5 already reading, 6 corrupt state)
- No panics on user input: no `unwrap` outside tests, `expect` only with an invariant comment
- SOLID in practice, not in slogans: one reason to change per module, dependencies point at traits,
  `text.rs` never opens a file, `store.rs` never does HTTP
- DRY where it is the same decision: one sentence iterator feeds both the cache key and the player,
  one path resolver owns every XDG path. Not DRY where it is only similar code
- Split point for later: if m4b export arrives, `epub`/`text`/`tts`/`cache` move to a `libretto-core`
  crate and the CLI stays a thin shell. Not before

## 5. Security standards

- No network except the configured TTS endpoint; URL must parse as http/https, no other scheme
- Subprocesses: `mpv` (or the user-configured `player` in `config.toml` / `--player`) when reading,
  `pdftotext` and `pdfinfo` when importing a PDF. Each resolved from `PATH`, argv built with
  `Command` — never a shell, never a command or path taken from the library file (`library.json`)
- `add` canonicalises and opens the EPUB read-only; nothing is copied, nothing is rewritten
- Writes only under `~/.local/share/libretto`, `~/.cache/libretto`, `~/.config/libretto`
- Atomic writes (temp + rename) for `library.json`; a lock file for concurrent readers
- `cargo-audit` + `cargo-deny` on every PR, on `main`, and weekly; the same checks run
  in `.githooks/pre-push` so a red pipeline is caught before the push
- Both scanners skip with a printed note when not installed locally; CI never skips
- Dependency rule: no crate that is yanked, unmaintained, or untouched for 12 months
- Tests never touch the network: a fake TTS server on a local port counts requests
- A security review runs on every PR before merge, not only when there is a suspicion, and its
  outcome is written into the PR body: fixed, or accepted with the reason

## 6. Git and CI

- `main` is protected by review; one task per branch, named `feat/<task>-<slug>`
- Conventional commits (`feat:`, `fix:`, `chore:`, `test:`, `docs:`) — this is what drives the version bump
- One task = one PR = one review. No PR mixes a refactor with a feature
- CI on PR and on `main`: fmt, clippy `-D warnings`, test (Linux + macOS), cargo-deny, cargo-audit, MSRV
- Version, tag and CHANGELOG are automated by `release-plz` after merge — never hand-edited,
  so tags can't drift from what shipped
- Local hooks (`core.hooksPath=.githooks`): pre-commit = fmt + clippy, pre-push = test

## 7. Definition of done for any task

1. Spec AC it satisfies is named in the PR
2. Tests fail before the code, pass after
3. `cargo fmt --check`, `clippy -D warnings`, `cargo test` clean
4. `security-review` run, findings either fixed or written into the PR as accepted risk
5. No perf regression on `ls` (bench threshold 30 ms at 50 books)
