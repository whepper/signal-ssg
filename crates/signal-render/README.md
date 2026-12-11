# signal-ssg-render

Renderer abstraction and MiniJinja implementation for [Signal](https://whepper.github.io/signal-ssg/), a deterministic static site generator written in Rust.

`signal-ssg-render` provides the single rendering surface used by Signal's generators: the `Renderer` trait and `MiniJinjaRenderer`, which loads templates from in-memory strings only, enables HTML auto-escaping for `.html` templates, and exposes the loaded template set for conservative build invalidation. Rendering contexts are explicit `RenderContext` value bags — templates never touch the filesystem or the network. Optional HTML output minification is built in.

> Published under the `signal-ssg-*` names (see `signal-ssg-core`); the Rust library name is unchanged (`signal_render`).

## Usage

```toml
[dependencies]
signal-ssg-render = "1.2.2"
```

## Learn more

- API documentation: <https://docs.rs/signal-ssg-render>
- Template guide: <https://github.com/whepper/signal-ssg/blob/main/docs/templates.md>
- Architecture: <https://github.com/whepper/signal-ssg/blob/main/ARCHITECTURE.md>

## License

Apache-2.0. See <https://github.com/whepper/signal-ssg/blob/main/LICENSE>.
