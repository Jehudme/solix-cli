# CommandApp

> **Package:** `solix_cli`  
> **Source:** [src/CommandApp.slx](file:///home/jehud/Projects/solix-cli/src/CommandApp.slx)

## Overview

`CommandApp` is the top-level entry point for a CLI application or embedded command console. It manages a list of root `Command` entries, an optional command prefix (e.g., `"/"` for chat commands), app metadata (name, description, version), and an optional fallback handler invoked on empty input. It provides both string and `string[]` dispatch entry points, tab completion via `complete`, and app-level help rendering.

---

## Fields

| Field | Type | Default | Visibility | Description |
| :--- | :--- | :--- | :--- | :--- |
| `app_name` | `string` | `name` | `public` | Application name shown in help/version output and used as `command_path` for app-level results. |
| `app_about` | `string` | `""` | `public` | Application description shown in `render_help()`. |
| `app_version` | `string` | `""` | `public` | Application version string. Passed down to commands as the default version. |
| `command_prefix` | `string` | `""` | `public` | Required leading prefix for `dispatch(string line)` (e.g., `"/"`). |
| `commands` | `List<Command>` | empty list | package | Registered top-level commands. |
| `fallback_handler` | `void(*)(CommandContext)` | `null` | `public` | Handler invoked when dispatching an empty line/array. |

---

## Constructor

#### `public CommandApp(string name)`
Creates an application named `name` with empty metadata, no prefix, no commands, and `fallback_handler = null`.

---

## Configuration Methods

All configuration methods mutate the instance and return `this`.

- `about(string description)` — Sets `app_about`.
- `version(string ver)` — Sets `app_version`.
- `prefix(string pfx)` — Sets `command_prefix`.
- `register(Command cmd)` — Appends a root `Command`.
- `on_execute(void(*)(CommandContext) handler)` — Sets `fallback_handler` for empty input.

---

## Lookup & Dispatch Methods

### `public Command find_command(string candidate)`
Returns the first registered root `Command` matching `candidate` (by primary name or alias), or `null`.

### `public CliResult dispatch(string line)`
Parses and executes a raw command line string:
1. If `line == null`, returns `CliResult::failure(this.app_name, "Empty command input", 2)`.
2. If `command_prefix.length > 0`, verifies `CliLexer::starts_with(line, command_prefix)`; returns a failure (`exit_code = 2`) if missing, otherwise strips the prefix.
3. Calls `CliLexer::tokenize(input)`. Returns a failure (`exit_code = 2`) if quoting is malformed.
4. Delegates to `dispatch_internal(tokens, line)`.

### `public CliResult dispatch_args(string[] args)`
Dispatches a pre-tokenized argument array (such as OS `argv` after removing the executable name).
- **Skips** `command_prefix` checking and tokenization.
- Passes `""` as `raw_input` on the resulting `CommandContext`.
- Handles `null` safely (`CliLexer::array_to_list` returns an empty list).

### App-Level Routing Rules (`dispatch_internal`)

- **Empty tokens (`tokens.size() == 0`):** Calls `fallback_handler(ctx)` and returns `CliResult::success(app_name, ctx, true)` if set; otherwise returns `CliResult::help_result(app_name, render_help())`.
- **Global help:** If the first token is `"--help"`, `"-h"`, or `"help"`:
  - If a second token matches a registered command, returns that command's help (`target.render_help(target.name)`).
  - Otherwise returns `app.render_help()`.
- **Global version:** If the first token is `"--version"`, `"-v"`, or `"version"` and `app_version.length > 0`, returns `CliResult::version_result(app_name, app_name + " " + app_version)`.
- **Command lookup:** If no command matches, returns `CliResult::failure(app_name, "Unknown command '<tok>'...", 2)` with a Levenshtein `"Did you mean '<closest>'?"` suggestion (max distance `2`).
- **Command execution:** Calls `cmd.parse_and_execute(tokens, 1, cmd.name, raw_input, this.app_version)`.

---

## Tab Completion

### `public string[] complete(string partial_line)`
Returns candidate completions for an in-progress command line:
- Returns `new string[0]` if `partial_line == null` or tokenization fails (e.g., unclosed quote).
- Strips `command_prefix` if present (unlike `dispatch`, does **not** fail if the prefix is missing).
- **Root command level** (`tokens.length == 0`, or `tokens.length == 1` with no trailing whitespace): completes matching root command names and aliases.
- **Nested command level:** Walks down matching subcommands until the last incomplete token.
  - If the current stem starts with `"--"`, completes matching long flags and aliases on the active command (does not suggest `--no-` negated flags or `-s` short flags).
  - Otherwise completes matching child subcommand names (does not include subcommand aliases).

---

## Help Rendering

### `public string render_help()`
Formats the application help text:
- `<app_name>` (plus ` <app_version>` if non-empty)
- `<app_about>` (if non-empty)
- `Commands:` list with `<command_prefix><cmd.name>`, `(aliases: ...)`, and ` - <cmd.about_text>`.

---

## Pitfalls & Notes

> [!WARNING]
> `dispatch_args(string[] args)` does **not** check or strip `command_prefix`. Only `dispatch(string line)` enforces `command_prefix`.

> [!NOTE]
> `dispatch("help unknown_cmd")` silently falls back to the app-level help text instead of returning an error.

> [!NOTE]
> `complete` includes aliases for **root** commands and **long flags**, but only primary `name` for nested **subcommands**.

---

## Example

```solix
import solix_cli.*;

CommandApp app = new CommandApp("solixcube")
    .about("Voxel sandbox console")
    .version("1.0.0")
    .prefix("/")
    .register(
        new Command("time")
            .about("Inspect or change world time")
            .subcommand(
                new Command("set")
                    .arg(Arg::int_arg("ticks").range_int(0L, 24000L).required(true))
                    .on_execute((CommandContext ctx) => {
                        ctx.reply("Time set to " + ctx.get_int("ticks"));
                    })
            )
    );

string[] matches = app.complete("/ti");         // ["time"]
string[] sub_matches = app.complete("/time s"); // ["set"]
CliResult res = app.dispatch("/time set 6000"); // ok == true, output == "Time set to 6000"
```
