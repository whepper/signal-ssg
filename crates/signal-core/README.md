# signal-ssg-core

Canonical immutable site model, identities, queries, and core diagnostics for [Signal](https://whepper.github.io/signal-ssg/), a deterministic static site generator written in Rust.

`signal-ssg-core` is the pure center of Signal. It owns `SiteModel`, content identities (`ContentId`, `SourceRef`, `Slug`, `Route`), semantic relationship queries, `ArtifactSpec`, configuration types, and the asset and social-image naming rules. It performs no filesystem or network I/O and depends on no Markdown or template engine, so a normalized site can be built, queried, and tested independently of any files on disk.

> This crate is published as `signal-ssg-core` because the plain `signal-core` name is taken on crates.io by an unrelated project. The Rust library name is unchanged: add the dependency as below and import `signal_core`.

## Usage

```toml
[dependencies]
signal-ssg-core = "1.2.3"
```

## Learn more

- API documentation: <https://docs.rs/signal-ssg-core>
- Architecture: <https://github.com/whepper/signal-ssg/blob/main/ARCHITECTURE.md>
- User guide: <https://github.com/whepper/signal-ssg/blob/main/docs/getting-started.md>

## License

Apache-2.0. See <https://github.com/whepper/signal-ssg/blob/main/LICENSE>.
