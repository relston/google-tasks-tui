# Changelog

Notable changes to google-tasks-tui, newest first. Entries are grouped by
date. Open work is tracked in
[GitHub issues](https://github.com/relston/google-tasks-tui/issues).

## 0.2.0 - 2026-12-20

### Added

- CLI `tasks` accepts `--include-hidden` to list completed tasks hidden by
  `tasks.clear`, `--completed-on <today|YYYY-MM-DD>` to list tasks completed
  on a local day (including hidden completed tasks and subtasks), and
  `--include-deleted` to list deleted tasks (#8).

### Changed

- CLI `tasks` Markdown and JSON now return the same tasks for the same
  flags. Markdown completed tasks include the completion time, and hidden or
  deleted tasks are marked. Single-list JSON is now
  `{ "list": …, "tasks": […] }` so it identifies its list, and by default it
  omits hidden completed tasks like Markdown (#8). Scripts that read
  single-list JSON as a bare array need to read its `tasks` field instead.

### Fixed

- TUI mutations check Google's reply against the request before applying
  (`Patch`, `Create`, `PatchList`, `CreateList`). A mismatched task id,
  parent, or list no longer appends a stray row; the board restores the
  pre-mutation copy and enters read-only recovery (#1).

## 0.1.0 - 2026-11-25

### Changed

- README install section lists the live channels: Homebrew
  (`relston/tap/google-tasks-tui`), the release shell installer, GitHub
  release archives, `cargo install google-tasks-tui` from crates.io, and
  building from source. AUR packages are noted as not published yet (#4).

### Added

- Published `google-tasks-tui` 0.1.0 to
  [crates.io](https://crates.io/crates/google-tasks-tui) and shipped the
  first GitHub Release / Homebrew formula via dist (#4).

## 2026-11-24

### Added

- Release packaging (#4): MIT `LICENSE`, crates.io metadata, a
  [dist](https://github.com/axodotdev/cargo-dist) release workflow that builds
  Linux and macOS binaries, a shell installer, and a Homebrew formula for
  `relston/homebrew-tap` on each `v*` tag, plus AUR `PKGBUILD`s for
  `google-tasks-tui-bin` and `google-tasks-tui`.

### Changed

- Google approved sensitive-scope OAuth verification for `gtasks-tui-pub`.
  New sign-ins no longer see the unverified-app warning or the 100-user cap
  (#3).

## 2026-11-21

### Changed

- Upgraded `toml` from 0.8 to 1.x (TOML spec 1.1). Minimum Rust stays 1.89;
  the README documents the MSRV policy and verification now builds on 1.89.

## 2026-11-20

### Changed

- Open work moved from `docs/TASKS.md` to GitHub issues (#1–#7).
- Privacy policy rewritten with explicit Data Accessed, Use, Sharing,
  Protection, Retention & Deletion, and Limited Use sections for Google's
  sensitive-scope review.

## 2026-11-13

### Changed

- Due-date picker opens with the day segment focused instead of the year.

## 2026-11-12

### Changed

- `/` search respects the completed-hidden toggle: completed tasks stay out
  of the picker while `v` has them hidden (completed parents with open
  children still appear, same as the board).
- README features rewrite: speed, theme, CLI, QoL, remappable keys — shorter
  copy aimed at engineers. Branding links point at `ryanelston.com`.
- Theme name sits in the bottom-right status bar instead of the header.
- Phase D OAuth branding moved to owned domain `ryanelston.com` (GitHub
  Pages + HTTPS). Sensitive-scope verification for the Tasks scope on
  `gtasks-tui-pub` submitted; awaiting Google review (task **13**).

## 2026-11-10

### Added

- Short [Privacy Policy](PRIVACY.md) and [Terms of Service](TERMS.md) for
  OAuth consent branding / sensitive-scope verification, also published at
  <https://relston.github.io/google-tasks-tui/> (privacy + terms subpages).
- CLI `logout` removes `~/.config/google-tasks-tui/token.json` so the next
  run opens the browser to sign in again (no Google API call).
- Ship a default Desktop OAuth client (`gtasks-tui-pub`). First run opens the
  browser with no local `credentials.json`. Overrides still win:
  `GOOGLE_TASKS_CREDENTIALS`, then `~/.gcloud/credentials.json`. An explicit
  override that is missing or malformed keeps the setup-guide error.
- Phase B OAuth for publisher project `gtasks-tui-pub`
  (`ryan@ryanelston.com`): External Testing consent screen with the Tasks
  scope, plus a Desktop app client used as that shipped default.

## 2026-11-08

### Added

- Publisher Google Cloud project `gtasks-tui-pub` under
  `ryan@ryanelston.com` (display name `google-tasks-tui`) with
  `tasks.googleapis.com` enabled — Phase A toward a shipped default Desktop
  OAuth client. (`gtasks-tui` / `gtasks-tui-app` were unavailable or replaced;
  Gmail-owned drafts were shut down.)

### Fixed

- Missing or malformed Google OAuth credentials print a setup guide (Desktop
  app client, Tasks API, download path / `GOOGLE_TASKS_CREDENTIALS`) instead of
  a bare `reading …: No such file` or JSON parse error.

## 2026-11-06

### Added

- TUI `/` opens a Search picker across every list. The filter matches title
  and notes (case-insensitive); each row shows its list as the subtitle.
  Enter focuses that list and selects the task, revealing completed tasks
  when the match would otherwise be hidden.

## 2026-11-03

### Added

- TUI `Shift+d` clears completed tasks from the focused list via
  `tasks.clear` (y/n confirm). Open children of cleared parents become
  top-level; hidden completed tasks stay out of the board after reload.

## 2026-11-02

### Fixed

- Debug date month preview keeps days in fixed weekday columns (pad short
  weeks, left-align the grid) so trailing dates like `29 30` sit under Su/Mo
  instead of centering in the week.

### Added

- TUI list management: `Shift+t` creates a list (floating title panel, same as
  rename), `Shift+x` deletes the focused list (y/n confirm), `Shift+i` renames
  via that panel (Enter saves, Esc cancels), and `Shift+h` / `Shift+l` move the
  focused list one column left or right locally (Google has no list-reorder
  API; refresh restores server order).
- TUI `d` opens a floating due-date editor for the selected task (same segment
  + calendar panel as `--debug-date-time`). Enter patches the due date; Esc
  cancels. Delete moves to `x`.
- `--debug-date-time` opens a blank TUI with a centered date picker (`YYYY MM
  DD`) and a `cal`-style month preview beneath it (month name, no year; the
  selected day is highlighted). Tab / `h`/`l` / Shift+Tab / `n` / `p` /
  digits edit segments (`q` / Esc to quit).
- CLI `move` exposes the same reorder, reparent, and cross-list moves as the
  TUI: `--up` / `--down` / `--first` / `--after`, `--parent` / `--top-level`,
  and `--to-list`. Partial cross-list moves exit 1 with a count; shared board
  checks and `MoveTask::tree` keep both interfaces on one set of rules.

### Changed

- Due-date editor status hints mention `n`/`p` to adjust the focused segment
  and `h`/`l` (with Tab) to move between year, month, and day.
- `--debug-date-time` draws the segment editor and month calendar inside one
  shared bordered panel instead of two stacked boxes.
- Keep unknown Google task `status` values strict: deserialization fails the
  list rather than accepting them the way due dates and timestamps do.

## 2026-11-01

### Fixed

- The TUI enables bracketed paste with the other terminal flags, so a paste
  arrives as one `Event::Paste` instead of keypresses. Pasted text goes into
  the active editor (newlines kept in notes, flattened to spaces in titles)
  and never runs as board commands.
- After a successful CLI create, update, done, undone, delete, or list
  mutation, a failed list reload or cache write no longer exits 1. The
  command prints the result first, warns on stderr, and exits 0 so scripts
  do not retry and duplicate a create.

## 2026-10-28

### Added

- A `subtle` theme role for secondary text: hints, completed tasks, inactive
  list titles, and field labels. It defaults to the foreground faded toward
  the background at 4.5:1 contrast, so this text stays readable on every
  bundled Omarchy theme. `muted` now colors only lines and borders.

### Changed

- The Keyboard window is wider and shorter: shortcuts flow into up to three
  columns, each sized to its own keys, so descriptions are no longer cut
  off.
- The board dims behind every overlay (Keyboard, Browse, Move, Select
  Parent).
- The board's status bar shows a single `? keyboard shortcuts` hint instead
  of every key. Editors, pickers, and filters keep their contextual hints.

### Fixed

- A cross-list move whose tasks moved but whose list reload failed is no
  longer reported as "move failed" and rolled back. It reports "saved;
  reloading the list failed" and keeps the partial-move detail. A move where
  nothing moved still fails and restores the board.
- Reorder presses queued during a save no longer disappear silently: a
  refresh mid-save or a failed reload now says "queued reorder dropped".

## 2026-10-16

### Added

- Reorder a task one place among its open siblings with `Alt+j` / `Alt+k`
  (also `Alt+Down` / `Alt+Up`). Presses made while a reorder is saving move
  the row immediately and go to Google as one follow-up move.

### Changed

- Every TUI mutation now runs through one submit/rollback lifecycle
  (`App::submit`, `Op`, `Outcome`), replacing per-operation message types.
- Same-list reparenting and reordering share `Op::Place`, which reloads the
  list after the move so Google's renumbered positions replace local guesses.
- Each key action is one line in the `actions!` table; the action enum,
  lookups, and `[keys]` defaults are generated from it.
- Rendering reads `&App` without mutating it; state fix-ups moved to
  `App::settle`.
- Modules reorganized by responsibility (`model`, `board`, `google/`,
  `keys/`, `tui/view/`), and fixed states such as task status are enums.
- Hiding completed tasks keeps a completed parent visible while it has open
  subtasks.

### Fixed

- A reordered task no longer snaps back to its old place until the next
  refresh.

## 2026-10-15

### Changed

- The ANSI fallback theme draws the selection and header badge in reverse
  video, so they stay readable on light and dark terminals.

## 2026-10-07

### Added

- Toggle completed-task visibility.

## 2026-09-30

### Added

- `[theme]` overrides in `config.toml` for every semantic color role.
- `NO_COLOR` support and 256- and 16-color fallbacks for terminals without
  truecolor.

### Changed

- On Omarchy, hue roles stay on the terminal's ANSI palette; only roles with
  no ANSI equivalent come from the Omarchy theme.

## 2026-09-29

### Added

- Configurable keyboard shortcuts through `[keys]`, with conflict
  diagnostics.

## 2026-09-24 – 2026-09-26

### Added

- Task reparenting: choose a parent or promote a subtask.

### Changed

- Upgraded to ratatui 0.30. Browse, Move, Select Parent, and Keyboard share
  one filterable picker.
- Tightened reparenting rules to match what Google permits.

## 2026-09-23

### Changed

- Reliability and architecture overhaul in ten phases: per-list sync state and
  refresh generations, serialized mutations with rollback, typed Google API
  inputs and errors, bounded HTTP with safe retries, atomic `0600` token and
  cache writes, an account-scoped versioned cache, PKCE OAuth, grapheme-aware
  layout, Markdown escaping, and required fmt/Clippy/test checks.
- Task lists keep Google's source order.

## 2026-09-18 – 2026-09-22

### Added

- Initial ratatui TUI with Google OAuth and Omarchy theming.
- Edit task titles and notes, check off, delete, and create tasks and
  subtasks.
- Startup cache, a scriptable CLI with Markdown and JSON output, a link
  browser, cross-list moves, a keyboard help window, word wrap, a config file,
  and copying a task to the clipboard.
