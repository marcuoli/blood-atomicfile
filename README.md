# blood-atomicfile

Atomic file publication for Blood 0.0.25. The import namespace is `atomicfile`. Licensed under UPL 1.0.

## Usage

```blood
atomicfile.write_text("settings.toml","port = 8123")?
```

publish accepts bytes. write_text accepts UTF-8. Both create a private sibling stage and default to no overwrite. A hard link publishes create-only data in one filesystem operation. Unsupported hard links fail closed. Pass true as the last argument to explicitly replace via AtomicFile.commit.

## Boundaries

Use application-controlled paths in trusted directories. Replacement has last-writer semantics. There is no destination fingerprint, transaction journal or power-loss guarantee. Never retry a replacement as a fallback for failed create-only publication.

## Reproduce the contract

Use the official [Blood toolchain](https://github.com/anomalyco/blood/releases/tag/v0.0.25).
From an isolated checkout run the following commands.

```sh
blood pkg fetch
blood check
blood lint
# Native only. The VM refuses real filesystem effects.
blood test
```

In a disposable copy, copy `probe.blood.txt` to `probe.blood`, then run
`blood build atomicfile.main -o probe` and
`./probe "$EMPTY_DIR/result"`. Use a new, private, empty directory for EMPTY_DIR. The probe exercises refusal and explicit replacement.
The expected output is `new`. The probe checks one shared behavior, not complete cross-language equivalence.

For consumers pin the reviewed Git commit of [blood-atomicfile](https://github.com/marcuoli/blood-atomicfile).
Inspect the capability and FFI declarations in package.blood and the transitive lock before granting access.
Review the compiler release notes, bundled documentation, upstream security advisories and lockfile changes together before upgrading.
