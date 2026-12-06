# Changelog

All notable changes are recorded here.

## [Unreleased]
## [0.1.1] - 2026-12-06


### Other

- bump thiserror from 2.0.19 to 2.0.20 in the rust-dependencies group ([#13](https://github.com/P4suta/restart-manager/pull/13))
- bump bitflags from 2.13.1 to 2.13.2 in the rust-dependencies group ([#16](https://github.com/P4suta/restart-manager/pull/16))
- *(secrets)* use scoped Doppler identities ([#25](https://github.com/P4suta/restart-manager/pull/25))
- refresh dependencies and focus routine validation ([#27](https://github.com/P4suta/restart-manager/pull/27))
- *(secrets)* sync protected release credentials ([#30](https://github.com/P4suta/restart-manager/pull/30))
- *(deps)* lock file maintenance ([#37](https://github.com/P4suta/restart-manager/pull/37))
- *(deps)* lock file maintenance ([#41](https://github.com/P4suta/restart-manager/pull/41))
- *(deps)* update all non-major dependencies ([#42](https://github.com/P4suta/restart-manager/pull/42))
- *(deps)* lock file maintenance ([#43](https://github.com/P4suta/restart-manager/pull/43))

## [0.1.0] - 2026-08-03

Initial release.

### Added

- Owned shutdown/restart recovery typestates with automatic Drop recovery.
- Portable public API and stable unsupported-platform errors.
- Application-side restart registration with an exclusive process lease.
- Optional Tokio facade with dedicated FIFO workers and coalescing progress.
- Operation-specific error kinds, raw HRESULT access, and post-operation reports.
- Compile-checked blocking and Tokio installer/update recipes.
- Release metadata, package-consumer, SBOM, provenance, and publication checks.
- Guarded Dependabot auto-merge for verified compatible dependency updates.
- Human-reviewed release-plz automation with environment-scoped App credentials.
- Concrete Tokio worker commands without boxed jobs, plus
  `tokio::AsyncOperationError<T>` for explicit optional-state recovery.
- Allocation-free OS-string validation, single-pass safe-layer path
  normalization, and malformed classification for invalid OS filter data.
- Concrete example and xtask error enums without boxed error values.
- REUSE 3.3 licensing metadata (`REUSE.toml` and `LICENSES/`), a `_typos.toml`,
  and a CI job that enforces both. Licensing and spelling were the two baseline
  gates the sibling Windows crates had and this one did not.
- `clippy::undocumented_unsafe_blocks` is denied workspace-wide, so
  CONTRIBUTING's "every `unsafe` block carries a specific safety justification"
  rule is machine-checked. The blocks it flagged were the hardening tests that
  fabricate malformed `RM_FILTER_INFO` records, which is exactly where the
  invariants most needed writing down.

### Known limitations

These are properties of the Windows Restart Manager itself, not of this crate.
They are the reason a caller may find the API less useful than its name
suggests, so they are stated up front rather than discovered in production.

- Restart only reaches services and applications that registered for restart
  through `RegisterApplicationRestart`. Everything else can be shut down but
  will not be brought back; a caller that needs guaranteed recovery must
  restart those processes itself.
- Windows allows at most 64 concurrent Restart Manager sessions machine-wide.
  Exhausting them yields `ErrorKind::SessionLimit`.
- Directories cannot be registered as resources.
- Forced shutdown is opt-in and can lose unsaved data in the target
  applications.
