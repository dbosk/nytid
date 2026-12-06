# Beads Import Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> superpowers:subagent-driven-development (recommended) or
> superpowers:executing-plans to implement this plan task-by-task. Steps
> use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `nytid todo import` also imports the actionable top-level beads of
a beads project.  `done`/`sync` keep each todo and its bead in step.

**Architecture:** This follows the existing `gh` pattern in
`src/nytid/cli/todo.nw`: small helpers shell out to `bd … --json` with
`cwd` set to the project.  A `beads: {project, id[, close_pending]}` link
sits beside `github`.  `import` becomes a command group: `import gh
owner/repo` (today's command, moved) and `import bd [DIR]` (new).  The old
bare form is a clean break.  The GitHub logic is untouched, apart from
sharing the dedup key and the priority spread.

**Tech Stack:** Python 3.10+, Typer, noweb (literate `.nw`), pytest,
the `bd` CLI (beads 1.3.x).

**Spec:** `docs/superpowers/specs/2026-12-06-beads-import-design.md`

## Global Constraints

- Edit `src/nytid/cli/todo.nw`; `src/nytid/cli/init.nw` (its `nytid todo
  import` examples become `import gh`); README/abstract/description in Task
  6; and `~/.claude/skills/document-issues/SKILL.md` (load
  `skill-management` and commit in the skills repo).  Never edit or commit the generated `todo.py`, `todo.tex` or
  `tests/test_clitodo.py`.
- Tests go in `<<test functions>>` chunks placed after the code they
  verify.  Regenerate with `make -C src/nytid all && make -C tests all`,
  and run them with `cd tests && poetry run pytest test_clitodo.py -k beads
  -v`.
- Lines are under 80 characters.  Prose uses `[[code]]`, `\cref`,
  `\enquote`, and `description` for term/definition lists.  Explain the
  why in prose, not in code comments.
- Work on branch `beads-import`, one concern per commit, and end each
  commit with the session's `Co-Authored-By`/`Claude-Session` trailer.
- `subprocess.run` for `bd` always gets `cwd=<project>`,
  `capture_output=True` and `text=True`, and is patched in unit tests as
  `nytid.cli.todo.subprocess.run`, the same way the GitHub tests do.
- A `bd` failure must never stop the local change.  It is reported as
  `"  Warning: …"` on stderr.
- `BEADS_ACTIONABLE_STATUSES = ("open", "in_progress", "blocked")`,
  `BEADS_ACTIONABLE_TYPES = ("task", "bug", "feature", "epic", "chore")`.
- Fixtures contain no personal data.  Replace `created_by`, `owner`,
  `assignee` and any e-mail address with `"tester"`.
- Never run nytid against real todo data.  For manual runs use
  `NYTID_HOME=<scratchpad>`.

## Review Focus

1. **`bd` not installed.**  `import` reports `Error: bd not found` and
   exits 1.  `done` still completes and warns.  → tests in Tasks 2 and 4.
2. **The project directory was moved or deleted after import.**
   `subprocess.run(cwd=missing)` raises before `bd` even runs, so sync and
   done must catch `OSError`, warn and go on.  → tests in Tasks 4 and 5.
3. **`bd` exits non-zero with plain-text stderr** (for example the Dolt
   single-writer lock).  The warning quotes stderr, and `close_pending` is
   set.  → test in Task 4.
4. **`todo import bd` outside any beads project, or with a DIR that
   doesn't exist.**  It exits 1 with `Error: no beads project found from
   {dir}`, and there's no traceback.  → test in Task 3.
5. **`bd export` output with a `{"_schema":…}` header, `_type: "memory"`
   records or blank lines.**  The parser keeps issue records only.  → test
   in Task 2.

---

### Task 0: Record real `bd` output and re-verify the spec's facts

Needs a working `bd`.  The user installs it (the npm package's binary is
missing; the auto-mode check refused the install).

**Files:**
- Modify: `docs/superpowers/specs/2026-12-06-beads-import-design.md`
  ("Facts about bd": correct anything the binary contradicts)
- Scratch: `<scratchpad>/beadsproj/` (throwaway, not committed)

**Produces:** the fixture texts that Tasks 2–5 paste into test chunks as
module-level constants: `BD_EXPORT_JSONL` (str), `BD_WHERE_JSON` (str),
`BD_CLOSE_JSON` (str), `BD_ERROR_STDERR` (str), and the confirmed facts
listed below.

- [ ] **Step 1:** Check `bd --version`.  In
  `<scratchpad>/beadsproj`, run `git init && bd init --prefix demo`.  Then
  create: an epic E, two tasks under E (with `--parent E` and also through
  `bd dep add <child> E --type parent-child`), a standalone task T, a
  `chore` C that is then closed, a deferred task D, and a `message`-type
  bead if that type exists.  Add a `blocks` dependency T→C.
- [ ] **Step 2:** Record `bd export`, `bd where --json` (from the root
  *and* from a subdirectory), `bd list --all --json`, `bd show <E> --json`,
  `bd close <T> --reason x --json`, and the same commands with
  `BD_JSON_ENVELOPE=1`.  Also record the stderr and exit code of `bd close
  nonexistent-id`.
- [ ] **Step 3:** Confirm or correct, and write the result into the spec:
  - the field names (`id`, `title`, `status`, `issue_type`, `priority`,
    `created_at`, `closed_at`);
  - the shape of the dependency records in the export, and which side holds
    `parent-child`;
  - whether children have a `parent` field;
  - the `bd where --json` key that holds the workspace path, and whether
    the project root is its parent;
  - the exit code and output of `bd where` when there is no workspace (run
    it in an empty `<scratchpad>/nobeads`);
  - whether `~/.beads` is reported as a workspace when you run from `~`
    (check from `<scratchpad>/nobeads` with `HOME` unchanged).
- [ ] **Step 4:** Scrub personal fields (Global Constraints) and save the
  fixtures as `<scratchpad>/fixtures/*.txt` for the next tasks.  Commit
  the spec correction: `git commit -m "Correct beads facts from real bd
  output"`.

If export turns out unusable, for instance because it lacks dependencies,
the fallback is `bd list --all --json` plus `bd show --json` for the
candidates.  Record that in the spec, and Task 2's `bd_issues` keeps its
signature.

### Task 1: The `beads` link field

**Files:** Modify `src/nytid/cli/todo.nw`: the `TodoItem` fields
(~line 614), the front-matter builder (~9572), the `dict_or_unchanged`
table (~9944), the CSV export cell (~19221), and `<<collect metadata
fields>>` for show (~20850).  Tests go in `<<test functions>>` next to each
GitHub counterpart.

**Produces:** `TodoItem.beads: dict[str, str] | None = None`, with keys
`project` (an absolute path), `id`, and optionally `close_pending` (`"true"`).

- [ ] **Step 1: Write the failing tests**, modelled on
  `test_github_field_roundtrip` and its neighbours:

```python
def test_beads_field_roundtrip():
  item = TodoItem(id=1, title="T",
                  beads={"project": "/p", "id": "demo-a1"})
  restored = TodoItem.from_dict(item.to_dict())
  assert restored.beads == {"project": "/p", "id": "demo-a1"}

def test_beads_in_front_matter_and_back():
  # like test_github_field_roundtrip: build_item_metadata → render_yaml_block
  # → parse_yaml_block keeps beads; a non-dict value (beads: 5) applied via
  # the dict_or_unchanged table leaves the field None
  ...

def test_beads_csv_cell():
  # export cell is "demo-a1" for a linked item, "" otherwise
  ...

def test_show_lists_beads_link():
  # todo show prints a "Beads" field: "demo-a1 in /p"
  ...
```

- [ ] **Step 2:** Run `make -C src/nytid all && make -C tests all && cd
  tests && poetry run pytest test_clitodo.py -k beads -v`.  Expect FAIL.
- [ ] **Step 3:** Add the field, the `meta["beads"]` line, `"beads":
  ("beads", dict_or_unchanged)`, the CSV cell (`value.get("id", "")`), and
  the show field `("Beads", f"{b['id']} in {b['project']}")`.  Add a short
  prose paragraph saying why the link holds the project path: `bd` must run
  there.
- [ ] **Step 4:** Rerun.  Expect PASS.  Then run the whole of
  `test_clitodo.py` and expect no regressions (the CSV column list may need
  `"beads"` added where tests enumerate the columns).
- [ ] **Step 5:** Commit: `Add beads link field to todo items`.

### Task 2: `bd` helpers

**Files:** Modify `src/nytid/cli/todo.nw`.  Add a new `\section{Beads
Integration}` between `\section{GitHub Integration}` (~11374) and
`\section{Subcommands}` (~14047).  The code goes in `<<helpers>>` and
`<<constants>>`.

**Consumes:** the fixtures from Task 0.  **Produces:**
- `require_bd() -> None`: prints `Error: bd not found; install beads (bd)`
  and raises `typer.Exit(1)` when `shutil.which("bd")` is None.
- `run_bd(project: str, *args: str) -> str`: runs `["bd", *args]` in
  `project` and returns stdout.  Raises `RuntimeError(f"bd {args[0]}
  failed: {stderr.strip()}")` on non-zero exit.  An `OSError` (missing
  cwd or binary) propagates.
- `parse_bd_json(text: str)`: returns the payload, unwrapping
  `{"schema_version":…, "data": X}` to `X`.
- `bd_project_root(directory: str) -> str | None`: the absolute project
  root from `bd where --json` run in `directory`, or None when there is no
  workspace (as Task 0 established).
- `bd_issues(project: str) -> list[dict]`: issue records from `bd export`.
  It skips blank lines, `_schema` headers and records whose `_type` is not
  `"issue"`.
- `bead_parent_ids(issue: dict) -> set[str]`: the parent IDs from
  `parent-child` dependencies held by the issue (and `parent` if present).
- `top_level_beads(issues: list[dict]) -> list[dict]`: the actionable
  issues with no parent among *all* issues.  A child of a closed epic stays
  a child.
- `bd_close(project: str, bead_id: str) -> None`: runs `bd close <id>
  --reason "Done in nytid todo"`.
- `beads_key(item) -> tuple[str, str]`: `(project, id)`.

- [ ] **Step 1: Write the failing tests** with the recorded fixtures:

```python
def test_parse_bd_json_accepts_envelope():
  assert parse_bd_json('[{"id": "a"}]') == [{"id": "a"}]
  assert parse_bd_json(
    '{"schema_version": 1, "data": [{"id": "a"}]}') == [{"id": "a"}]

def test_bd_issues_skips_header_memory_and_blank(): ...
  # BD_EXPORT_JSONL + '{"_schema":"beads-jsonl/1"}' + memory line + ""
  # → only the issue records, ids as recorded

def test_top_level_beads_selects_actionable_roots():
  ids = {i["id"] for i in top_level_beads(issues_from_fixture)}
  assert ids == {E_ID, T_ID}   # not children, closed C, deferred D, message

def test_bd_project_root_from_subdirectory(): ...  # recorded where-json
def test_bd_project_root_none_without_workspace(): ...
def test_run_bd_raises_with_stderr():
  # returncode=1, stderr=BD_ERROR_STDERR → RuntimeError containing it
def test_require_bd_exits_when_missing():
  # patch shutil.which → None; typer.Exit(1)
```

- [ ] **Step 2:** Regenerate and run with `-k "bd_ or beads"`.  Expect FAIL.
- [ ] **Step 3:** Implement the signatures above.  The section prose
  explains why only top beads are imported (nytid is the overview, `bd` is
  the depth), why the data comes from `export` (it carries dependencies),
  and why the two allow-lists are what they are.
- [ ] **Step 4:** Rerun.  Expect PASS.  Mutation check: make
  `top_level_beads` ignore parents, and confirm the selection test fails;
  then revert.
- [ ] **Step 5:** Commit: `Add bd helpers for reading and closing beads`.

### Task 3: `import` as a group with `gh` and `bd`

**Files:** Modify `src/nytid/cli/todo.nw`: `<<import command>>`
(~37431, today's `import_github`), `<<compute age-based priorities>>`,
`<<commit the imported todos under the lock>>` (~37851), the 20 test
invocations `["import", "owner/repo", …]` and the prose and docstring
mentions of `todo import` (47 lines; keep the ones that are about
importing in general).  Also modify `src/nytid/cli/init.nw` (the examples
at ~2980–3052) and `~/.claude/skills/document-issues/SKILL.md:135`.

**Consumes:** Task 1's field and Task 2's helpers.  **Produces:**
- `import_cli = typer.Typer(no_args_is_help=True, help="Import work items
  from GitHub (gh) or beads (bd).")`, registered with
  `cli.add_typer(import_cli, name="import")`.
- `@import_cli.command(name="gh") def import_github(...)`: today's
  function with its signature and body unchanged.  Docstring examples
  become `nytid todo import gh …`.
- `@import_cli.command(name="bd") def import_beads(directory: str = ".",
  <<import metadata options>>, label, skip_priority, who)`.  `directory`
  has help "Directory inside the beads project (default: current)" and
  `~` is expanded.  The body runs `require_bd()`, then `project =
  bd_project_root(directory)`, which on None (or `OSError`) prints `Error:
  no beads project found from {directory}` and exits 1.  It then reuses
  the parent and discovered-from chunks, the beads creation, the shared
  commit chunk, and the receipts.
- `import_key(item) -> tuple | None`: `("github", *github_key(item))`,
  `("beads", *beads_key(item))`, or None.  The commit chunk's `stored`
  dict and its lookups use it, in place of `github_key`.
- The age spread is factored into `<<spread priorities over the ranked
  batch>>`.  It consumes `ranked`, a list of keys ordered from least to
  most important, and produces `priorities: dict[key, float | None]`.
  GitHub builds `ranked` from `createdAt`, with unchanged behaviour.
  Beads orders by `(-priority, created_at)`, so P0 and newer items rank
  highest.
- Each new beads todo has: `title`; `labels = inherited +
  [basename(project)] + label`; `created` from `created_at`, converted to
  local ISO time the way `github_time` does; `wd = resolved_wd or project`;
  `beads = {"project": project, "id": id}`; status `pending`; and the same
  deadline/estimate/env/command handling as GitHub.
- Receipts: imported `["ID", "Title", "Bead"]`, skipped `["Local",
  "Title", "Bead"]`, and then `Imported N items.`

- [ ] **Step 1: Move the GitHub command first (a refactor commit).**  Turn
  `import` into the group, make the existing command `gh`, and change the
  20 test invocations to `["import", "gh", "owner/repo", …]`.  Add:

```python
def test_import_bare_repo_form_is_gone(temp_todo_dir):
  result = runner.invoke(cli, ["import", "owner/repo"])
  assert result.exit_code == 2
  assert "No such command" in result.output

def test_import_without_subcommand_shows_help(temp_todo_dir):
  result = runner.invoke(cli, ["import"])
  assert "gh" in result.output and "bd" in result.output
```

  Regenerate.  Run the whole of `test_clitodo.py`, and all of it PASSES.
  Update the `init.nw` examples and the prose, then commit `Move GitHub
  import to todo import gh`.  Update the document-issues skill and commit
  that in `~/.claude/skills`.
- [ ] **Step 2: Write the failing beads tests.**  Patch `subprocess.run`
  with a side effect that returns the recorded `where`/`export` output by
  `args`, and patch `binary_search_priority` → `4.0`:

```python
def test_import_bd_imports_cwd_project(temp_todo_dir): ...
  # ["import", "bd", "--top-level"] → two todos (E, T), each
  # .beads == {"project": PROJECT, "id": ...}, .wd == PROJECT,
  # basename(PROJECT) in .labels; bd where ran with cwd "."

def test_import_bd_uses_given_dir(temp_todo_dir): ...
  # ["import", "bd", "/some/dir"] → bd where ran with cwd="/some/dir"

def test_import_bd_twice_skips_duplicates(temp_todo_dir): ...
  # second run: "Skipped 2 already imported.", no new todos

def test_import_bd_outside_project_errors(temp_todo_dir): ...
  # where reports no workspace → exit 1, "no beads project found"

def test_import_bd_missing_dir_errors(temp_todo_dir): ...
  # subprocess.run raises FileNotFoundError → exit 1, same message

def test_import_bd_skip_priority_orders_by_bead_priority(...): ...
  # P0 bead gets a higher nytid priority than a P2 bead

def test_import_bd_without_bd_exits(temp_todo_dir): ...
  # shutil.which → None → exit 1 "bd not found"

def test_import_bd_help_has_no_github_options(): ...
  # "--number" not in runner.invoke(cli, ["import", "bd", "--help"]).output
```

- [ ] **Step 3:** Regenerate and run with `-k import_bd`.  Expect FAIL.
- [ ] **Step 4:** Implement `import_key`, the factored spread, and
  `import_beads` with its creation and receipt chunks.  The prose explains
  the split: one subcommand per source, so each shows only its own options.
  A beads project is found from a directory, the way `git` finds a
  repository, so `DIR` is optional.
- [ ] **Step 5:** Run the whole of `test_clitodo.py`.  Expect it all to
  PASS.  Commit: `Import top-level beads with todo import bd`.

### Task 4: `done` closes the bead

**Files:** Modify `src/nytid/cli/todo.nw`: the `done` body (~29412) and a
new `<<close beads issue>>` chunk next to `<<close github issue>>`
(~30626).

**Consumes:** `bd_close`.  **Produces:** the `close_pending` flag that
Task 5 reads.

- [ ] **Step 1: Write the failing tests:**

```python
def test_done_closes_bead(temp_todo_dir): ...
  # bead-linked todo; done → subprocess args start ["bd", "close", ID],
  # cwd == PROJECT; output "Closed bead {ID}"; no close_pending stored

def test_done_marks_close_pending_on_bd_error(temp_todo_dir): ...
  # returncode=1, stderr=BD_ERROR_STDERR → status done, warning quotes
  # stderr, stored item.beads["close_pending"] == "true"

def test_done_survives_missing_project(temp_todo_dir): ...
  # subprocess.run raises FileNotFoundError → done, warning, flag set
```

- [ ] **Step 2:** Run with `-k done_ and bead`.  Expect FAIL.
- [ ] **Step 3:** Implement `<<close beads issue>>`.  On success print
  `  Closed bead {id} in {project}`.  On `RuntimeError`/`OSError` print the
  warning, then persist the flag with `mutate_todo_state`, setting
  `beads["close_pending"] = "true"` on the fresh item.  (`done` has already
  stored the state by then, so the flag needs its own locked write.)
- [ ] **Step 4:** Rerun.  Expect PASS, along with all GitHub `done` tests.
- [ ] **Step 5:** Commit: `Close the bead when its todo is done`.

### Task 5: `sync` keeps beads in step

**Files:** Modify `src/nytid/cli/todo.nw`: `<<sync command>>` (~39003),
`<<store the synced fields under the lock>>` (~39068), and the new chunks
`<<sync state with beads>>` and `<<sync title from beads>>`.

**Consumes:** `bd_issues`, `bd_close`, and the `close_pending` flag.

The rules, from the spec:

| todo | bead | action, message |
|---|---|---|
| not done | closed | `set_status(done, closed_at=closed_at)`, stop tracking; `#N marked done (closed in beads)` |
| done, `close_pending` | open | `bd_close`; on success drop the flag; `#N closed bead {id}` |
| done, no flag | open | status `pending`, `closed=None`; `#N reopened (bead {id} is open again)` |
| any | title differs | pull it; `#N title updated: old -> new` |

- [ ] **Step 1: Write the failing tests**, one per row, plus these:

```python
def test_sync_beads_runs_export_once_per_project(temp_todo_dir): ...
  # two todos in the same project → one "bd export" call
def test_sync_beads_warns_on_missing_project(temp_todo_dir): ...
  # FileNotFoundError → warning, other items still synced
def test_sync_beads_warns_on_missing_bead(temp_todo_dir): ...
def test_sync_reopen_clears_closed_in_store(temp_todo_dir): ...
  # the stored item after sync: status pending, closed None
def test_sync_github_only_never_calls_bd(temp_todo_dir): ...
```

- [ ] **Step 2:** Run with `-k sync`.  Expect FAIL.
- [ ] **Step 3:** In the loop, a todo with `item.beads` goes through the
  new chunks.  Its issues come from a per-run cache keyed by project, and
  a failed fetch warns once per project.  `require_gh()` runs only if there
  are GitHub-linked items to sync (and `require_bd()` likewise, with a
  warning instead of an exit).  In `store_synced`, `keep = ("closed",)`
  applies only when the sync itself didn't move the item away from `done`.
  Otherwise a reopen would keep a stale `closed`.  The `beads` dict change
  (the dropped flag) replays through `replay_item_edits` like any other
  field.  Check that it does.
- [ ] **Step 4:** Run the whole of `test_clitodo.py`.  Expect it all to
  PASS.  Mutation check: swap the two "done, open" rows, and confirm the
  tests fail; then revert.
- [ ] **Step 5:** Commit: `Sync todo status with beads both ways`.

### Task 6: Live drift test, docs, and full verification

**Files:** Modify `src/nytid/cli/todo.nw` (the live test), `README.md`,
`doc/abstract.tex` and `src/nytid/cli/init.nw` (`<<nytid description>>`),
the last three only if they list integrations (GitHub, Canvas…).

- [ ] **Step 1:** `test_beads_live_roundtrip(tmp_path)`, decorated with
  `@pytest.mark.skipif(shutil.which("bd") is None, ...)`.  It runs `git
  init` and `bd init --prefix live` in `tmp_path` (with `-c
  commit.gpgsign=false` wherever git commits), creates an epic, a child and
  a task, and asserts that `bd_project_root`, `bd_issues` and
  `top_level_beads` give the epic and the task.  It then runs `bd_close` on
  the task and checks that `bd_issues` shows it closed.
- [ ] **Step 2:** Run it with `bd` installed.  Expect PASS.
- [ ] **Step 3:** Update the three descriptions together if they list
  integrations.
- [ ] **Step 4:** Run `cd tests && make test`.  The whole suite must pass
  (report the counts).  Run `poetry run nytid todo import --help`, and the
  help must list `gh` and `bd`.
- [ ] **Step 5:** Run a manual end-to-end test with
  `NYTID_HOME=<scratchpad>/home` in `<scratchpad>/beadsproj`: `import bd`,
  `list`, `done`, then reopen in `bd` and `sync`.  Paste the outputs into
  the PR.
- [ ] **Step 6:** Clean doc build in the background: `make -C doc clean all
  LATEXFLAGS="-xelatex -shell-escape -interaction=nonstopmode"`.  Then
  check the PDF text for the new section.
- [ ] **Step 7:** Commit: `Document beads import and add live drift test`.

### Task 7: Pull request and independent review

- [ ] Push `beads-import` and open a PR whose body links the spec and
  includes the end-to-end transcript.  Dispatch an independent review
  subagent (the `review` skill).  Fix what it confirms.  The user merges
  and runs `make publish`.
