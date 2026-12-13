# Signal — deterministic static site generator

Signal is a deterministic static site generator written in Rust. Write content in Markdown, define the site with templates and a small TOML configuration, and Signal turns it into a completely static website: content is normalized into an owned site model before anything is generated, and discovery, ordering, routes, and manifests are stable across builds.

This crate (`signal-ssg`) provides the `signal` command-line binary plus the `signal_cli` library: configuration loading, filesystem discovery, the shared build pipeline, image derivatives and social cards, incremental manifest-based reuse, and the `build`, `check`, `serve`, `explain`, and `inspect` commands.

## Install

From crates.io (installs the `signal` binary):

```sh
cargo install signal-ssg
```

Or download a prebuilt binary for Linux, macOS, or Windows from [GitHub Releases](https://github.com/whepper/signal-ssg/releases).

As a library dependency:

```toml
[dependencies]
signal-ssg = "1.2.3"
```

## Quick start

```sh
signal build --root my-site --out dist
signal check --root my-site
signal serve --root my-site --out dist
```

A site is a `signal.toml` plus `content/`, `templates/`, and `static/` directories. See the guides below for the full configuration and content model.

## Learn more

- Project site: <https://whepper.github.io/signal-ssg/>
- Getting started: <https://github.com/whepper/signal-ssg/blob/main/docs/getting-started.md>
- Configuration: <https://github.com/whepper/signal-ssg/blob/main/docs/configuration.md>
- Features: <https://github.com/whepper/signal-ssg/blob/main/docs/features.md>
- Architecture: <https://github.com/whepper/signal-ssg/blob/main/ARCHITECTURE.md>
- API documentation: <https://docs.rs/signal-ssg>

## License

Apache-2.0. See <https://github.com/whepper/signal-ssg/blob/main/LICENSE>.
