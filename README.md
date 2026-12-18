# whisker-ls

whisker-ls is a language server for
[Sibe](https://github.com/sibe-lang/sibe). It handles `.sib` source files and
`sibe.gtt` manifests and implements the Language Server Protocol over stdio, so
it works with any editor that can start a language server as a subprocess.

It is written in Sibe and runs without the `sibe` compiler. The Visual Studio
Code extension that bundles it is
[sibe-vscode](https://github.com/sibe-lang/sibe-vscode).

## Features

- Diagnostics for syntax, types, null safety, and ownership. These include
  declaration syntax errors and warnings such as unnecessary trailing
  semicolons.
- Quick fixes for declaration syntax errors and for warnings with a mechanical
  fix.
- Completion for keywords, imports, local variables, struct fields, and
  methods.
- Hover with types, signatures, and doc comments.
- Go to definition and find references across workspace files and `std/`.
- Formatting.
- Rename across files.
- Semantic tokens and inlay hints.

Open documents are analyzed from memory, so diagnostics follow unsaved edits.
The parser recovers from syntax errors, so completion and hover keep working
on incomplete code.

Symbols for the standard library modules are built in. Setting the `SIBE_STD`
environment variable to the `std` directory of a Sibe checkout makes the
server index the module sources instead.

## Building

whisker-ls is built with the `sibe` compiler. On Windows:

```
cd whisker-ls
sibe build --release . -o ../whisker-ls.exe
```

On Linux and macOS, the equivalent output flag is `-o whisker-ls`.

The server reads JSON-RPC messages from stdin and writes responses to stdout.
Log output goes to stderr.

## Editor setup

The sibe-vscode extension starts the server automatically. For other editors,
configure the client to run the `whisker-ls` binary with no arguments for `.sib`
files.

## Layout

- `whisker-ls/sibe.gtt`: project manifest.
- `whisker-ls/src/main.sib`: JSON-RPC loop and request dispatch.
- `whisker-ls/src/syntax/`: lexer, parser, and formatter.
- `whisker-ls/src/analysis/`: type and ownership analysis and the workspace symbol index.
- `whisker-ls/src/support/`: in-memory document store and arena utilities.

## License

whisker-ls is distributed under the MIT license. See [LICENSE](LICENSE).
