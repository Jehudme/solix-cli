# 05. Help, Suggestions & Tab Completion

> [!TIP]
> `solix-cli` generates formatted help screens, handles `--version`, suggests close matches for typos using Levenshtein distance, and computes tab-completion candidates.

## 1. Help & Version Output

Passing `-h` / `--help` (at app level or after any command/subcommand) or `-V` / `--version` (when configured via `.version(...)`) generates formatted output automatically without invoking command handlers:

```solix
string full_help = app.render_help();
```

Always check `res.ok && !res.executed` when printing help/version output versus running a command handler.

## 2. Typo Suggestions

When a user misspells a command or subcommand (for example `repo remtoe`), `CommandApp` compares the token against registered names and aliases using `CliLexer`'s Levenshtein distance helper and suggests the closest match in `res.error`.

## 3. Tab Completion

Call `app.complete(partial_input)` to retrieve completion candidates for shell scripts, TUIs, or interactive prompts:

```solix
string[] suggestions = app.complete("repo r");
```

> [!NOTE]
> `complete()` strips the configured `command_prefix` if present, and currently omits subcommand aliases and `--no-` negated flag forms.
