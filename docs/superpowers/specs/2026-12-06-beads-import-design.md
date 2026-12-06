# Design: import top-level beads into `nytid todo`

(On execution, this design is first copied to
`docs/superpowers/specs/2026-12-06-beads-import-design.md` and committed on a
feature branch.)

## Context and intent

Projects that use the beads plugin keep their work items locally in
`.beads/`, which `bd` manages.  The user wants to *follow and resume* that
work from `nytid todo`, which is global, instead of opening each project to
see what is open.  nytid is the overview and the launcher.  Each project's
`bd` remains the authority on the details.

## Goals

- The existing `nytid todo import` also imports beads (user decision: no
  separate command, and a source prefix):
  - `nytid todo import` with **no argument**: the beads of cwd's project.
    If `bd` finds no workspace, it errors with a hint to give `owner/repo`
    for GitHub.
  - `nytid todo import beads:DIR`: the beads of the project containing `DIR`.
    `beads:` alone means cwd, and `~` is expanded.
  - `nytid todo import owner/repo`: GitHub, unchanged.  Existing usage keeps
    working.

  It imports the open **top-level** beads, and each becomes one todo.
- Each imported todo links to its bead (`beads: {project, id}`), and its `wd`
  is the project root, so `todo start` resumes in the right place.
- **Status flows both ways** (user decision), as `gh` does today:
  - `todo done` runs `bd close <id>` in the project.
  - `todo sync` marks a todo done when its bead was closed in the project,
    and pulls title changes.
  - **A bead reopened in the project reopens its todo** (user decision):
    beads wins.  To tell this apart from a close that failed, `done` sets
    `close_pending` in the link when `bd close` fails.  `sync` retries only
    pending closes.  A done todo whose bead is open and not pending goes back
    to `pending` (and `closed` is cleared).
- Only **actionable** top beads are imported (user decision): status `open`,
  `in_progress` or `blocked`, and `issue_type` `task`, `bug`, `feature`,
  `epic` or `chore`.
- Re-running the beads import adds only top beads that are new since last time,
  or that have newly become actionable (e.g. undeferred).  `sync` does not
  import new beads (my call: import stays an explicit act, as for GitHub).

## Non-goals

- **No children** (user decision, which replaced an earlier choice to mirror
  the structure): child beads of an epic are not imported.  `bd show`, `bd
  ready` and the like, run inside the project, are how you see them.
- No mirroring of `blocks`, `related` or `discovered-from` links between beads
  into nytid's `blocked_by`/`discovered_from`.  This follows from the
  minimal-data choice.  nytid's own `--parent`, `--discovered-from` and
  auto-parenting still apply to the import as a whole, as with GitHub.
- nytid never reopens a bead (reopening in nytid is not propagated), and
  there is no `bd update --claim` on `todo start`.
- No refactor of the GitHub integration into a general "source" layer
  (approach C, rejected for now).

## Anti-goals

- nytid must not corrupt or silently change a project's beads.  Its only write
  is `bd close` on the bead the user completed.
- A `bd` failure (not installed, project moved, Dolt lock held by an agent)
  must never block the local nytid change.  It warns and continues, as the
  GitHub close does (`<<close github issue>>`, `todo.nw:30620`).

## Approaches considered

- **A. Run `bd … --json` with cwd = project (chosen).**  This mirrors the
  existing `gh` helpers.  `bd` is beads' official interface, and it hides the
  Dolt storage.  The cost is that `bd` must be installed where
  import/sync/done run, and its JSON can change between versions, so tests use
  recorded real output.
- B. Read `.beads/` directly: rejected.  v1.x stores data in Dolt, and the
  JSONL file (`.beads/issues.jsonl`) is an optional passive export that can be
  stale.  Closing a bead needs `bd` anyway.
- C. A general source layer with GitHub and beads as plugins: rejected for
  now.  It means a large refactor of `todo.nw`'s GitHub code and tests.

## Facts about `bd` this relies on

From the beads docs (beads.gascity.com, which documents 1.3.4; the local
npm package is 1.3.2), as fetched on 2026-12-06.  The builder **re-verifies
each one against the real binary** and records fixtures:

- In legacy mode, `--json` output from `list/show/close` is a raw JSON array.
  `BD_JSON_ENVELOPE=1` wraps it as `{"schema_version":1,"data":…}`, which is
  documented to become the default in v2.0.  The parser accepts both forms.
- Issue fields: `id`, `title`, `status`, `priority` (0–4), `issue_type`,
  `created_at` (RFC3339), `closed_at`, `close_reason`.
- `bd export` writes JSONL, one issue per line with a `_type` of `"issue"`
  (and an optional `{"_schema":…}` header line), and each line includes
  `dependencies` records with `issue_id`, `depends_on_id` and `type`.  Some
  docs say `bd list --json` may omit dependencies.
- A `parent-child` dependency is held by the child (`issue_id` is the child,
  `depends_on_id` the parent).  This is **inferred** from `bd dep add <child>
  <parent>`, so verify it.
- Statuses: `open`, `in_progress`, `blocked`, `deferred`, `closed`, `pinned`,
  `hooked`, plus custom ones.
- `bd close <id> --reason TEXT` (alias `done`).  The embedded Dolt store takes
  a single writer.
- `bd` finds `.beads/` by walking up from cwd.  It also has `-C DIR`.  IDs
  are `<prefix>-<hash>`, with a per-project prefix, and children of an epic
  may get `.N` suffixes.

## Design

**Link field.**  `TodoItem` gets `beads: dict[str, str] | None` with
`{"project": <workspace root as bd reports it>, "id": <bead id>}`, plus
`"close_pending": "true"` only while a close from `done` has failed.  It
round-trips through storage, the editor front matter and the CSV/ICS exports
exactly as `github` does (grep `"github"` in `todo.nw` for each site:
`to_dict`, `dict_or_unchanged`, the editor, exports, `show`).

**Project root** (my call, after the builder check).  Ask `bd` with
`bd where --json` (cwd = `DIR`) rather than walking up to the nearest
`.beads/`.  That rules out `~/.beads/`, which holds only global beads state
(`PRIME.md`, `machine-id`, `eventsData/`) and is not a project.  It also
avoids recording a git worktree, which shares the main checkout's beads, as a
second project.  The project root (the parent of the reported `.beads`
directory; check this against the recorded output) becomes `project` and
`wd`.  If `bd` finds no workspace, the command fails with an error.  Record a
fixture of `bd where --json` both from the root and from a subdirectory.

**Top-level bead.**  An issue with no `parent-child` dependency on another
issue (and no `parent` field, if `bd` provides one).  Data comes from a
single `bd export` (a fallback is the builder's call if export proves
unsuitable).  The actionable filter above is two named constants
(`BEADS_ACTIONABLE_STATUSES` and `BEADS_ACTIONABLE_TYPES`), explained in the
prose.

**Beads in `import`.**  `import_github`'s `repo` argument
(`todo.nw:37433`) becomes an optional `source: str | None = None`.  Right
after option parsing, a small chunk `<<dispatch the import source>>`
decides: `None` or a `beads:` prefix goes to the beads path, and anything
else to the unchanged GitHub path (`require_gh()` moves inside that branch).
The beads path refuses `--number`, `--type` and `--github-labels` with an
error.  Splitting the beads path into a helper function
(`import_beads(project, …)`) keeps the command body readable.  The command
name `import_github` and its docstring/examples are updated to name both
sources.  The repo autocompletion (`complete_known_repos`) also offers
`beads:` and the known beads projects.  The placement and metadata options
are shared (`<<import metadata options>>`: `--parent`, `--top-level`,
`--deadline`, `--estimate`, `--command`, `--worktree`, `--discovered-from`,
…, plus `--label`, `--skip-priority`, `--who`), and so are these chunks:
`<<resolve import parent and inherited metadata>>`, `<<resolve the import's
[[discovered_from]]>>`, `<<commit the imported todos under the lock>>`.
Existing tests that call `import owner/repo` must pass unchanged.  That
proves GitHub behaviour is intact.
Duplicates are detected by `(project, id)`.  Each item gets a label naming
the project (its prefix or directory name; builder's call), as GitHub items
carry their repo label.  `wd` defaults to the project root unless `--wd` is
given.  Priority: interactive binary search by default; `--skip-priority`
ranks by bead `priority` (P0 highest), then by age.  `created` comes from the
bead's `created_at`, converted like `github_time`.

**`done`.**  A chunk `<<close beads issue>>` next to `<<close github
issue>>` runs `bd close <id> --reason "Done in nytid todo"` with cwd =
project.  On failure it warns, sets `close_pending`, and continues.

**`sync`.**  The loop also handles `item.beads`.  It runs one `bd export` per
project (cached per sync run).  The rules:

| todo | bead | action |
|---|---|---|
| pending | closed | mark done, `closed` ← `closed_at` |
| done, `close_pending` | open | `bd close`; on success clear the flag |
| done, no flag | open | reopen: status `pending`, clear `closed`, print it |
| any | title changed | pull title |

A changed title is pulled in.  A missing
project or a missing bead gives a warning and the loop moves on.  A `--repo`
filter equivalent (`--project DIR`) is the builder's call.

**`show`.**  It shows the link line (`beads: <id> in <project>`), as it does
for `github`.  It does not call `bd`.

**Docs.**  The new subsection's prose explains the why: nytid is the
overview, `bd` holds the depth, and only top beads are imported.  Update
`README.md`, `doc/abstract.tex` and the `<<nytid description>>` chunk if they
list integrations.

## Testing (per the `testing` skill)

1. Prerequisite: get a working `bd` (the npm package's binary is missing
   locally; `npm rebuild @beads/bd` or the release binary).  Ask the user if
   an install needs permission.
2. In the scratchpad, `bd init` a throwaway project.  Create an epic with two
   children, a standalone task, and a closed task.  Record `bd export`, `bd
   show --json` and `bd close --json` output, both plain and enveloped, as
   fixtures in the `.nw` tests (no personal data).
3. Unit tests (red first) cover: the parser (array and envelope); top-bead
   selection (children, closed, deferred, pinned and non-task types
   excluded); project root from `bd where` (from a subdirectory too, and an
   error when there is no workspace); source dispatch (no argument → beads in
   cwd, `beads:DIR`, `beads:`, `owner/repo` → GitHub, GitHub-only options
   refused with beads); import creates items with link, wd and label;
   re-import skips duplicates; `done` calls `bd close` with the right
   cwd, and on failure sets `close_pending`; sync applies each row of the
   table (including reopening and the retry clearing the flag), and warns on a
   missing project.  These patch
   `subprocess.run` with the recorded output.
4. A live test that runs the real `bd` in `tmp_path` (skipped when `bd` is
   absent).  It catches drift in the JSON format.
5. Mutation check: break the child filter and the cwd argument, and confirm
   tests fail.
6. `make -C tests test` (full suite).  Manual end-to-end only on the
   scratchpad beads project with `NYTID_HOME` pointed at the scratchpad, never
   on real todo data.

## Execution order

1. Branch `beads-import` off `main`.  Commit this design under
   `docs/superpowers/specs/`.  Load the `literate-programming`, `testing`
   and `document-issues` skills.
2. Get `bd` working.  Record the fixtures in the scratchpad project (Testing
   §2), then **re-verify every "Facts about bd" item** and correct this
   design where the real binary differs.
3. Add the `beads` field and its round-trips (storage, editor, exports,
   `show`), red then green.  Commit.
4. Add the `bd` helpers (`bd_where`, `bd_export`, `bd_close`, the parser and
   the top-bead filter).  Commit.
5. Add the source dispatch and the beads path to `import`.  Commit.  Then close-on-`done` with `close_pending`.
   Commit.  Then the beads rules in `sync`.  Commit.
6. The live drift test, the mutation check, `make -C tests test`, and a clean
   doc build (in the background).  Update the README/abstract/description and
   CLAUDE.md if needed.
7. Open the PR, and have an independent subagent review it (`review` skill).

## Left to the builder

- The exact helper names, and the chunk placement within the GitHub
  Integration section (or a sibling `\section{Beads Integration}`).
- The project label format, the fallback if `bd export` is unsuitable, and the
  `sync --project` filter.
