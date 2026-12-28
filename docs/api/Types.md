# Types

> **Package:** `solix_cli`  
> **Source:** [src/Types.slx](file:///home/jehud/Projects/solix-cli/src/Types.slx)

## Overview

`Types.slx` defines the core value types shared across the entire library:

- **`ArgKind`**, **`ArgAction`**, and **`PathCheck`** classify how an `Arg` is parsed, stored, and validated.
- **`ArgGroup`** expresses cross-argument constraints (mutual exclusion and/or require-one) registered on a `Command`.
- **`CliResult`** is the non-exiting return value produced by `CommandApp.dispatch`, `CommandApp.dispatch_args`, and internal `Command.parse_and_execute`.

---

## Enums

### `ArgKind`

```solix
public enum ArgKind
```

Identifies the semantic type and validation rules for an `Arg`.

| Variant | Parsed As | Context Storage Slot | Default Factory |
| :--- | :--- | :--- | :--- |
| `StringKind` | Raw string | `str_val` (`get_string`) | `Arg::string_arg` |
| `IntKind` | `int32` via `CliLexer::try_parse_int` | `int_val`, `long_val`, `str_val` | `Arg::int_arg` |
| `LongKind` | `int64` via `CliLexer::try_parse_long` | `long_val`, `str_val` | `Arg::long_arg` |
| `FloatKind` | `float64` via `CliLexer::try_parse_float` | `float_val`, `str_val` | `Arg::float_arg` |
| `BoolKind` | `bool` via `CliLexer::try_parse_bool` | `bool_val`, `str_val` | `Arg::bool_arg` |
| `FlagKind` | Boolean/count flag (typically no value) | `bool_val` and/or `count_val` | `Arg::flag`, `Arg::count_flag` |
| `PathKind` | Raw string with optional `File`/`Directory` & extension checks | `str_val` (`get_path` / `get_string`) | `Arg::path_arg` |
| `ListKind` | Repeated/delimited strings | `list_val` (`get_list`) | `Arg::list_arg` |
| `MapKind` | `KEY=VALUE` entries via `CliLexer::parse_key_value` | `map_val` (`get_map` / `get_map_value`) | `Arg::map_arg` |

### `ArgAction`

```solix
public enum ArgAction
```

Determines what happens when an `Arg` is matched on the command line (or initialized with a default).

| Variant | Consumes Value? | Behavior on Explicit Match | Behavior on Default (`is_explicit == false`) |
| :--- | :--- | :--- | :--- |
| `SetValue` | Yes | Parses value according to `ArgKind` and stores it. | Parses `default_val` according to `ArgKind`. |
| `SetTrue` | No | Sets `bool_val = true`. | Parses `default_val` as bool; falls back to `false` if unparseable. |
| `SetFalse` | No | Sets `bool_val = false`. | Parses `default_val` as bool; falls back to `true` if unparseable. |
| `Count` | No | Increments `count_val` by `1` and sets `bool_val = count_val > 0`. | Parses `default_val` as `int32`; falls back to `0` / `false`. |
| `Append` | Yes | Appends item (or split items if `has_delimiter`) to `list_val`. | Same as explicit if `has_default`; otherwise initializes empty list. |
| `MapPut` | Yes | Parses `KEY=VALUE` and inserts/overwrites in `map_val`. | Same as explicit if `has_default`; otherwise initializes empty `CliMap`. |

> [!NOTE]
> `Arg.takes_value()` returns `false` **only** for `SetTrue`, `SetFalse`, and `Count`. All other actions consume a token (or inline `=value`).

### `PathCheck`

```solix
public enum PathCheck
```

Controls filesystem existence checks performed on `ArgKind::PathKind` arguments inside `Command.validate_scalar_string`.

| Variant | Check Performed |
| :--- | :--- |
| `AnyPath` | No existence check (default). |
| `MustExist` | Fails unless `File::exists(raw_val) \|\| Directory::exists(raw_val)`. |
| `MustBeFile` | Fails unless `File::exists(raw_val)`. |
| `MustBeDirectory` | Fails unless `Directory::exists(raw_val)`. |

---

## `ArgGroup`

```solix
public class ArgGroup
```

Defines a named group of argument IDs checked during `Command.validate_constraints`.

### Fields

| Field | Type | Default | Visibility | Description |
| :--- | :--- | :--- | :--- | :--- |
| `name` | `string` | `group_name` | `public` | Human-readable group name used in error messages. |
| `member_ids` | `List<string>` | empty list | package | IDs of member `Arg` entries belonging to the group. |
| `mutually_exclusive` | `bool` | `true` | `public` | When `true`, providing more than one member explicitly fails validation. |
| `required_one` | `bool` | `false` | `public` | When `true`, at least one member must be provided explicitly. |

### Constructor

#### `public ArgGroup(string group_name)`
Creates a new mutually exclusive, optional group named `group_name`.

### Public Methods

#### `public ArgGroup add(string arg_id)`
Appends `arg_id` to `member_ids` and returns `this`.
- **Note:** Does not check for duplicates or verify that `arg_id` exists on the `Command`.

#### `public ArgGroup exclusive(bool is_exclusive)`
Sets `mutually_exclusive` and returns `this`.

#### `public ArgGroup require_one(bool is_required)`
Sets `required_one` and returns `this`.

> [!WARNING]
> Group validation checks **`ctx.was_explicit(member_id)`**, not `ctx.has(member_id)`. Default values do **not** trigger mutual exclusion and do **not** satisfy `require_one(true)`.

---

## `CliResult`

```solix
public class CliResult
```

Encapsulates the outcome of dispatching a command without calling process exit.

### Fields

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `ok` | `bool` | `true` | `true` on success, help, or version; `false` on any parse/lex/validation/dispatch error. |
| `executed` | `bool` | `false` | `true` only when a command (or fallback) handler was actually invoked. |
| `help_shown` | `bool` | `false` | `true` when help text was rendered instead of executing a handler. |
| `version_shown` | `bool` | `false` | `true` when version text was rendered instead of executing a handler. |
| `command_path` | `string` | `""` | Space-separated resolved command path (e.g., `"git commit"`), or `app_name` for app-level results. |
| `output` | `string` | `""` | Help text, version string, or `ctx.get_output()` captured during execution. |
| `error` | `string` | `""` | Failure reason, or `ctx.get_error_output()` captured during execution. |
| `exit_code` | `int32` | `0` | `0` for success/help/version; `2` for library parse, validation, and dispatch failures. |
| `context` | `CommandContext` | `null` | Populated `CommandContext` for `success(...)` results; `null` for help, version, and failure results. |

### Constructor

#### `public CliResult()`
Initializes all boolean flags as shown above (`ok = true`, others `false`), strings to `""`, `exit_code = 0`, and `context = null`.

### Static Factory Methods

#### `public static CliResult success(string cmd_path, CommandContext ctx, bool did_execute)`
Creates a successful result (`ok = true`, `exit_code = 0`) with `executed = did_execute`, `command_path = cmd_path`, and `context = ctx`. If `ctx != null`, copies `ctx.get_output()` into `output` and `ctx.get_error_output()` into `error`.

#### `public static CliResult help_result(string cmd_path, string help_text)`
Creates a help result (`ok = true`, `help_shown = true`, `exit_code = 0`) with `command_path = cmd_path` and `output = help_text`.

#### `public static CliResult version_result(string cmd_path, string version_text)`
Creates a version result (`ok = true`, `version_shown = true`, `exit_code = 0`) with `command_path = cmd_path` and `output = version_text`.

#### `public static CliResult failure(string cmd_path, string error_message, int32 code)`
Creates a failure result (`ok = false`) with `command_path = cmd_path`, `error = error_message`, and `exit_code = code`.

> [!TIP]
> Check `res.help_shown` and `res.version_shown` separately from `res.executed`: both set `res.ok = true` and `res.exit_code = 0`, but neither runs a command handler.

---

## Example

```solix
import solix_cli.*;

ArgGroup format_group = new ArgGroup("output-format")
    .add("json")
    .add("yaml")
    .exclusive(true)
    .require_one(true);

Command cmd = new Command("export")
    .arg(Arg::flag("json").help("Emit JSON"))
    .arg(Arg::flag("yaml").help("Emit YAML"))
    .group(format_group);

// In dispatch result handling:
// if (!res.ok) { /* inspect res.error and res.exit_code (2) */ }
// else if (res.help_shown || res.version_shown) { /* display res.output */ }
// else if (res.executed) { /* display res.output / res.error */ }
```
