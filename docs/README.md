# `solix-cli`

> [!TIP]
> CLI11-inspired command, subcommand, flag, and argument parser for Solix (`v0.2.0`). Start with the [User Guides](guide/README.md) or browse the [API Reference](api/README.md).

## Modules

- [`Types`](api/Types.md) — enums, `LexResult`, `CliResult`, and validation types
- [`Lexer`](api/Lexer.md) — quote/escape-aware tokenizer (`CliLexer`)
- [`Arg`](api/Arg.md) — fluent argument, flag, option, list, map, and validator builder
- [`Command`](api/Command.md) — command definitions, aliases, and nested subcommands
- [`CommandContext`](api/CommandContext.md) — parsed values and `reply(...)` output
- [`CommandApp`](api/CommandApp.md) — app registry, dispatch, help, suggestions, and tab completion
