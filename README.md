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
