# Why this fork exists

This is a fork of [groue/GRDB.swift](https://github.com/groue/GRDB.swift) that
builds GRDB against **SQLCipher** instead of the system SQLite, so Whelk's event
log is encrypted at rest on every platform rather than relying on iOS Data
Protection (inert on macOS without an entitlement) or on the user having
FileVault on.

## The whole diff

Upstream ships the SQLCipher wiring **commented out** in `Package.swift`, with a
note in its README: *"To use SQLCipher with the Swift Package Manager, you must
fork GRDB and modify Package.swift."* This fork is that modification and nothing
else:

- uncomment the `SQLCipher.swift` package dependency and the
  `SQLITE_HAS_CODEC` / `SQLCipher` defines
- delete the `GRDBSQLite` library product and system-library target
- add the `GRDBSQLCipher` target
- point the `GRDB` target at SQLCipher instead of system SQLite

**No GRDB source is modified.** Keeping the diff to one manifest file is
deliberate: it is what makes rebasing onto a new upstream release mechanical
rather than a merge exercise.

## Keeping up with upstream

GRDB holds all of Whelk's conversation data, so falling behind on its releases
is a real risk, not a housekeeping one. Whelk's CI watches this repository's
upstream for new tags and opens an issue when one appears.

To take a new upstream release:

```sh
git fetch upstream --tags
git checkout -b whelk-sqlcipher-<version> <upstream-tag>
# re-apply the four edits above to Package.swift
git push origin whelk-sqlcipher-<version>
```

Then point `WhelkKit/Package.swift` at the new branch and run `swift test`.

## Branch

`whelk-sqlcipher` — branched from `v7.11.1`, the version Whelk had pinned before
this fork existed.
