# 03. In-Game Slash Commands & Autocomplete

> [!TIP]
> `solix-cli` is designed to power interactive consoles and game chat commands (like `solixcube`'s `/tp`, `/fly`, `/reload`) with prefix filtering, fuzzy typo suggestions, and tab completion.

## 1. Setting a Command Prefix

Call `.prefix("/")` on `CommandApp` so only lines beginning with `/` are dispatched as commands:

```solix
CommandApp app = new CommandApp("solixcube").prefix("/").version("1.0.0");
```

Inputs missing the prefix (such as `"tp 1 2 3"`) are cleanly rejected (`res.ok == false`) without running any handler.

## 2. Built-in Help, Fuzzy Suggestions & Completion

- **`--help` / `-h`** and **`--version` / `-V`** format readable usage summaries automatically.
- Unknown commands or subcommands suggest close matches via fuzzy string distance.
- Tab completion returns matching command names, aliases, subcommands, and flag names for the current input prefix.

## 3. Tokenizing Raw Input Lines Directly

If you need shell-style splitting without dispatching a command, call `CliLexer::tokenize(line)` directly:

```solix
LexResult lexed = CliLexer::tokenize("say \"hello world\" 'single quoted' a\\ b");
if (lexed.ok) {
    // lexed.tokens == ["say", "hello world", "single quoted", "a b"]
}
```

> [!WARNING]
> Unclosed single or double quotes cause `CliLexer::tokenize(...)` to return `lexed.ok == false` with a descriptive error — always check `lexed.ok` before reading `lexed.tokens`.

See [`Lexer`](../api/Lexer.md) and [`CommandApp`](../api/CommandApp.md) for complete API details.
