# Command

> **Package:** `solix_cli`  
> **Source:** [src/Command.slx](file:///home/jehud/Projects/solix-cli/src/Command.slx)

## Overview

`Command` represents a top-level command or nested subcommand. It owns its registered `Arg` definitions, child `Command` subcommands, `ArgGroup` constraints, and execution callback (`void(*)(CommandContext)`). It contains the full parsing engine, value validation, cross-argument constraint checks, Levenshtein error suggestions, and help text generator.

---

## Fields

| Field | Type | Default | Visibility | Description |
| :--- | :--- | :--- | :--- | :--- |
| `name` | `string` | `cmd_name` | `public` | Primary command name. |
| `about_text` | `string` | `""` | `public` | Short description shown in help output. |
| `version_text` | `string` | `""` | `public` | Optional command-specific version override. |
| `aliases` | `List<string>` | empty list | package | Alternate names matched by `matches_name`. |
| `args` | `List<Arg>` | empty list | package | Registered argument specifications (order determines positional slots). |
| `subcommands` | `List<Command>` | empty list | package | Nested subcommands. |
| `groups` | `List<ArgGroup>` | empty list | package | Cross-argument constraint groups. |
| `subcommand_required` | `bool` | `false` | `public` | When `true` and `subcommands.size() > 0`, fails if no subcommand is matched. |
| `allow_extra_positionals` | `bool` | `false` | `public` | When `true`, extra positional tokens are stored in `ctx.get_extra_positionals()` instead of failing. |
| `handler` | `void(*)(CommandContext)` | `null` | `public` | Callback executed after parsing and validation succeed. |

---

## Constructor

#### `public Command(string cmd_name)`
Creates a command with the given name and empty descriptions, argument list, subcommand list, group list, and `handler = null`.

---

## Builder Methods

All builder methods mutate the command and return `this`.

- `about(string description)` — Sets `about_text`.
- `version(string ver)` — Sets `version_text`.
- `add_alias(string alias_name)` — Appends an alias for this command.
- `arg(Arg argument)` — Registers an `Arg`. Its registration order determines positional binding order.
- `subcommand(Command child)` — Registers a nested `Command`.
- `group(ArgGroup grp)` — Registers an `ArgGroup`.
- `require_subcommand(bool is_required)` — Sets `subcommand_required`.
- `allow_extras(bool allowed)` — Sets `allow_extra_positionals`.
- `on_execute(void(*)(CommandContext) exec_handler)` — Sets the execution handler.

---

## Lookup Methods

- `public bool matches_name(string candidate)` — Returns `true` if `candidate` matches `name` or any alias.
- `public Command find_subcommand(string candidate)` — Returns the first matching child `Command`, or `null`.
- `public Arg find_arg_by_id(string arg_id)` — Returns the first `Arg` whose `id == arg_id`, or `null`.
- `public Arg find_by_long(string flag_name)` — Returns the first `Arg` matching `flag_name` (or its aliases), or `null`.
- `public Arg find_by_short(string flag_char)` — Returns the first `Arg` matching `flag_char`, or `null`.

---

## Parsing & Validation Behavior

`parse_and_execute` (package-visible) implements the full parsing state machine:

1. **Subcommand dispatch:** If `tokens[start_idx]` matches a child subcommand name or alias, delegates recursively. The child inherits `app_version` unless it defines its own `version_text`.
2. **End-of-options (`--`):** Everything after `--` is treated strictly as positional tokens.
3. **Built-in `--help` / `-h` and `--version` / `-v`:**
   - `--help` and `-h` always return `CliResult::help_result(...)` (before `--`).
   - `--version` and `-v` return `CliResult::version_result(...)` unless a user-registered `Arg` explicitly claims `--version` or `-v`, and a version string is available.
4. **Long flags (`--name`, `--name=value`, `--no-name`):**
   - Unknown flags trigger Levenshtein suggestions (max distance `2`).
   - Negated flags (`--no-<name>`) require `is_negatable == true`, reject inline `=value`, and set `bool_val = false`.
   - Value-taking flags reject missing values and duplicates (except `Append` and `MapPut`).
   - Non-value flags reject inline `=value` and duplicates (except `Count`).
5. **Short flags (`-s`, `-sval`, `-rvv`):**
   - If the first character is not a registered short flag and `CliLexer::is_numeric_token(tok)` is `true`, the token is treated as a negative numeric positional literal (e.g., `-12.5`).
   - Combined short clusters like `-rvv` are supported **only** when every flag in the cluster takes no value; otherwise returns an error.
   - A value-taking short flag accepts an attached value (`-p8080`) or the next token (`-p 8080`).
6. **Positional tokens:** Bind to the first `is_positional` argument that has not been explicitly set yet (or has `is_variadic == true`). If none remain:
   - If `subcommands.size() > 0 && idx == start_idx`, reports `"Unknown subcommand '...'"` with a Levenshtein suggestion (max distance `2`).
   - If `allow_extra_positionals` is `true`, appends to `ctx.extra_positionals`.
   - Otherwise fails with `"Unexpected argument '...'"`.
7. **Defaults & constraints:**
   - Unprovided args with `has_default` run through `apply_and_validate(..., is_explicit = false)`.
   - Unprovided `ListKind` / `MapKind` args without defaults have empty containers initialized.
   - Validates `is_required`, `conflicts_with` (both must be explicit), `requires` (satisfied if explicit, or if present via default and either not `FlagKind` or `bool_val == true`), and `ArgGroup` rules.
8. **Execution:** Invokes `handler(ctx)` if non-null, and returns `CliResult::success(full_path, ctx, did_execute)`.

All parse, validation, and constraint failures return `CliResult::failure(full_path, message, 2)`.

> [!WARNING]
> **Subcommand matching happens only at `start_idx`:** If a parent command expects a subcommand and a flag precedes it (e.g., `app cmd --verbose sub`), `sub` is parsed as a positional token on `cmd` rather than dispatching to the subcommand.

> [!NOTE]
> `Command.render_help` has a minor quirk in its source: lines for `takes_value()` and `is_positional` are appended carefully, and `default_value` is hidden for `Count` flags.

> [!TIP]
> You can safely define your own `-v` (e.g., verbose counter) or `--version` flag on a `Command`—the built-in version check automatically yields to your flag.

---

## Help Rendering

#### `public string render_help(string full_path)`
Generates formatted multi-line usage text including:
- `about_text` (if non-empty)
- `Usage: <full_path> [<COMMAND>] <req> [opt] [OPTIONS]`
- `Commands:` section listing subcommands, aliases, and `about_text`
- `Arguments & Options:` section listing short/long flags, aliases, `<value_name>`, `[pos N]`, `[required]`, `[default: ...]`, `[choices: a|b|c]`, and `help_text`.

Falls back to `this.name` if `full_path` is empty.

---

## Example

```solix
import solix_cli.*;

Command remote_add = new Command("add")
    .about("Add a remote")
    .arg(Arg::string_arg("name").required(true))
    .arg(Arg::string_arg("url").required(true))
    .on_execute((CommandContext ctx) => {
        ctx.reply("Added " + ctx.get_string("name") + " -> " + ctx.get_string("url"));
    });

Command remote = new Command("remote")
    .about("Manage remotes")
    .require_subcommand(true)
    .subcommand(remote_add);

string help = remote.render_help("git remote");
```
