# signal-ssg-generators

Generator abstractions and projections for [Signal](https://whepper.github.io/signal-ssg/), a deterministic static site generator written in Rust.

`signal-ssg-generators` turns a normalized `SiteModel` into artifact specs: entry pages, section indexes, the homepage, topic/taxonomy pages, RSS feeds (main, section, taxonomy), sitemap, `robots.txt`, the themed 404 page, and the versioned search index. Generators are pure projections (`&SiteModel -> Vec<ArtifactSpec>`): they never mutate the model and never consume each other's rendered output.

> Published under the `signal-ssg-*` names (see `signal-ssg-core`); the Rust library name is unchanged (`signal_generators`).

## Usage

```toml
[dependencies]
signal-ssg-generators = "1.2.2"
```

## Learn more

- API documentation: <https://docs.rs/signal-ssg-generators>
- Feature guide: <https://github.com/whepper/signal-ssg/blob/main/docs/features.md>
- Architecture: <https://github.com/whepper/signal-ssg/blob/main/ARCHITECTURE.md>

## License

Apache-2.0. See <https://github.com/whepper/signal-ssg/blob/main/LICENSE>.
