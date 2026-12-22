# zed-knitout

[Knitout](https://textiles-lab.github.io/knitout/knitout.html) language support for the [Zed](https://zed.dev) editor: syntax highlighting, powered by [tree-sitter-knitout](https://github.com/andrewjensen/tree-sitter-knitout).

## Install

Until this is published to the Zed extension registry, install it as a dev extension:

1. Clone this repository.
2. In Zed, open the extensions page (`zed: extensions`).
3. Click **Install Dev Extension** and select the repository directory.

## Files

- `.knitout` — knitout files
- `.k` — knitout files (also claimed by other formats; see below)

### A note on `.k`

The `.k` suffix is used by several other languages (e.g. [K](https://code.kx.com/), [Koka](https://koka-lang.org/)). If you have another extension installed that claims `.k` and want `.k` files to open as Knitout, route them explicitly in your Zed settings:

```json
{
  "file_types": {
    "Knitout": ["knitout", "k"]
  }
}
```

## Development

Install the extension:

- Run `zed: extensions` on the command palette
- Click **Install Dev Extension**
- Select this repo

After changing queries under `languages/knitout/`, hit **Rebuild** on the extension.

The file in [examples/](./examples) covers the constructs the queries target and is handy for visual checking.

## License

MIT
