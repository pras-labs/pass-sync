# pass-sync design (step 1)

Goal: reconcile a KeePassXC kdbx, a Vaultwarden vault and a 1Password vault without data loss. Manual and offline: you feed the tool export files, it writes import files. The tool never talks to a provider.

## Constraints that shape everything

1. KeePassXC is canonical. When sources disagree, the kdbx side is the base and the others are spokes.
2. Imports into Vaultwarden (Bitwarden JSON/CSV) and 1Password (CSV/1PUX) add entries. They do not update or merge. So the tool can only emit *new* entries for those two. Changed entries go into a manual-edit report. KeePassXC import from CSV or XML also adds without merging (see open question 2), so all three targets get new-entries-only files.
3. Exports are plaintext secrets. The tool reads only from an explicit input directory, writes only to a new timestamped output directory, never overwrites input, and `.gitignore` blocks real exports. Fixtures are fake.
4. Never auto-delete. A delete is only ever proposed in the report.

## Canonical model (core fields only, v0)

`sync_id`, `title`, `username`, `password`, `url`, `notes`, `totp`, `path`, `vault`, `modified` (optional), plus `source` and `source_ref` (provider-side id) kept for the report, never written out.

Anything outside this set (attachments, custom fields, passkeys, cards, identities) is out of scope for v0. The tool must **detect and warn** when an input has such data, so it is never silently dropped.

## Identity

CSV exports from 1Password and KeePassXC cannot carry a custom `sync_id`. So identity is matched in this order:

1. `sync_id` if present (custom field/attribute, available from Bitwarden JSON and the kdbx XML export).
2. Fingerprint: lowercase `title` + registrable host of `url` + lowercase `username`.
3. Anything else is "unmatched" and goes to the report. Two entries with the same title but different hosts must not merge (fixture: `NAS Admin` x2).

An ambiguous match (one fingerprint hitting two entries on one side) is a hard stop for that entry, reported, not guessed.

## Conflict policy

Per matched entry, per field, comparing each spoke against the kdbx:

- Equal: nothing.
- Different: the kdbx value wins in the KeePassXC output. For a spoke, the entry is listed in the manual-edit report with old and new value. If a spoke has a strictly newer `modified` than the kdbx, the report flags it as "spoke newer, review", and the tool never overwrites the kdbx value.
- Present only in a spoke: proposed addition to the kdbx output and to the other spoke's add file.
- Present in kdbx but missing from a spoke: proposed addition to that spoke. Without a tombstone log we cannot tell "never synced" from "deleted there", so v0 treats it as an addition and says so in the report.

## Outputs per run

`out/<timestamp>/`: `keepassxc-add.*` (entries missing from the kdbx), `vaultwarden-add.json`, `1password-add-<vault>.csv` (one per target vault), and `report.md` (adds, changes needing manual edit, ambiguities, unsupported-data warnings). Each add file holds only entries missing in that target, so importing it cannot create duplicates of existing entries.

## Fixture: drift-01

Ten fake logins across `fixtures/drift-01/`. Expected result of a correct tool:

| Entry | Drift | Expected |
|---|---|---|
| GitHub | none (KeePassXC group `Dev`, no folder elsewhere) | nothing, location differs reported |
| AWS Console | password changed in Vaultwarden (newer) | report: spoke newer, review |
| Netflix | only in KeePassXC | add to Vaultwarden and 1Password |
| Demo Bank | only in Vaultwarden | add to kdbx and 1Password |
| Home Router | only in 1Password | add to kdbx and Vaultwarden |
| Mail | TOTP missing in 1Password | report change for 1Password |
| Wiki | notes changed in 1Password | report: spoke differs, review |
| Old Forum | missing from Vaultwarden | proposed add, flagged "deleted or never synced" |
| NAS Admin (x2) | same title, different hosts | stay separate |

## Folders, groups and vaults

The three stores organise entries differently, and this is where data silently gets lost, so location is handled explicitly.

| | Structure | Entry placement |
|---|---|---|
| KeePassXC | Nested groups, any depth, under a root group. Recycle Bin is just a group. | Exactly one group per entry |
| Vaultwarden | One personal vault per account. Folders are flat (a name like `Work/Cloud` is shown as nested by the clients, but it is one string). Organization collections are separate and out of scope. | At most one folder per entry |
| 1Password | Many vaults per account, each its own container. No folders. Tags can be nested with `/` (verify). | Exactly one vault per entry, plus tags |

Canonical location: `path`, an ordered list of group names from the kdbx XML export (the root group is dropped), plus `vault` for 1Password-sourced entries.

Mapping:

- KeePassXC to Vaultwarden: folder = `path` joined with `/`. Depth is kept as a name convention. Folder is empty for entries directly under root.
- Vaultwarden to KeePassXC: split the folder name on `/` into `path`. A real folder name containing `/` gets split. This is a known ambiguity, reported if a split would create a group that does not exist in the kdbx.
- KeePassXC to 1Password: vault is chosen from an explicit user mapping file (top-level group to vault name). Unmapped top-level groups go to a default vault named in the config. The rest of `path` becomes a nested tag. The tool writes one import file per target vault, because 1Password CSV import targets one vault per import.
- 1Password to KeePassXC: the vault name becomes the top-level group, tags are dropped from `path` and reported.

Rules that follow from this:

1. **Location is not a conflict field.** Import cannot move an existing entry. If the same entry sits in different locations in two stores, the report lists it as "location differs", and nothing is changed. Location is applied only when an entry is newly added.
2. **Identity ignores location.** The fingerprint is title + URL host + username. Identical entries in two 1Password vaults are an ambiguous match (duplicate), reported and not merged.
3. **Lost or flattened, always reported:** KeePassXC group depth beyond what a Vaultwarden folder name or 1Password tag can express, group icons and settings, entry history, expiry, attachments and custom attributes (except `sync_id`). Vaultwarden multi-folder is impossible, so nothing is lost there. 1Password tags and vault membership can have no equivalent in Vaultwarden beyond the folder name.
4. Recycle Bin contents are skipped by default and counted in the report.
5. Folders are never created in a spoke unless an added entry needs it, and no empty folder, group or vault is ever deleted.

## Decisions made (Pras, 2026-12-08)

- KeePassXC input is an **XML export** of the kdbx, which keeps UUIDs, nested groups and custom attributes. The tool never reads the kdbx itself or holds the master password. Output for KeePassXC is an XML or CSV file to import, not a kdbx.
- A spoke value newer than the kdbx is **reported only**, never applied.
- Language: Python for v0.

## Open questions (resolve in step 2)

1. **Format check.** The Bitwarden JSON fixture follows Bitwarden's documented import format. The KeePassXC and 1Password CSV columns are assumed from memory and are **not verified**. Export a throwaway entry from each real app and compare headers first. 1Password's page does not list the CSV columns, and says 1PUX is imported through the apps; whether you can pick an existing vault is not stated.
2. **KeePassXC import path.** With XML as the input format, confirm what KeePassXC can import back: its CSV import does not merge, so a new-entries-only file is needed, and merging a KeePassXC-produced XML may not be possible. The kdbx "Merge" needs a kdbx.
3. **1Password nested tags** and whether tag import via CSV works.
