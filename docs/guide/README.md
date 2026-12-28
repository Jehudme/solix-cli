# User Guides

Step-by-step tutorials for building general-purpose command-line tools (and optional interactive consoles) with `solix-cli`. For exhaustive method contracts, edge cases, and callouts, see the [API Reference](../api/README.md).

| # | Guide | What You Learn |
| :--- | :--- | :--- |
| 01 | [01. Getting Started](01_getting_started.md) | `manifest.yaml` setup, standard OS CLI with `dispatch_args`, and `CliResult` |
| 02 | [02. Arguments, Flags & Options](02_arguments_and_types.md) | Typed getters, short clusters, counts, negation, `--flag=val`, negative numbers, and `--` |
| 03 | [03. Subcommands & Aliases](03_subcommands_and_aliases.md) | Nested `git`/`cargo`-style subcommands, aliases, and `require_subcommand` |
| 04 | [04. Lists, Maps & Validation Rules](04_lists_maps_and_validation.md) | `list_arg`, `variadic`, `map_arg`, choices, ranges, `PathCheck`, `ArgGroup`, `conflicts_with`/`requires` |
| 05 | [05. Help, Suggestions & Tab Completion](05_help_suggestions_and_completion.md) | Auto `--help`/`--version`, Levenshtein typo suggestions, and `complete()` |
| 06 | [06. Interactive Consoles & `CliLexer`](06_interactive_and_custom_prefix.md) | Optional `prefix("/")` REPL/console mode and standalone quote-aware tokenizing |
