# google-photos-timestamper

Restores EXIF/QuickTime timestamp and GPS metadata to Google Takeout photo/video
exports from their JSON sidecars, then sorts everything into `ready/`/`sidecars/`/
`problems/`. See README.md for user-facing usage; this file is for whoever (human
or Claude) next touches the code.

## Data sensitivity

The Takeout photo/video export this tool processes is a personal family photo library.
Treat the export tree and everything derived from it (the extracted export folder,
`ready/`, `sidecars/`, `problems/`, and any `Photos.sqlite` read by the tools) as private:
share it only with the repo owner, and never upload or paste any of it to an outside service.
Routine CLIs here: pixi, exiftool, osxphotos, ffmpeg, sqlite3.

## Status

Rewritten and hardened (2026-07-26/27) ahead of a real ~750GB family photo
migration. Full pytest suite in place (`pixi run test` / `pixi run test-all`).
Known correctness bugs from the original script have been fixed; see "Fixed
gotchas" below before assuming similar-looking code elsewhere is still broken.

**Migration status, 2026-10-13: complete.** All three phases are done —
metadata restore, the 37 shared albums (imported and re-shared as iCloud
Shared Albums, verified with `tools/sharing_status.py`), and the bulk import
of the large unstructured Takeout, pruned with `tools/prune_imported.py`. A
second library imported earlier without these tools was reconciled
afterwards: of ~14.5k files, everything was present except a handful of VP9
videos (transcoded and added) and a few corrupt files. The intermediate
working trees have been deleted; only the original Takeout tarballs and the
packed web downloads were kept. Nothing here is under active development —
treat the code and `docs/` as a worked record for the next migration. If you
rerun `sharing_status.py`, use `--no-shared-library` for a library whose
owner never used the Shared Library, or every album reports as
not-yet-shared and the private-vs-shared comparison never runs.

## Architecture notes

- Flat `main.py` at the repo root (no `src/` package layout) — deliberate,
  this is a single-script personal tool, not worth restructuring. Tests import
  it via a root-level `conftest.py` that adds the repo root to `sys.path`.
- The CLI driver lives in `main()`, guarded by `if __name__ == "__main__":` —
  this is the *only* reason the module is import-safe for tests. Anything
  added to the bottom "Main" section must stay inside `main()`, not at module
  level, or tests/imports will start executing it.
- `process_file()` takes `dry_run: bool` and threads it through every
  mutating call (`os.utime`, `write_exif_tags`). Dry-run must never call
  either — it computes the same decision logic and returns the same
  `Outcome`/`notes`, just skips the actual writes.
- `FileResult.sidecar_data` carries the parsed JSON sidecar (when one was
  read), including on `Outcome.ERROR` results — this is what lets the
  dry-run report's sidecar-shape checks and field survey work even when
  parsing a sidecar throws. See `process_file()`'s `json_data = None` /
  `json_path = None` initialization above the `try:` block — needed so the
  outer `except` can always reference them safely.

## Fixed gotchas (don't reintroduce)

1. **Video files need QuickTime tags, not just EXIF/XMP.** `write_exif_tags()`
   writes `-DateTimeOriginal`/`-DateTimeDigitized` *and* the QuickTime
   `CreateDate`/`ModifyDate`/`Track*`/`Media*` tags, plus
   `QuickTime:GPSCoordinates`. Finder and Apple Photos read the QuickTime
   tags for `.mp4`/`.mov` files — EXIF/XMP tags alone are invisible to them.
   Writing the QuickTime tags on a photo file is a harmless no-op (confirmed:
   exiftool exits 0, tag just doesn't apply), so there's no need to branch on
   file type.

2. **Set mtime *after* the exiftool write, not before.**
   `exiftool -overwrite_original` rewrites the file on any write, which
   resets its mtime to wall-clock "now" — so if you set mtime first, it gets
   silently clobbered the moment `write_exif_tags()` runs. This bit for
   *any* write (GPS-only writes included), not just timestamp writes.

3. **Sidecar JSON shape isn't guaranteed.** `_describe_timestamp_anomaly()` /
   `_describe_geo_anomaly()` validate `photoTakenTime.timestamp` and
   `geoData`/`geoDataExif` lat/lon shape *before* the crash-prone direct-index
   extraction, raising a specific error instead of a bare `KeyError`. If you
   add a new sidecar field read, index defensively or add a matching
   anomaly-check — Takeout's JSON schema has had at least one real-world
   naming quirk already (`supplemental-metadata` suffix); assume there could
   be more we haven't seen yet.

## `--dry-run` design

- Never calls `os.utime()` or `write_exif_tags()` — by construction, it
  *cannot* predict an exiftool write failure (e.g. a genuinely corrupt file).
  It can only surface sidecar-matching problems and Python-level exceptions.
  This is a known, accepted limitation, not an oversight.
- Writes to a distinctly-named `timestamper_dryrun_report.md`
  (vs `timestamper_report.md` for a real run) so the two can never collide or
  be mistaken for each other.
- The dry-run report is **aggregated by pattern**, not one line per file —
  outcome-by-extension, grouped error messages with capped examples, and a
  sidecar-field survey. This was deliberate: at real-Takeout-library scale
  (tens of thousands of files), a per-file report is unreadable. The
  real-run report (`write_report`) is intentionally *not* aggregated, since
  it doubles as an audit trail of exactly what happened to each file.
- `--sample PERCENT` requires `--dry-run` — sampling a real run would leave
  the untouched majority in a confusing half-migrated state.
- **Year-folder cross-check**: Takeout's `Photos from YYYY` folders encode a
  year Google itself assigned, independent of what this script parses out of
  the JSON sidecar. `FileResult.assigned_timestamp` (the epoch mtime
  `process_file()` decided on) is cross-checked against `_photos_from_year()`
  for any file inside such a folder — a mismatch is a strong, free signal of
  a sidecar-matching bug, not just unusual-but-correct data. Deliberately
  *not* implemented: deduplication, or cross-checking timestamp consistency
  between the same photo's copies across a year-folder and an album-folder
  (Takeout genuinely duplicates files that belong to an album). Both are
  bigger scope (need a real duplicate-identification pass over the tree) and
  Apple Photos' own import-time duplicate detection already covers the
  dedup half.

## Scope: this repo now covers two phases

`main.py` is phase one — restoring metadata to files from Takeout sidecars.
Phase two is getting those files *into* Apple Photos, which turned out to have
its own substantial failure modes. That knowledge lives in `docs/`, with
supporting code in `tools/`:

- **`docs/apple-photos-import.md`** — read this before running any import.
  Photos hangs *inside* AppleScript event handling (stays running, 0% CPU, so
  "relaunch if the process died" never fires); a polite quit cannot recover it;
  photoscript's `killall Photos` hook must be suppressed and the patch only
  loads via `PYTHONPATH`; `mediaanalysisd` pins the WAL open so it grows
  without bound; read Photos.sqlite with `mode=ro`, never `immutable=1`.
- **`docs/shared-album-reconciliation.md`** — rebuilding Google shared albums,
  which Takeout cannot express. Includes the date-recovery ladder, why
  filename matching is weaker than it looks, Live Photo re-pairing, and the
  VP9/HDR transcode trap.
- **`tools/album_survey.py`** — what an album folder needs before import:
  undated files, VP9/HDR videos, still+video pairs, the expected asset count
  used to verify the import afterwards, plus two checks that each cost a real
  failure before being added — files whose extension contradicts their content
  (exiftool refuses to write to them) and capture dates Photos will reject
  outright (which fail an entire import chunk, not just the file).
- **`tools/recover_dates.py`** — recovers capture dates for the ~5% of files
  that have none, via filename, then filename+aspect-ratio, then pixel
  comparison against an existing Takeout tree. Scanned family-history albums
  are the exception: they have no capture date to recover and need the scan
  date instead — see `docs/shared-album-reconciliation.md`.
- **`tools/transcode_vp9.py`** — HDR-aware VP9 transcode. Photos refuses VP9
  silently, and a naive H.264 encode of an HLG source produces 8-bit data
  still tagged as HDR.
- **`tools/photos_import.py`** — import harness implementing the safeguards.
- **`tools/sharing_status.py`** — read-only report placing each private album
  in one of four states: still has items outside the Shared Library, fully in
  the Shared Library but with no iCloud Shared Album, shared album present but
  missing items, or fully shared and therefore deletable. A shared album holds
  its own copies and shares no asset identity with the private album, so
  `match_assets()` pairs items by capture time (±1 s, then whole-hour shifts,
  one-to-one), then by filename, and discounts Takeout's `-edited` twins --
  see `docs/shared-album-reconciliation.md` for the measurements behind each
  rule; filename-only matching overstated one album's gap 5x. Its counts are
  only meaningful once
  uploads have settled — a shared album's membership wobbles for hours after
  it is created, and a *moving* shortfall means sync, not failure.
- The dialog watchdog that runs alongside an import lives outside this repo
  (it drives Photos in the importing user's GUI session), but its two
  hard-won rules are written up in `docs/apple-photos-import.md`: Photos'
  ordinary windows report subrole `AXDialog`, so test for a *named* button
  before treating a window as an alert, and never read the in-flight filename
  from an `osxphotos-*.log` that nothing is currently writing to.
- **`tools/date_sanity.py`** — read-only scan for capture dates outside a
  plausible range. Photos sorts these to the very start or end of the library
  where nobody scrolls, so they persist for years; the tool prints the UUID so
  each can be found and corrected by hand.
- **`tools/prune_imported.py`** — for the bulk phase: decides which files in
  an import tree are already in the library, writing a resumable ledger, and
  optionally moves them aside so only genuinely new files are handed to
  osxphotos. Hashes photos but not videos (Photos stores no hash for videos,
  so hashing them reads every byte for nothing), and prunes Live Photo pairs
  as groups.
- **`tools/sitecustomize.py`** + **`tools/osxphotos-safe`** — the killall
  suppression and a wrapper that loads it correctly.

These tools shell out to `osxphotos`, `exiftool` and `ffmpeg` and drive
Photos.app; they are deliberately not unit-tested end to end. `test/unit/
test_photos_import.py` covers the pure logic — chunking (which must never
split a Live Photo pair) and daemon CPU summing — and `test/unit/
test_album_tools.py` covers the matching and classification logic in the
survey, date-recovery, sharing-status and prune tools.

`prune_imported.py` imports osxphotos lazily inside `load_osxphotos()` rather
than at module level, specifically so the module stays importable (and
testable) without it. Keep it that way.

## Testing

- `pixi run test` — fast unit tests (`test/unit/`)
- `pixi run test-all` — everything, including integration tests that shell
  out to a real `exiftool` against tiny committed fixtures
  (`test/fixtures/sample.jpg`, `sample.mov`) — never mutate those fixtures
  directly, always copy to `tmp_path` first (see `conftest.py`).
- Integration tests are a deliberate choice here, not just unit tests with
  mocks: the bugs that mattered (QuickTime tags, mtime-ordering) only show up
  against a real exiftool invocation. A mocked subprocess call would have
  hidden both.

## Known limitations (accepted, not bugs to fix reflexively)

- No backup-before-running step. Considered and explicitly rejected due to
  disk space constraints on a real migration — `--dry-run` is the safety net
  instead.
- `piexif` was removed as a dependency (unused — the script shells out to
  `exiftool` exclusively, which is now a declared `pixi` dependency so
  `pixi install` alone is sufficient; no reliance on a manually-brewed copy).
