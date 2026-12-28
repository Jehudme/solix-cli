# 04. Lists, Maps & Validation Rules

> [!TIP]
> Validate inputs declaratively before your command handler runs using choices, numeric ranges, filesystem path checks, `ArgGroup`, `conflicts_with`, `requires`, and custom validators.

## 1. Lists, Variadic Positionals & `key=value` Maps

- Use **`Arg::list_arg("files").variadic(true)`** to collect all remaining positional arguments into a list.
- Use **`Arg::map_arg("env").positional(false)`** to parse repeated `--env KEY=VALUE` pairs into a `CliMap`.

```solix
Command run_cmd = new Command("run")
    .about("Run a task with environment overrides")
    .arg(Arg::map_arg("env").short_name('e').positional(false).help("Set KEY=VALUE"))
    .arg(Arg::list_arg("args").variadic(true).help("Extra task arguments"))
    .on_execute((CommandContext ctx) => {
        CliMap env = ctx.get_map("env");
        ctx.reply("env_count=" + env.size());
    });
```

## 2. Choices, Ranges & Filesystem Checks

- **Choices:** `.choices(["debug", "release", "test"])` restricts input to an allowed set of exact values.
- **Ranges:** `.min(...)` / `.max(...)` enforces inclusive numeric bounds on `int_arg` and `float_arg`.
- **Path checks:** Use `PathCheck` to verify that a path exists, is a file, is a directory, or has an expected extension before `on_execute` runs.
- **Custom validators:** Attach a predicate callback returning an error string (or `null`/empty on success) for domain-specific rules.

> [!NOTE]
> `allowed_choices` compares **raw string tokens** case-sensitively, even on numeric arguments.

## 3. Groups, `conflicts_with` & `requires`

- Use **`conflicts_with("other")`** to reject mutually exclusive flags (e.g. `--json` vs `--quiet`).
- Use **`requires("other")`** when enabling one flag requires another (e.g. `--cert` requires `--key`).
- Use **`ArgGroup`** to require one flag from a set (`require_one`) or ensure at most one is supplied.

> [!WARNING]
> `ArgGroup` checks **`was_explicit`**, so default values neither satisfy `require_one` nor trigger mutual exclusion.
