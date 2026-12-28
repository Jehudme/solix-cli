# `solix_cli` API Reference

> **Package:** `solix_cli`  
> **Manifest Version:** `0.2.0` (`SolixCliInfo.VERSION` = `"0.1.0"` — see note below)  
> **Source Root:** [src/](file:///home/jehud/Projects/solix-cli/src/)  
> **License:** Apache-2.0

## Overview

`solix_cli` is a CLI11-inspired, pure, non-exiting command, subcommand, and argument parser library for Solix. It is designed to work identically for standalone command-line tools and embedded consoles (such as an in-game chat/command box): dispatching input never terminates the process or prints directly to stdout/stderr. Instead, `CommandApp.dispatch` and `CommandApp.dispatch_args` return a `CliResult` containing status flags, exit code, captured output/error buffers, and the populated `CommandContext`.

Key design characteristics:

- **Hybrid ordered-positional + flag-override binding:** Arguments default to positional (`is_positional = true`) and are filled in registration order. Supplying a flag (`--name`, `--name=value`, `-s`, `-sval`, or an alias) binds directly to that argument slot regardless of where it appears on the command line.
- **Fluent builders:** `Arg`, `ArgGroup`, `Command`, and `CommandApp` return `this` from configuration methods for chained construction.
- **Pure dispatch & structured results:** Handlers write output via `CommandContext.reply` / `reply_error`, which are copied onto `CliResult.output` / `CliResult.error` on success.
- **Zero-dependency core:** Only standard library types (`solix.collections.List`, `solix.core.String`, `solix.io.File`, `solix.io.Directory`) are imported.

> [!NOTE]
> `manifest.yaml` declares package version `"0.2.0"`, while [lib.slx](file:///home/jehud/Projects/solix-cli/src/lib.slx#L3-L5) defines `SolixCliInfo.VERSION = "0.1.0"`. Check which value you expect if you display the library version programmatically.

## Architecture

```mermaid
flowchart LR
    Input["Raw line or string[]"] --> App["CommandApp"]
    App -->|"prefix strip + tokenize"| Lexer["CliLexer"]
    Lexer -->|"LexResult.tokens"| App
    App -->|"find_command"| Cmd["Command (root / subcommands)"]
    Cmd -->|"schema"| Arg["Arg & ArgGroup"]
    Cmd -->|"binds & validates"| Ctx["CommandContext & CliMap"]
    Cmd -->|"invokes handler(ctx)"| Handler["User callback"]
    App -->|"returns"| Res["CliResult"]
    Cmd -->|"returns"| Res
```

### Dispatch Lifecycle

1. **Prefix & tokenization (`CommandApp.dispatch`):** Strips `command_prefix` if configured, then runs `CliLexer::tokenize`. Empty/null lines or unclosed quotes return `CliResult::failure(..., 2)`.
2. **App-level routing (`CommandApp.dispatch_internal`):** Handles empty token lists (calls `fallback_handler` if set, otherwise returns app help), global `--help`/`-h`/`help [cmd]`, and `--version`/`-v`/`version` (when `app_version` is non-empty). Looks up the first token by command name or alias, suggesting close matches via Levenshtein distance (max distance `2`).
3. **Subcommand recursion (`Command.parse_and_execute`):** If the first token matches a child subcommand (name or alias), delegates recursively with the remaining tokens and concatenated `full_path`.
4. **Token scanning:** Processes `--` (end-of-options sentinel), `--help`/`-h`, `--version`/`-v` (unless overridden by a user-defined flag), long flags (including `--no-<name>` negation and inline `--flag=val`), short flags and clusters (`-rvv`, `-oval`), negative numeric literals as positionals, and ordered positional slots.
5. **Defaults & validation:** Applies default values for unprovided args, initializes empty lists/maps, checks `subcommand_required`, required args, `conflicts_with`, `requires`, and `ArgGroup` constraints.
6. **Execution & return:** Calls `handler(ctx)` if assigned and returns `CliResult::success(full_path, ctx, did_execute)`.

## Module Index

| Module | Source | Key Public Types | Responsibility |
| :--- | :--- | :--- | :--- |
| [Types](file:///home/jehud/Projects/solix-cli/docs/api/Types.md) | [Types.slx](file:///home/jehud/Projects/solix-cli/src/Types.slx) | `ArgKind`, `ArgAction`, `PathCheck`, `ArgGroup`, `CliResult` | Core enums, argument grouping constraints, and structured dispatch results. |
| [Lexer](file:///home/jehud/Projects/solix-cli/docs/api/Lexer.md) | [Lexer.slx](file:///home/jehud/Projects/solix-cli/src/Lexer.slx) | `LexResult`, `KeyValueResult`, `CliLexer` | Shell-style quote-aware tokenizer, string utilities, typed value parsers, and Levenshtein fuzzy matcher. |
| [Arg](file:///home/jehud/Projects/solix-cli/docs/api/Arg.md) | [Arg.slx](file:///home/jehud/Projects/solix-cli/src/Arg.slx) | `Arg` | Argument specification, factory constructors, fluent validation/binding modifiers, and matching helpers. |
| [Command](file:///home/jehud/Projects/solix-cli/docs/api/Command.md) | [Command.slx](file:///home/jehud/Projects/solix-cli/src/Command.slx) | `Command` | Command/subcommand definitions, parsing engine, constraint validator, handler execution, and help renderer. |
| [CommandContext](file:///home/jehud/Projects/solix-cli/docs/api/CommandContext.md) | [CommandContext.slx](file:///home/jehud/Projects/solix-cli/src/CommandContext.slx) | `CliMapEntry`, `CliMap`, `ArgValueSlot`, `CommandContext` | Typed runtime storage for parsed argument values, extra positionals, and buffered output/error replies. |
| [CommandApp](file:///home/jehud/Projects/solix-cli/docs/api/CommandApp.md) | [CommandApp.slx](file:///home/jehud/Projects/solix-cli/src/CommandApp.slx) | `CommandApp` | Top-level application registry, prefix handling, dispatch entry points, tab completion, and app help rendering. |
| `lib` | [lib.slx](file:///home/jehud/Projects/solix-cli/src/lib.slx) | `SolixCliInfo` | Package metadata constant (`public static string VERSION = "0.1.0";`). |

## Package Metadata (`lib.slx`)

```solix
public class SolixCliInfo {
    public static string VERSION = "0.1.0";
}
```

- `SolixCliInfo.VERSION`: Static string constant holding `"0.1.0"`.

## Quick Start

```solix
import solix_cli.*;

CommandApp app = new CommandApp("tool")
    .about("Example CLI tool")
    .version("1.0.0")
    .register(
        new Command("greet")
            .add_alias("hi")
            .about("Greet a user")
            .arg(Arg::string_arg("name").short_name('n').required(true).help("Recipient name"))
            .arg(Arg::flag("loud").short_name('l').negatable(true).help("Uppercase style"))
            .on_execute((CommandContext ctx) => {
                string who = ctx.get_string("name");
                ctx.reply(ctx.get_bool("loud") ? "HELLO, " + who : "Hello, " + who);
            })
    );

CliResult res = app.dispatch("greet Alice -l");
if (res.ok && res.executed) {
    // res.output == "HELLO, Alice"
    // res.exit_code == 0
}
```
