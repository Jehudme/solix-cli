# 06. Interactive Consoles & `CliLexer`

> [!TIP]
> In addition to standard OS CLI apps (`dispatch_args`), `solix-cli` can parse single-line commands inside REPLs, admin shells, debug consoles, or chat/game commands using `.prefix(...)` and `dispatch(string)`.

## 1. Prefix-Gated Command Dispatch

```solix
CommandApp console = new CommandApp("admin")
    .prefix("/")
    .version("1.0.0");

console.register(
    new Command("status")
        .about("Show service status")
        .on_execute((CommandContext ctx) => {
            ctx.reply("status: healthy");
        })
);

CliResult ok_res = console.dispatch("/status");   // executed
CliResult skipped = console.dispatch("status");  // rejected: missing "/" prefix
```

## 2. Standalone Tokenizing with `CliLexer`

Use `CliLexer::tokenize(line)` whenever you need quote- and escape-aware splitting without running a `CommandApp`:

```solix
LexResult lexed = CliLexer::tokenize("copy \"my file.txt\" 'backup dir' a\\ b");
if (lexed.ok) {
    // ["copy", "my file.txt", "backup dir", "a b"]
}
```

Supported syntax:
- Double quotes (`"..."`) with escape sequences (`\n`, `\t`, `\"`, `\\`, etc.)
- Single quotes (`'...'`)
- Backslash-escaped spaces (`a\ b`)
- Empty quoted strings (`""`)

> [!WARNING]
> Unclosed single or double quotes return `lexed.ok == false` with a descriptive error message — always check `lexed.ok` before accessing `lexed.tokens`.
