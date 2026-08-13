# ContactManagementApp

A Mendix app developed with [mxcli](https://github.com/mendixlabs/mxcli). This file is
the brief: it is what a future session — with none of the original conversation — reads
to know what is being built.

## What the app is for

> "managing personal contacts, address info, and multiple notes per contact"

A personal contact manager. Single user, used to keep track of my own contacts.

## What it keeps track of

> "It keeps track of my contacts."

- **Contact** — the person.
- **Address** — address info belonging to a contact.
- **Note** — multiple notes per contact.

## Who logs in

> "Just me logging in, so no security."

One user only. Project security is off — no user roles, no access rules.

## Build settings

| | |
|---|---|
| Mendix version | 11.13.0 |
| Theme | `signal` (light, high contrast) |
| Project file | `ContactManagementApp.mpr` (repo root) |
| Database | PostgreSQL `contactmanagementapp`, local, provisioned by `--ensure-db` |

## What is built

Everything lives in the **`ContactManagement`** module. (`MyFirstModule` ships with the
blank template and is left untouched and empty.)

**Domain model**

- `Contact` — FirstName, LastName (required), Email, Phone, Mobile, Company, JobTitle,
  Birthday, IsFavorite, CreatedDate, ChangedDate.
- `Address` — addresstype (Home/Work/Other), Street, HouseNumber, PostalCode, City,
  Country. `Address_Contact` → Contact, cascade delete.
- `Note` — Title, Body, NoteDate, CreatedDate. `Note_Contact` → Contact, cascade delete.

Deleting a contact takes its addresses and notes with it.

**Pages** — `Contact_Overview` (home: grid with per-column filters, New/Open/Delete),
`Contact_NewEdit` (details left, addresses and notes right), `Address_NewEdit` and
`Note_NewEdit` (popups).

**Microflows** — `ACT_Contact_Save` / `VAL_Contact_Save` (validate then commit),
`ACT_Address_New` and `ACT_Note_New` (commit the contact, then create the child linked
to it, then open its popup — a child can only be associated with a contact that exists).

**The MDL that built it** is in `mdl/`, numbered in execution order. Replaying
`01` → `02` → `03` against a blank app reproduces the current model:

```bash
for f in mdl/*.mdl; do ./mxcli check "$f" -p ContactManagementApp.mpr && \
                       ./mxcli exec  "$f" -p ContactManagementApp.mpr; done
```

Verified: `mx check` reports 0 errors, and the full flow (new contact → add address →
add note → save → row appears in the grid) was driven in a real browser with the data
confirmed in Postgres via `mxcli oql`.

## Working on it

The `mxcli` binary is git-ignored (~86 MB). `.claude/bootstrap-mxcli.sh` refetches it
on SessionStart, syncs `.ai-context/skills/` to that binary, and runs
`run --local --setup --ensure-db`, so a fresh clone boots without any manual steps.

```bash
./mxcli run --local -p ContactManagementApp.mpr --watch --screenshot  # warm dev loop
./mxcli exec change.mdl -p ContactManagementApp.mpr                   # edit the model
./mxcli check change.mdl -p ContactManagementApp.mpr                  # validate first
```

See `AGENTS.md` for the command reference and `.ai-context/skills/` for the MDL guides
(`run-local.md` for the dev loop, `mdl-entities.md` and `create-page.md` for the model).
