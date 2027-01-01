# Bibo grammar

TextMate grammar for the [Bibo programming language](https://github.com/axdeshwid/bibo),
used by the Bibo VS Code extension and prepared for
[github/linguist](https://github.com/github-linguist/linguist).

- **Scope name:** `source.bibo`
- **File extension:** `.bibo`
- **Grammar file:** [`bibo.tmLanguage.json`](bibo.tmLanguage.json)
- **License:** MIT (see [`LICENSE`](LICENSE))

The grammar highlights comments (`#` and `//`), single, double, triple-quoted
and f-strings, numbers, `true`/`false`/`null`, keywords including `raise`,
built-in functions (including the v2.2 test helpers), module members, function
calls and operators.

The grammar tracks Bibo 2.12.0 and highlights power assignment (`**=`) alongside exponentiation (`**`).

## Use in VS Code

The grammar is bundled with the Bibo VS Code extension (`tools/vscode/` in the
main repository). To use it in another TextMate-compatible editor, copy
`bibo.tmLanguage.json` and associate the `source.bibo` scope with `.bibo` files.

## Use with github/linguist

When the Bibo language reaches the usage requirements in
[github/linguist's contributing guide](https://github.com/github-linguist/linguist/blob/main/CONTRIBUTING.md),
this repository is intended to be added with:

```bash
script/add-grammar https://github.com/axdeshwid/bibo-grammar
```

The corresponding `languages.yml` entry and PR draft are maintained in the
main repository at
[`docs/linguist-submission.md`](https://github.com/axdeshwid/bibo/blob/main/docs/linguist-submission.md).

## License

MIT. See `LICENSE`.
