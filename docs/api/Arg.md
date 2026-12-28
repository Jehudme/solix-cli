# Arg

> **Package:** `solix_cli`  
> **Source:** [src/Arg.slx](file:///home/jehud/Projects/solix-cli/src/Arg.slx)

## Overview

`Arg` describes a single positional argument, option, flag, counter, list, or key-value map belonging to a `Command`. It holds binding metadata (name, short/long flags, aliases, positional vs. flag-only, variadic, delimiter), value type (`ArgKind`), behavior (`ArgAction`), and validation rules (required, choices, numeric ranges, path checks, extension, length bounds, conflicts, dependencies, and custom validator callback).

All builder methods mutate the instance and return `this` for fluent chaining.

---

## Fields

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | `arg_id` | Unique lookup key used in `CommandContext`, `conflicts_with`, `requires`, and `ArgGroup`. |
| `long_flag` | `string` | `arg_id` | Long option name (without leading `--`). |
| `short_flag` | `string` | `""` | Short option name (without leading `-`). |
| `aliases` | `List<string>` | empty list | Additional long flag names (package-visible). |
| `help_text` | `string` | `""` | Description shown in `Command.render_help`. |
| `value_name_text` | `string` | `arg_id` | Placeholder label shown in help output (e.g., `<PORT>`). |
| `kind` | `ArgKind` | `arg_kind` | Semantic value type. |
| `action_kind` | `ArgAction` | `SetValue` | Action performed when matched. |
| `is_required` | `bool` | `false` | Whether the argument must be present (explicitly or via default). |
| `has_default` | `bool` | `false` | Whether `default_val` is applied if omitted. |
| `default_val` | `string` | `""` | Raw default string parsed through `apply_and_validate`. |
| `is_positional` | `bool` | `true` | Whether the argument can fill an ordered positional slot. |
| `is_negatable` | `bool` | `false` | Enables `--no-<long_flag>` to set `bool_val = false`. |
| `is_variadic` | `bool` | `false` | Allows a positional slot to accept multiple consecutive values. |
| `has_delimiter` | `bool` | `false` | Splits `ListKind` raw values by `list_delimiter`. |
| `list_delimiter` | `char` | `','` | Delimiter used when `has_delimiter` is `true`. |
| `allowed_choices` | `List<string>` | empty list | Whitelist of raw string values (package-visible). |
| `has_int_range` / `min_int` / `max_int` | `bool` / `int64` / `int64` | `false` / `0L` / `0L` | Inclusive range bounds for `IntKind` and `LongKind`. |
| `has_float_range` / `min_float` / `max_float` | `bool` / `float64` / `float64` | `false` / `0.0` / `0.0` | Inclusive range bounds for `FloatKind`. |
| `path_mode` | `PathCheck` | `AnyPath` | Filesystem check for `PathKind`. |
| `required_extension` | `string` | `""` | Required suffix for `PathKind` (checked via `CliLexer::ends_with`). |
| `has_min_len` / `min_length` | `bool` / `int32` | `false` / `0` | Minimum string length for `StringKind`, `PathKind`, and `ListKind` items. |
| `has_max_len` / `max_length` | `bool` / `int32` | `false` / `0` | Maximum string length for `StringKind`, `PathKind`, and `ListKind` items. |
| `conflict_ids` | `List<string>` | empty list | IDs that cannot be explicitly combined with this arg (package-visible). |
| `require_ids` | `List<string>` | empty list | IDs required when this arg is explicitly provided (package-visible). |
| `custom_validator` | `string(*)(string)` | `null` | Callback returning `""` if valid or an error message if invalid. |

---

## Constructor & Static Factories

### `public Arg(string arg_id, ArgKind arg_kind)`
Creates a positional `Arg` with `long_flag = arg_id`, `value_name_text = arg_id`, `action_kind = ArgAction::SetValue`, and no defaults or constraints.

| Factory Method | Kind | Key Preset Overrides |
| :--- | :--- | :--- |
| `Arg::string_arg(string arg_id)` | `StringKind` | Constructor defaults (`is_positional = true`). |
| `Arg::int_arg(string arg_id)` | `IntKind` | Constructor defaults. |
| `Arg::long_arg(string arg_id)` | `LongKind` | Constructor defaults. |
| `Arg::float_arg(string arg_id)` | `FloatKind` | Constructor defaults. |
| `Arg::bool_arg(string arg_id)` | `BoolKind` | Constructor defaults (takes a value like `true`/`false`/`yes`/`no`/`1`/`0`). |
| `Arg::flag(string arg_id)` | `FlagKind` | `action_kind = SetTrue`, `is_positional = false`, `has_default = true`, `default_val = "false"`. |
| `Arg::count_flag(string arg_id)` | `FlagKind` | `action_kind = Count`, `is_positional = false`, `has_default = true`, `default_val = "0"`. |
| `Arg::path_arg(string arg_id)` | `PathKind` | Constructor defaults. |
| `Arg::list_arg(string arg_id)` | `ListKind` | `action_kind = Append`. |
| `Arg::map_arg(string arg_id)` | `MapKind` | `action_kind = MapPut`, `is_positional = false`, `value_name_text = "KEY=VALUE"`. |

---

## Builder Methods

All methods below return `this` (`Arg`).

### Naming & Metadata

- `short_name(char ch)` — Sets `short_flag` to the single-character string for `ch`.
- `short_str(string ch_str)` — Sets `short_flag` directly.
- `long_name(string flag_name)` — Overrides `long_flag` (defaults to `id`).
- `add_alias(string alias_name)` — Appends an alias matched by `matches_long` and included in help and completion.
- `help(string text)` — Sets `help_text`.
- `value_name(string label)` — Overrides the `<label>` placeholder in help output.

### Binding & Parsing Behavior

- `required(bool flag_required)` — Marks the argument required/optional.
- `default_value(string val)` — Sets `has_default = true` and `default_val = val`.
- `positional(bool allowed)` — Controls whether the argument accepts ordered positional tokens.
- `flag_only()` — Shorthand for `positional(false)`.
- `negatable(bool allowed)` — Allows `--no-<long_flag>` to set `bool_val = false` and mark the slot explicit.
- `variadic(bool enabled)` — Allows a positional argument to keep consuming positional tokens instead of filling only once.
- `delimiter(char delim)` — Enables splitting `ListKind` values on `delim` (sets `has_delimiter = true`).
- `action(ArgAction act)` — Overrides `action_kind`.

### Validation & Constraints

- `choice(string option)` — Adds a single allowed value.
- `choices(string[] options)` — Appends all values in `options` to `allowed_choices`.
- `range_int(int64 min_val, int64 max_val)` — Sets inclusive bounds for `IntKind` and `LongKind`.
- `range_float(float64 min_val, float64 max_val)` — Sets inclusive bounds for `FloatKind`.
- `path_check(PathCheck mode)` — Sets `path_mode`.
- `exists()` — Shorthand for `path_check(PathCheck::MustExist)`.
- `is_file()` — Shorthand for `path_check(PathCheck::MustBeFile)`.
- `is_dir()` — Shorthand for `path_check(PathCheck::MustBeDirectory)`.
- `extension(string ext)` — Sets `required_extension` (exact suffix match; include the leading dot, e.g., `".slx"`).
- `min_len(int32 min_chars)` — Sets minimum string length (`has_min_len = true`).
- `max_len(int32 max_chars)` — Sets maximum string length (`has_max_len = true`).
- `non_empty()` — Sets `has_min_len = true` and raises `min_length` to at least `1`.
- `conflicts_with(string other_id)` — Fails validation if both this arg and `other_id` are explicitly provided.
- `requires(string other_id)` — Fails validation if this arg is explicitly provided without `other_id` (see note below).
- `validator(string(*)(string) fn_check)` — Attaches a custom validator invoked on the raw string value; return `""` for valid or a message for error.

---

## Query Helpers

- `public bool takes_value()` — Returns `false` for `SetTrue`, `SetFalse`, and `Count`; `true` otherwise.
- `public bool is_numeric_kind()` — Returns `true` for `IntKind`, `LongKind`, and `FloatKind`.
- `public bool matches_long(string candidate)` — Returns `true` if `candidate` equals `long_flag` or any entry in `aliases`.
- `public bool matches_short(string candidate)` — Returns `true` if `short_flag.length > 0 && short_flag == candidate`.
- `public bool has_choice(string candidate)` — Returns `true` if `allowed_choices` is empty, or if `candidate` matches an entry exactly.

---

## Pitfalls & Notes

> [!WARNING]
> **`Arg::list_arg` defaults to `is_positional = true`**, so a positional list combined with a later positional arg will only take one token unless `variadic(true)` is set—and a `variadic(true)` positional arg absorbs **all** remaining positional tokens before any subsequent positional arg can be reached. Use `flag_only()` for repeatable option lists (e.g., `--tag a --tag b`).

> [!NOTE]
> `allowed_choices` compares against the **raw string** token (even for `IntKind`, `LongKind`, and `FloatKind`), and `has_choice` is case-sensitive. For example, `choice("10")` will reject `"010"` even though both parse to `10`.

> [!NOTE]
> `default_value` is validated through the same `apply_and_validate` path as explicit input. An invalid default (or a required argument that also sets `default_value`) causes `has(id)` to be `true`, so `is_required` is satisfied when a default exists.

---

## Example

```solix
import solix_cli.*;

Arg port = Arg::int_arg("port")
    .short_name('p')
    .flag_only()
    .range_int(1L, 65535L)
    .default_value("8080")
    .help("Server listen port");

Arg tags = Arg::list_arg("tags")
    .short_name('t')
    .flag_only()
    .delimiter(',')
    .non_empty()
    .help("Comma-separated tags");

Arg config = Arg::path_arg("config")
    .short_name('c')
    .flag_only()
    .is_file()
    .extension(".yaml")
    .validator((string p) => p == "forbidden.yaml" ? "config is blocked" : "");
```
