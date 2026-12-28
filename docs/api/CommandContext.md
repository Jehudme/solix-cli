# CommandContext

> **Package:** `solix_cli`  
> **Source:** [src/CommandContext.slx](file:///home/jehud/Projects/solix-cli/src/CommandContext.slx)

## Overview

`CommandContext.slx` contains the runtime storage classes populated during parsing and passed to command handlers:

- **`CliMapEntry`** and **`CliMap`** store key-value pairs for `ArgKind::MapKind` options.
- **`ArgValueSlot`** holds all typed values and presence flags for a single argument ID.
- **`CommandContext`** provides typed getters/setters, presence queries, raw/extra argument access, and buffered `reply` / `reply_error` output channels that `CliResult::success` copies into `CliResult.output` and `CliResult.error`.

---

## `CliMapEntry`

```solix
public class CliMapEntry
```

Simple key-value pair backing `CliMap`.

- `public string key`
- `public string value`
- `public CliMapEntry(string entry_key, string entry_value)`

---

## `CliMap`

```solix
public class CliMap
```

Insertion-ordered string-to-string map backed by `List<CliMapEntry>`. Lookup is linear (`O(n)`).

### Constructor

- `public CliMap()` — Creates an empty map.

### Public Methods

| Method | Return | Behavior |
| :--- | :--- | :--- |
| `size()` | `int32` | Number of stored entries. |
| `contains_key(string lookup_key)` | `bool` | `true` if an entry with `entry.key == lookup_key` exists. |
| `put(string entry_key, string entry_value)` | `void` | Updates the existing entry in place if `entry_key` exists; otherwise appends a new `CliMapEntry`. |
| `get(string lookup_key)` | `string` | Equivalent to `get_or_default(lookup_key, "")`. |
| `get_or_default(string lookup_key, string fallback)` | `string` | Returns the stored value, or `fallback` if not found. |
| `keys()` | `string[]` | Returns a new array of all keys in insertion order. |
| `values()` | `string[]` | Returns a new array of all values in insertion order. |

---

## `ArgValueSlot`

```solix
public class ArgValueSlot
```

Internal per-argument storage slot managed by `CommandContext`. Exposed publicly primarily for inspection.

| Field | Type | Default |
| :--- | :--- | :--- |
| `id` | `string` | `arg_id` |
| `is_present` | `bool` | `false` |
| `is_explicit` | `bool` | `false` |
| `str_val` | `string` | `""` |
| `int_val` | `int32` | `0` |
| `long_val` | `int64` | `0L` |
| `float_val` | `float64` | `0.0` |
| `bool_val` | `bool` | `false` |
| `count_val` | `int32` | `0` |
| `list_val` | `List<string>` | `null` (package-visible) |
| `map_val` | `CliMap` | `null` |

- `public ArgValueSlot(string arg_id)` — Initializes all fields to zero/empty/`false`/`null`.

---

## `CommandContext`

```solix
public class CommandContext
```

Constructed by `Command.parse_and_execute` or `CommandApp.dispatch_internal` (package-visible constructor).

### Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `command_name` | `string` | Leaf command name (e.g., `"commit"`). |
| `command_path` | `string` | Full space-separated command path (e.g., `"git commit"`). |
| `raw_input` | `string` | Original unparsed line passed to `dispatch` (empty string when called via `dispatch_args`). |
| `raw_args` | `List<string>` | Full token list (package-visible; use `get_raw_args()`). |
| `extra_positionals` | `List<string>` | Overflow positional tokens when `allow_extra_positionals` is enabled (package-visible; use `get_extra_positionals()`). |

### Presence Queries

- `public void mark_present(string arg_id, bool is_explicit)` — Sets `is_present = true`; sets `is_explicit = true` only if the `is_explicit` argument is `true` (never downgrades it back to `false`).
- `public bool has(string arg_id)` — `true` if the argument was provided explicitly **or** populated by a default value.
- `public bool was_explicit(string arg_id)` — `true` **only** if the argument appeared on the command line.

### Getters

All getters return safe zero/empty defaults when `arg_id` has no slot:

| Method | Return | Default When Missing |
| :--- | :--- | :--- |
| `get_string(string arg_id)` | `string` | `""` |
| `get_path(string arg_id)` | `string` | `""` (alias for `get_string`) |
| `get_int(string arg_id)` | `int32` | `0` |
| `get_long(string arg_id)` | `int64` | `0L` |
| `get_float(string arg_id)` | `float64` | `0.0` |
| `get_bool(string arg_id)` | `bool` | `false` |
| `get_count(string arg_id)` | `int32` | `0` |
| `get_raw_args()` | `string[]` | copy of `raw_args` |
| `get_extra_positionals()` | `string[]` | copy of `extra_positionals` |
| `get_list(string arg_id)` | `string[]` | `new string[0]` |
| `get_map(string arg_id)` | `CliMap` | `new CliMap()` (fresh empty map) |
| `get_map_value(string arg_id, string entry_key, string fallback)` | `string` | `fallback` |

### Setters & Container Mutators

Used by `Command.apply_and_validate` (and available if handlers mutate context directly):

- `set_string(string arg_id, string val)`
- `set_int(string arg_id, int32 val)` — Also widens `val` into `slot.long_val`.
- `set_long(string arg_id, int64 val)`
- `set_float(string arg_id, float64 val)`
- `set_bool(string arg_id, bool val)`
- `set_count(string arg_id, int32 val)` — Sets `count_val` only (does not update `bool_val`).
- `increment_count(string arg_id)` — Increments `count_val`, sets `bool_val = count_val > 0`, and returns the new count.
- `add_list_item(string arg_id, string item)` — Lazily allocates `list_val` and appends `item`.
- `ensure_list(string arg_id)` — Ensures `list_val` is non-null.
- `put_map_entry(string arg_id, string entry_key, string entry_value)` — Lazily allocates `map_val` and inserts/updates the entry.
- `ensure_map(string arg_id)` — Ensures `map_val` is non-null.

### Output Buffering

- `public void reply(string line)` — Appends `line` to `output_buffer`, separated by `"\n"` if the buffer is non-empty.
- `public void reply_error(string line)` — Appends `line` to `error_buffer`, separated by `"\n"` if the buffer is non-empty.
- `public string get_output()` — Returns `output_buffer`.
- `public string get_error_output()` — Returns `error_buffer`.

> [!TIP]
> Because `set_int` also sets `long_val = (int64)val`, calling `get_long` on an `IntKind` argument returns the widened integer value.

> [!NOTE]
> `get_map(arg_id)` returns the live `CliMap` instance when present, or a brand-new empty `CliMap` if the slot has no map. Mutating the returned map when missing will **not** persist into the slot.

---

## Example

```solix
import solix_cli.*;

// Inside a Command.on_execute handler:
(CommandContext ctx) => {
    int32 retries = ctx.get_int("retries");
    bool verbose = ctx.was_explicit("verbose");
    string env = ctx.get_map_value("env", "MODE", "dev");
    string[] files = ctx.get_list("files");

    if (files.length == 0) {
        ctx.reply_error("No files provided");
        return;
    }
    ctx.reply("mode=" + env + " retries=" + retries + " verbose=" + verbose);
};
```
