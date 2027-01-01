# Introduction

<p align="center">
  <img src="./assets/rafiki.svg" alt="rafiki" width="400"/>
</p>

`rafiki` is a set of developer tools for [Monkey C], the language used to build
apps for [Garmin] devices with the Connect IQ SDK. Everything ships as a single
command line tool:

- `rafiki fmt` formats your code.
- `rafiki lint` finds common mistakes and can fix many of them for you.
- `rafiki server` brings both into your editor as a language server.
- `rafiki coverage` shows which functions your unit tests run.

## Why it exists

Monkey C has been around since 2014, but there's no official formatter or
linter. The Connect IQ SDK comes with a compiler with optional type checking,
and a language server for code navigation. Those are closed source, so they
can't be extended with what's missing.

This project is an attempt to build the missing tools natively and from the
ground up. It has its own parser for the whole language, and the formatter,
linter and language server all work on the same syntax tree. They're
[fast](formatter/prettier#speed) and work out of the box with sensible defaults,
so there's little to configure. See [Design principles](design) for the
reasoning behind them.

[ruff] and [rustfmt] are big inspirations, among other tools. The lint rules
pick up ideas from linters for many different languages.

The SDK already has a language server with code navigation and completion, so
that wasn't part of the original goal and isn't supported yet. For now, `rafiki`
is meant to run [next to it](lsp).

## Other formatters, linters and coverage tools

There are many tools for Connect IQ development, like editor plugins and build
scripts. These are the ones that overlap with what `rafiki` does:

- [Prettier with its Monkey C plugin][prettier-plugin-monkeyc] is the
  established formatter for Monkey C. It has an advanced parser of its own and
  uses [Prettier] to lay out the code. The
  [VS Code extension][prettier-extension] built around it also has an optimizer,
  its own type checking and code navigation, which work well together with
  `rafiki`. See [Differences from Prettier](formatter/prettier) for how the
  formatting compares.
- [vscode-monkey-c] is a small syntax highlighting extension with experimental
  formatting. It rewrites Monkey C to look like C#, runs `clang-format` and
  rewrites the result back. The rewrites are text replacements that also apply
  inside strings and comments, so formatting isn't guaranteed to keep the code
  the same.

## Related projects

`rafiki` is one part of a wider goal to improve the developer experience for
everyone building for Garmin devices. These projects share that goal:

- [rafiki-vscode] is the VS Code extension for `rafiki`.
- [garmin-monkeyc.nvim] is a Neovim port of Garmin's VS Code extension.
- [monkeyc-optimizer.nvim] adds optimized builds to garmin-monkeyc.nvim, using
  the optimizer from Prettier Monkey C.
- [tree-sitter-monkey-c] is a Tree-sitter grammar for Monkey C.
- [awesome-garmin] is a list of apps and tools for Garmin devices, and the place
  to look for other kinds of tools.

## Status

The tools are usable today, but nothing is stable yet. Output and settings can
still change between versions, so pin the version you install. See
[Getting started](getting-started) for how.

## Feedback

Bug reports and ideas are welcome, whether it's a formatting choice you
disagree with, a lint rule you'd like or something that doesn't work. Please
open an [issue] on GitHub.

## Disclaimer

This is an independent project, not affiliated with or endorsed by Garmin.
Garmin, Connect IQ and Monkey C are trademarks of Garmin Ltd. or its
subsidiaries.

[Garmin]: https://www.garmin.com/
[Monkey C]: https://developer.garmin.com/connect-iq/monkey-c/
[Prettier]: https://prettier.io/
[awesome-garmin]: https://github.com/bombsimon/awesome-garmin
[garmin-monkeyc.nvim]: https://github.com/bombsimon/garmin-monkeyc.nvim
[issue]: https://github.com/bombsimon/rafiki/issues/new
[monkeyc-optimizer.nvim]: https://github.com/bombsimon/monkeyc-optimizer.nvim
[prettier-extension]: https://marketplace.visualstudio.com/items?itemName=markw65.prettier-extension-monkeyc
[prettier-plugin-monkeyc]: https://github.com/markw65/prettier-plugin-monkeyc
[rafiki-vscode]: https://github.com/bombsimon/rafiki-vscode
[ruff]: https://github.com/astral-sh/ruff
[rustfmt]: https://github.com/rust-lang/rustfmt
[tree-sitter-monkey-c]: https://github.com/bombsimon/tree-sitter-monkey-c
[vscode-monkey-c]: https://github.com/ghisguth/vscode-monkey-c
