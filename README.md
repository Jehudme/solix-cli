# solix-cli

CLI11-inspired command, subcommand, and argument parser library for Solix (`package solix_cli;`). Designed for both standalone CLI tools and embedded consoles (such as `solixcube`'s command/chat box).

## Install via `manifest.yaml`

```yaml
dependencies:
  solix_cli:
    version: "0.1.0"
    profile: release
    github: "Jehudme/solix-cli"
```

## Features

- **Pure, non-exiting core:** `dispatch(line)` and `dispatch_args(args)` return a `CliResult` (`ok`, `executed`, `help_shown`, `version_shown`, `command_path`, `output`, `error`, `exit_code`, `context`) — never calls `exit()`.
- **Hybrid ordered-positional + flag-override binding:** Arguments are filled in registration order, and any flag (`--name`, `--name=val`, `-s`, `-sval`, or alias via `.add_alias(...)`) overrides its slot regardless of position.
- **Types & validation:** `string_arg`, `int_arg`, `long_arg`, `float_arg`, `bool_arg`, `flag`, `count_flag`, `path_arg` (`exists`, `is_file`, `is_dir`, `extension`), `list_arg` (repeated, `delimiter`, `variadic`), `map_arg` (`KEY=VALUE` into `CliMap`), `choice`/`choices`, `range_int`/`range_float`, `min_len`/`max_len`/`non_empty`, custom `validator`.
- **Flags & constraints:** combined short flags (`-rvv`), negatable flags (`--no-<name>`), `--` end-of-options sentinel, negative numeric literals (`-12.5`), `ArgGroup` (mutual exclusion / require-one), `conflicts_with`, `requires`.
- **Subcommands, help, fuzzy matching & completion:** nested subcommands, command aliases, auto-generated `--help`/`-h` and `--version`/`-v`, Levenshtein `"Did you mean ...?"` suggestions, and `complete(partial_line)` for tab-completion.

## Quick Example

```solix
import solix_cli.*;

CommandApp app = new CommandApp("solixcube").prefix("/").version("1.0.0");
app.register(
    new Command("tp")
        .add_alias("teleport")
        .about("Teleport player to coordinates")
        .arg(Arg::float_arg("x").short_name('x').required(true).help("X coordinate"))
        .arg(Arg::float_arg("y").short_name('y').required(true).help("Y coordinate"))
        .arg(Arg::float_arg("z").short_name('z').required(true).help("Z coordinate"))
        .arg(Arg::flag("relative").short_name('r').add_alias("rel").help("Relative offset"))
        .on_execute((CommandContext ctx) => {
            ctx.reply("tp:" + ctx.get_float("x") + "," + ctx.get_float("y") + "," + ctx.get_float("z"));
        })
);

CliResult r1 = app.dispatch("/tp 10 64 -20.5");
CliResult r2 = app.dispatch("/tp --z -20.5 10 64 -r");
```

## Build & Test

```bash
solix test
solix build --profile release
```
