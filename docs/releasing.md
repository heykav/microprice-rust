# Releasing 0.2.0 to crates.io (needs the owner)

**Nothing has been published.** Version 0.1.0 of all five crates is on
crates.io, owned by `heykav` (checked 2026-12-11). A great deal has been added
since (CSV and LOBSTER ingestion, `evaluate-csv`, `evaluate-parquet`,
bootstrap comparisons, wall-clock horizons, model diagnostics), so this
branch prepares **0.2.0**. For a 0.x crate a minor bump is the safe choice
whenever the public API has grown or changed.

## What was prepared

- Workspace version and every internal dependency version set to `0.2.0`.
- docs.rs is asked to build `microprice-data` and `microprice-cli` with all
  features, so the Parquet code is documented.
- `microprice-python` is marked `publish = false` (it ships through maturin,
  not crates.io).
- Four yanked versions in `Cargo.lock` (serde, serde_core, serde_derive,
  pin-project-lite) moved to the current patch releases.
- `cargo publish --dry-run --workspace` packages and verifies all five
  crates in dependency order (core, data, calibration, eval, cli) and stops
  before uploading. Run on 2026-12-11 with Cargo 1.98, from a clean target
  directory.

Metadata already present before this branch: license, repository, homepage,
readme, keywords, categories, authors, descriptions.

## Steps for the owner

1. Review and merge the pull request.
2. On a fresh clone of `main`:

   ```bash
   cargo test --workspace --all-features
   ```

   ```bash
   cargo publish --dry-run --workspace
   ```

   If verification fails with "unresolved import" errors from an older
   copy of these crates, a stale build cache is being reused; retry with a
   fresh target directory:

   ```bash
   CARGO_TARGET_DIR=$(mktemp -d) cargo publish --dry-run --workspace
   ```

3. Log in with your own crates.io API token (never commit or paste it
   anywhere else):

   ```bash
   cargo login
   ```

4. Publish. Cargo 1.90 and later publish the whole workspace in dependency
   order:

   ```bash
   cargo publish --workspace
   ```

   On older Cargo, publish one at a time in this order: `microprice-core`,
   `microprice-data`, `microprice-calibration`, `microprice-eval`,
   `microprice-cli`.

5. Tag the release:

   ```bash
   git tag v0.2.0 && git push origin v0.2.0
   ```

6. Check that docs.rs built each crate (this can take a few minutes).

A crates.io publish cannot be undone, only yanked, so step 4 is the point of
no return.

## Known rough edges (not blockers)

- The README links to images under `docs/img/` with relative paths; those
  images will not show on the crates.io page. Switching to absolute GitHub
  URLs would fix it.
- No minimum supported Rust version is declared, because none has been
  measured.
