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

### Everything else in bootstrap went clean

- `mxcli new ContactManagementApp --version 11.13.0 --theme signal` — OK, including its
  own first build to settle generated sources.
- `.claude/bootstrap-mxcli.sh` had the correct `MPR='ContactManagementApp.mpr'` after
  the move to root; no edit needed.
- `mxcli init --tool claude` — idempotent as documented.
- `mxcli run --local --setup --ensure-db` — MxBuild 11.13.0 was already cached in the
  image, Postgres started, database `contactmanagementapp` created for role `mendix`.

---

## 2026-08-13 — building the ContactManagement module

### `patterns-crud.md`'s Save pattern does not build — CE0111

The skill's documented Save microflow is:

```mdl
declare $IsValid boolean = true;
$IsValid = call microflow Module.VAL_Customer_Save($Customer = $Customer);
```

Copied verbatim, that fails MxBuild with **CE0111 "Duplicate variable name 'IsValid'"**
at the call activity: the Call activity introduces `$IsValid` itself, so the `declare`
ahead of it is a second declaration of the same name. Dropping the `declare` line and
assigning straight from the call builds clean. `patterns-crud.md` should lose that line
in both the Save and the Validation examples.

**`mxcli check` did not catch it** — it passed with 0 errors while `mx check` failed.
The two are not interchangeable: `check` validates MDL, `mx check` validates the model.
Run `~/.mxcli/mxbuild/<version>/modeler/mx check <app>.mpr` before calling anything done.

### `ALTER PAGE ... REPLACE` cannot reuse the replaced widget's names

`REPLACE cntAddress WITH { container cntAddress { dynamictext dtAddressLine … } }` fails
with *"duplicate widget name 'dtAddressLine': widget names must be unique within a
page"*. REPLACE builds the replacement widgets while the originals are still in the
page, so every reused name collides. `DROP WIDGET cntAddress;` followed by
`INSERT INTO lvAddresses { … }` in the same `ALTER PAGE` block does work — the drop is
applied first, freeing the names. Worth documenting in `alter-page.md`.

### Adjacent dynamictext widgets concatenate (MDL-WIDGET15) — check flags it, and it is right

Two sibling `dynamictext`s both render as inline `<span>`, so a note's title and body ran
together on one line. Setting the title to `rendermode: H4` (block-level) fixed it. The
same inline-vs-block trap hit the list rows: `dynamictext, actionbutton, actionbutton` as
siblings let a long address run underneath the buttons. Wrapping the buttons in their own
`container` (block-level `<div>`) put them on their own line. Verified by screenshot, not
just by check passing.

### Design properties are per widget type (MDL-WIDGET11)

`designproperties: ['Compact': on, 'Hover': on, 'Striped': on]` — the trio from
`overview-pages.md`'s DATAGRID example — is not valid on this datagrid. `check` listed
what the widget does accept: Align self, Hide on, Hover style, Row size, Spacing, Style.
Dropped them rather than guess at values.

### Browser verification without the devcontainer

`test-app.md` assumes the devcontainer's `playwright-cli` and
`/usr/local/bin/mx-headless-shell`. Neither exists in this cloud session, but Playwright
1.56.1 is installed globally and Chromium is at `/opt/pw-browsers`. Driving it directly
works:

```js
require('/opt/node22/lib/node_modules/playwright').chromium.launch({
  executablePath: '/opt/pw-browsers/chromium_headless_shell-1194/chrome-linux/headless_shell',
  headless: true,
})
```

Widgets are addressable by `.mx-name-<widgetName>`, which is exactly the name given in
the MDL — so the MDL doubles as the test selector list. The full flow (new contact → add
address → add note → save → row in grid) passed with no console errors, and `mxcli oql`
confirmed all three rows reached Postgres.

### Verified state at end of session

- `mx check ContactManagementApp.mpr` → **0 errors**.
- `mxcli lint` → 0 errors, 15 warnings, 16 info. The warnings are all SEC001 ("entity has
  no access rules") plus documentation/naming info on the untouched `MyFirstModule`.
  SEC001 is expected and correct to ignore here: project security is off by request.
- The local dev database holds one sample contact (Ada Lovelace, one address, one note)
  left over from the browser test. It is local only — nothing in git.
