# pass-sync design (step 1)

Goal: reconcile a KeePassXC kdbx, a Vaultwarden vault and a 1Password vault without data loss. Manual and offline: you feed the tool export files, it writes import files. The tool never talks to a provider.

## Constraints that shape everything

1. KeePassXC is canonical. When sources disagree, the kdbx side is the base and the others are spokes.
2. Imports into Vaultwarden (Bitwarden JSON/CSV) and 1Password (CSV/1PUX) add entries. They do not update or merge. So the tool can only emit *new* entries for those two. Changed entries go into a manual-edit report. KeePassXC is different: "Merge from database" matches by UUID and keeps history, so for KeePassXC we emit a kdbx/KDBX-importable file and let KeePassXC do the merge.
3. Exports are plaintext secrets. The tool reads only from an explicit input directory, writes only to a new timestamped output directory, never overwrites input, and `.gitignore` blocks real exports. Fixtures are fake.
4. Never auto-delete. A delete is only ever proposed in the report.

## Canonical model (core fields only, v0)

`sync_id`, `title`, `username`, `password`, `url`, `notes`, `totp`, `modified` (optional), plus `source` and `source_ref` (provider-side id) kept for the report, never written out.

Anything outside this set (attachments, custom fields, passkeys, cards, identities, folders/tags) is out of scope for v0. The tool must **detect and warn** when an input has such data, so it is never silently dropped.

## Identity

CSV exports from 1Password and KeePassXC cannot carry a custom `sync_id`. So identity is matched in this order:

1. `sync_id` if present (custom field/attribute, available from Bitwarden JSON and a direct kdbx or XML read).
2. Fingerprint: lowercase `title` + registrable host of `url` + lowercase `username`.
3. Anything else is "unmatched" and goes to the report. Two entries with the same title but different hosts must not merge (fixture: `NAS Admin` x2).

An ambiguous match (one fingerprint hitting two entries on one side) is a hard stop for that entry, reported, not guessed.

## Conflict policy

Per matched entry, per field, comparing each spoke against the kdbx:

- Equal: nothing.
- Different: the kdbx value wins in the KeePassXC output. For a spoke, the entry is listed in the manual-edit report with old and new value. If a spoke has a strictly newer `modified` than the kdbx, the report flags it as "spoke newer, review", but the tool does not overwrite the kdbx on its own. (Open question below.)
- Present only in a spoke: proposed addition to the kdbx output and to the other spoke's add file.
- Present in kdbx but missing from a spoke: proposed addition to that spoke. Without a tombstone log we cannot tell "never synced" from "deleted there", so v0 treats it as an addition and says so in the report.

## Outputs per run

`out/<timestamp>/`: `keepassxc-merge.*` (entries to merge into the kdbx), `vaultwarden-add.json`, `1password-add.csv`, and `report.md` (adds, changes needing manual edit, ambiguities, unsupported-data warnings). Each add file holds only entries missing in that target, so importing it cannot create duplicates of existing entries.

## Fixture: drift-01

Ten fake logins across `fixtures/drift-01/`. Expected result of a correct tool:

| Entry | Drift | Expected |
|---|---|---|
| GitHub | none | nothing |
| AWS Console | password changed in Vaultwarden (newer) | report: spoke newer, review |
| Netflix | only in KeePassXC | add to Vaultwarden and 1Password |
| Demo Bank | only in Vaultwarden | add to kdbx and 1Password |
| Home Router | only in 1Password | add to kdbx and Vaultwarden |
| Mail | TOTP missing in 1Password | report change for 1Password |
| Wiki | notes changed in 1Password | report: spoke differs, review |
| Old Forum | missing from Vaultwarden | proposed add, flagged "deleted or never synced" |
| NAS Admin (x2) | same title, different hosts | stay separate |

## Open questions (resolve in step 2)

1. **Format check.** The Bitwarden JSON fixture follows Bitwarden's documented import format. The KeePassXC and 1Password CSV columns are assumed from memory and are **not verified**. Export a throwaway entry from each real app and compare headers first. 1Password's page does not list the CSV columns, and says 1PUX is imported through the apps; whether you can pick an existing vault is not stated.
2. **KeePassXC input.** CSV export drops custom attributes. Reading the kdbx directly (pykeepass) keeps `sync_id` and UUIDs and is safer than CSV, but it means the tool holds your master password. Your call: direct kdbx read, or XML export.
3. **Spoke newer than kdbx.** Report only (current), or let the spoke value win automatically? Report only is safer and costs you a manual edit.
4. Language is Python for v0 (pykeepass, plain JSON/CSV).
