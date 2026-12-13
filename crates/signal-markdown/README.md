# signal-ssg-markdown

Markdown and front-matter parsing with an owned derived representation for [Signal](https://whepper.github.io/signal-ssg/), a deterministic static site generator written in Rust.

`signal-ssg-markdown` is the Comrak boundary of Signal's pipeline. It parses Markdown and YAML/TOML front matter into `signal_core` content entries and an owned `RenderedBody` (HTML, extracted headings and links, plain text), so no Comrak arena types leak into the site model. Author raw HTML is detached at parse time; headings gain fragment ids in the same pass that records them.

> Published under the `signal-ssg-*` names (see `signal-ssg-core`); the Rust library name is unchanged (`signal_markdown`).

## Usage

```toml
[dependencies]
signal-ssg-markdown = "1.2.3"
```

## Learn more

- API documentation: <https://docs.rs/signal-ssg-markdown>
- Content guide: <https://github.com/whepper/signal-ssg/blob/main/docs/content.md>
- Architecture: <https://github.com/whepper/signal-ssg/blob/main/ARCHITECTURE.md>

## License

Apache-2.0. See <https://github.com/whepper/signal-ssg/blob/main/LICENSE>.
