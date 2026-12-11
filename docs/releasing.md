# Releasing Signal

One `v*` tag publishes two things:

- prebuilt binaries to GitHub Releases (`.github/workflows/release.yml`), and
- the five crates below to crates.io (`.github/workflows/publish.yml`), using
  crates.io Trusted Publishing (GitHub Actions OIDC). There is no long-lived
  `CARGO_REGISTRY_TOKEN` secret; the workflow exchanges a short-lived OIDC
  token per run.

## Published crates

All five crates share the workspace version and publish together in
dependency order:

| Directory             | Crate                | Rust library name |
| --------------------- | -------------------- | ----------------- |
| `crates/signal-core`       | `signal-ssg-core`       | `signal_core`        |
| `crates/signal-markdown`   | `signal-ssg-markdown`   | `signal_markdown`    |
| `crates/signal-render`     | `signal-ssg-render`     | `signal_render`      |
| `crates/signal-generators` | `signal-ssg-generators` | `signal_generators`  |
| `crates/signal-cli`        | `signal-ssg`            | `signal_cli`         |

The published names carry the `signal-ssg` prefix because the plain
`signal-core` name is already taken on crates.io by an unrelated project.
Library target names are unchanged, so `use signal_core::...` and friends do
not change; only dependency declarations naming the packages do. The binary
installed by `cargo install signal-ssg` is `signal`.

Publication must happen in the table's order: the three middle crates require
`signal-ssg-core` from the registry, and `signal-ssg` requires all four. The
workflow waits for each version to appear in the Cargo sparse index before
publishing a dependent.

## Version bump checklist

Bump every pin of the previous version, then verify nothing unintended
remains:

- `Cargo.toml`: `[workspace.package] version` and the four internal
  dependency `version` values.
- `README.md`: the version line under the logo and the “Current status”
  paragraph.
- `docs/releases/<new-version>.md`: new release notes (keep older files as
  history).
- `docs/getting-started.md`: the example release tag.
- `website/content/docs/getting-started.md`: the `signal --version` output.
- `crates/signal-cli/tests/fixtures/sample-site/expected-manifest.json`: the
  frozen `engine_version`.
- `crates/*/README.md`: the dependency version snippets (`"<version>"`).

```sh
grep -rn "<previous-version>" Cargo.toml README.md docs/getting-started.md \
  website/content/docs/getting-started.md crates/*/README.md
cargo fmt --check
cargo test --workspace
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

The generation `behavior_version` (`signal_cli::manifest`) only changes when
output-generating behavior changes; metadata-only releases do not bump it.
See [Architecture](../ARCHITECTURE.md) §16 for the inventory and bump rule.

## First release only: manual bootstrap publish

Trusted Publishing can only be configured for a crate that already exists on
crates.io, so the **first** version of each crate is published by hand from a
local checkout, using a crates.io API token kept on your machine (never in
the repository or CI secrets):

1. Create an API token under crates.io → Account Settings → API Tokens with
   the `publish-new` scope checked (a `publish-update`-only or
   crate-restricted token fails with `403 Forbidden: this token does not
   have the required permissions`), then `cargo login`.
2. From a clean checkout of the release commit, publish in dependency order:

   ```sh
   cargo publish --locked -p signal-ssg-core
   # wait until the version is visible in the sparse index, e.g.
   # https://index.crates.io/si/gn/signal-ssg-core lists the new version
   cargo publish --locked -p signal-ssg-markdown
   cargo publish --locked -p signal-ssg-render
   cargo publish --locked -p signal-ssg-generators
   cargo publish --locked -p signal-ssg
   ```

   Each `cargo publish` runs an isolated verification build against the
   registry. If a dependent fails with a resolution error, the index has not
   caught up yet: wait a minute and retry the same command.
3. Configure Trusted Publishing per crate (next section), verify a tagged
   release publishes through the workflow, then revoke the bootstrap token
   if you do not need it for other API operations.

## One-time Trusted Publishing configuration

For **each** crate (`signal-ssg-core`, `signal-ssg-markdown`,
`signal-ssg-render`, `signal-ssg-generators`, `signal-ssg`), open
<https://crates.io/crates/signal-ssg-core/settings> (substituting the crate
name) → Trusted Publishing → Add, and configure a GitHub Actions publisher:

| Field              | Value          |
| ------------------ | -------------- |
| Repository owner   | `whepper`      |
| Repository name    | `signal-ssg`   |
| Workflow filename  | `publish.yml`  |
| Environment name   | `crates-io`    |

Then create the matching GitHub environment: repository Settings →
Environments → New environment → `crates-io`. Protection rules (required
reviewers, tag restrictions) are optional; the name must match exactly.

## Subsequent releases

Merge the bump, push the tag, and both workflows run:

```sh
git tag v<version>
git push origin v<version>
```

The publish workflow is safe to re-run after a partial failure: each crate is
probed against the crates.io API and skipped only when the published version
is not yanked and byte-identical (SHA-256) to the artifact packaged from the
tag. Any other state — different content, yanked version, API error, or a
dependent published without its dependencies — fails loudly instead of
publishing or skipping. Yanked crates.io versions are immutable and cannot
be re-published under the same number; fix forward with a new version.

After the release, smoke-test the result:

```sh
cargo install signal-ssg
signal --version
```

and check the crates.io pages and docs.rs builds for all five crates.
