# FINDINGS

Durable notes for future sessions: anything surprising, broken, or worked around while
building this app with mxcli. Append as you go — do not rewrite history.

**Environment**

| | |
|---|---|
| mxcli | `nightly-20260813-4b15694f` (built 2026-08-13T04:40:49Z) |
| Mendix | 11.13.0 |
| Platform | linux/amd64, Claude Code remote container |

---

## 2026-08-13 — bootstrap

### `mxcli new` + move-to-root collides with a pre-existing `.ai-context/`

`bootstrap-app.md` has you run `mxcli init --sync-skills` in the empty repo first (that
writes `.ai-context/skills/`), then create the app in a subfolder and
`mv <AppName>/* .` it up. But `mxcli new` writes its own `.ai-context/` too, and `mv` of
a directory onto an existing directory of the same name nests it instead of merging —
you would silently get `.ai-context/.ai-context/`.

Worked around by deleting the root `.ai-context/` before the move. Verified with
`diff -rq` first that the app's copy is a **superset**: same 65 skill files byte for
byte, plus `examples/` and `skills/widgets/` that `init --sync-skills` alone does not
write. So nothing was lost. Suggested fix for the skill: mention the collision, or have
`mv` merge.

### `init --sync-skills` in an empty repo writes no `.gitignore`

The seed prompt drops an ~86 MB `mxcli` at the repo root, and with no project yet there
is no `.gitignore` to keep it out of a commit — easy to commit by accident before
`mxcli new` runs. Wrote a one-line `/mxcli` ignore by hand; `mxcli new` later replaced
it with the full Mendix ignore file, which already covers `mxcli`, `mxcli.exe` and
`.mxcli/`. No lasting problem, just a gap between the two steps.

### `mxcli check` caught an AutoCreatedDate rename before it could bite (MDL022)

Drafted `NoteDate: AutoCreatedDate` on the Note entity. `check` warned that an
`AutoCreatedDate` attribute is renamed to the fixed system member `CreatedDate` on
write — the declared name is silently discarded, and a system member cannot be bound in
a widget, so the note date would have been invisible on the page. Split it into
`NoteDate: DateTime` (a plain attribute the user can see and edit) plus
`CreatedDate: AutoCreatedDate`. Worth running `check` on every script before `exec`.

### `--hub` needs port 8080 free — it starts its own runtime

`mxcli run --hub` is not an add-on to a running `run --local`; it boots its own runtime
and fails fast with "port 8080 (app) is already in use" if a local run holds it. Stop
the local run first. The preview URL is derived from app + git branch:
`https://contactmanagementapp-claude-mendix-app-provision-l28wnf.mxcli.org`, and it is
gated behind GitHub OAuth — `curl` gets a 302 to github.com/login/oauth and then 403;
a real browser signs in and reaches the app. A non-200 from curl here is not a broken
app.

### Everything else went clean

- `mxcli new ContactManagementApp --version 11.13.0 --theme signal` — OK, including its
  own first build to settle generated sources.
- `.claude/bootstrap-mxcli.sh` had the correct `MPR='ContactManagementApp.mpr'` after
  the move to root; no edit needed.
- `mxcli init --tool claude` — idempotent as documented.
- `mxcli run --local --setup --ensure-db` — MxBuild 11.13.0 was already cached in the
  image, Postgres started, database `contactmanagementapp` created for role `mendix`.
