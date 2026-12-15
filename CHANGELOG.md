# Changelog

All notable changes to Encephalon are documented here.

## [0.8.0] - 2026-12-15

### Changed

- Reads no longer reread, hash and validate every canonical record. While the size, mtime and ctime of every record, kind directory and referenced artifact still match the cache generation, a read reads and digest-checks only the records it returns. At 10,000 records a `list` takes about 35 ms instead of about 1.1 s.
- An add against a current cache validates the new record against cached graph and budget facts and appends one cache row, instead of rereading every record and rewriting the cache. At 10,000 records an add takes about 0.3 s instead of about 2.9 s. Any doubt falls back to full planning, so accepted and rejected inputs and their errors are unchanged.
- **Breaking:** Ordinary reads no longer prove the search and ordering rows against canonical data. A cache changed without touching canonical files is detected by `prepare`, by a rebuild or when a returned record fails its digest check.
- Raise the canonical corpus limits to 50,000 records, 128 MiB of record JSON, 50,000 entries per kind directory, 50,000 supersession edges and 10,000 artifact references. Result limits, the per-add `supersedes` limit and response budgets are unchanged. Releases up to 0.7.0 keep the old limits, so a corpus that grows past them cannot be read after a downgrade.
- Disposable cache schema 5 stores each record's digest, size and graph counts. Older caches rebuild automatically.
- **Breaking:** A repository that is moved, renamed or mounted at another path keeps working instead of failing with `CACHE_SCOPE_MISMATCH`. A cache belongs to the repository that contains it, so it is reused while its recorded canonical metadata matches and rebuilt otherwise. `CACHE_SCOPE_MISMATCH` stays in `EncephalonErrorCode` but is no longer returned. Using one cache at the same time from both sides of a VM or network file share, such as a host and a Docker Desktop container, is unsupported.

## [0.7.0] - 2026-10-26

### Added

- `validate --allow-divergent-heads` (and `validateRecords({ allowDivergentHeads: true })`) reports multiple active heads for one kind and subject under a new `warnings` list instead of failing, so parallel pull requests that each supersede or start the same subject can merge without breaking validation. Every other issue still fails, and default output is unchanged.

## [0.6.0] - 2026-10-23

### Changed

- **Breaking:** Encephalon now requires Node.js 24.22.1 or later. Earlier Node.js 24 releases contain a Brotli decoder out-of-bounds write (CVE-2026-111497), so `engines` and the runtime check move from 24.15.0. On an older Node.js, Encephalon fails with `UNSUPPORTED_RUNTIME`.
- Development uses Bun 1.4.4, and CI no longer runs on any Node.js release below 24.22.1.

## [0.5.0] - 2026-10-10

### Added

- `ENCEPHALON_DEBUG=1` makes the CLI print the error's stack, details and cause chain to stderr after the usual JSON error. Default output is unchanged, and the library API never reads the variable.

### Changed

- Keep reads, cache preparation, `init` and adds for other subjects working when a merge leaves one kind and subject with multiple active heads. `validate` still reports the conflict, an add to the conflicted subject must still supersede every head, and `VALIDATION_FAILED` details now include the conflicting `recordId` values.
- `init --refresh-baseline` now reports mixed generated and human baseline heads in `skippedConflicts` instead of failing, and leaves unrelated conflicts for an explicit resolver.
- Simplify canonical record publication to a staged write, hard link and directory flush, and remove staging leftovers with one bounded check-then-remove pass under the operation lock. Leftovers from earlier releases, including crash-quarantine names, are still removed.
- Use the SQLite operation gate as the only operation lock and drop the `operation.lock` directory and its candidate maintenance. 0.3 and 0.4 take the same gate, so sequential upgrade and downgrade keep their exclusion; a leftover `operation.lock` directory is removed when found. Concurrent mixed-version writers remain unsupported.

### Fixed

- The recovery action for a failed cache rebuild after an add now says not to retry the add, which has already committed.

### Verification and documentation

- Document that several `search` query arguments are joined with single spaces (put `--` before the query when any argument begins with a dash) and that `show` accepts a positional ID.
- Make Windows timing-dependent tests deterministic: process-tree termination waits for its descendant, and simulated concurrent changes stay observable regardless of file-time resolution, verified on a filesystem with 1-second file times.

## [0.4.0] - 2026-09-15

### Changed

- Reduce repeated canonical reads, validation passes and retained data during prepare, search and gather while preserving strict cache equivalence and bounded public operations.
- Generate compact search snippets from bounded record metadata. Payload-only terms still match; their snippets use a deterministic metadata fallback instead of reproducing payload text. Compact ranking values may change.
- Replace recursive source and language inventories with a shallow generated baseline covering package, package-manager, workspace, script, top-level and workflow facts. Existing baseline records remain valid; explicit refresh supersedes them append-only.
- Reduce the disposable search cache and rebuild older caches automatically on first use. No canonical record or artifact migration is required. Sequential downgrade to 0.3.0 rebuilds the disposable cache; concurrent mixed-version writers are unsupported.
- Share the API and CLI runtime and publish only public declarations. The synchronous API, Node.js 24.15.0 minimum and zero runtime dependencies remain unchanged; CLI help and version avoid loading repository runtime modules.
- Reuse one verified package candidate across CI consumers and keep historical compatibility checks on release and public-contract paths. Regression budgets and cross-platform correctness checks remain enforced.

### Fixed

- Recheck recovery-directory identity after native realpath failures so concurrent cleanup on Windows invalidates a changed observation while preserving stable errors and ownership checks.

### Verification and documentation

- Verify upgrade and downgrade against the pinned, actual published 0.3.0 package, including public API/CLI/declarations, result limits, durable records, artifacts, managed instructions, old-cache recovery and legacy baseline refresh.
- Keep the README focused on everyday usage and the contract on stable public boundaries; preserve historical designs and documentation as immutable Encephalon artifacts.
- Retain exact reviewed package bytes through successful merged-main CI and trusted artifact promotion. npm publication remains a manual, tarball-only maintainer step.

## [0.3.0] - 2026-08-27

### Added

- Added a published 0.2.0 compatibility harness covering API, CLI, declaration, independent-budget, and durable-state behaviour, including cache schema 1 to schema 2 to schema 1 upgrade and downgrade recovery.
- Added exact candidate tarball validation, digest reporting, retained CI artifacts, Node 24.15.0 and Node 26 candidate lanes, and a tarball-only publish dry run.

### Changed

- Raised and aligned full, compact, and gather result limits at a 1,000-result limit while preserving every input accepted by published 0.2.0.
- Made canonical reads, validation, and baseline generation consume one stable canonical or repository snapshot with bounded retries under concurrent change.
- Strengthened disposable-cache validation with exact schema and FTS projection checks, canonical-corpus fingerprints, single-pass reads, validated mutation snapshots, and deterministic bounded recovery.
- Added snapshot-local gather deduplication and Unicode-preserving literal search while retaining per-occurrence charging and stable public results.
- Isolated performance samples in fresh processes and replaced source-regex guards with schema-versioned behavioural, latency, phase, and memory evidence.

### Fixed

- Normalised negative-zero confidence and enforced payload budgets before avoidable descriptor and output allocation.
- Made partial initialisation progress actionable and bounded managed-instruction finalisation, operation-lock candidate discovery, recovery-marker reclamation, and mutable SQLite identity checks.
- Assigned record creation timestamps under the repository operation lock so new records and baseline batches remain strictly ordered after canonical history.

### Documentation

- Expanded the maintained contract and README with cache-recovery, stable-snapshot, initialisation-progress, compatibility-oracle, and exact-artifact release guidance.

## [0.2.0] - 2026-08-09

### Added

- Added bounded baseline scanning with deterministic directory ordering and symlink-safe traversal.
- Added package-manager evidence to baseline records instead of inferring npm from incomplete repository metadata.
- Added explicit request, response, corpus, cache, and performance budgets.
- Added package and publish-contract checks to CI, including inspection of the packed package.
- Added a replacement CLI parser and aligned generated TypeScript declarations with the supported Node.js runtime.

### Changed

- Made canonical record staging, publication, instruction-file writes, and post-commit recovery safer across filesystem failures.
- Made cache hydration and gather reads transactional, snapshot-consistent, and resilient to malformed disposable state.
- Made compact search avoid materialising full record JSON and removed persistent-style copying from hot scans.
- Centralised the package version and separated cache schema compatibility from diagnostic package metadata.
- Improved validation of record graphs, kind directories, artifact paths, Windows filename portability, and locale-independent ordering.

### Fixed

- Classified expected filesystem and SQLite environment failures separately from internal defects.
- Made committed add failures report the affected post-commit recovery phase explicitly.
- Made generated baseline refreshes converge on one canonical snapshot.
- Deflaked instruction replacement identity checks across supported platforms.

### Documentation

- Corrected README privacy and packaged-asset claims.
- Resolved implementation-plan drift and removed obsolete documentation surface.
- Added performance baselines and CI budgets for prepare, hydrate, search, and cache-size behaviour.

## [0.1.0]

- Initial release of the repository-local durable knowledge package.
