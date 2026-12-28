# 02. Subcommands, Flags & Validation

> [!TIP]
> Group complex CLIs into nested subcommands with aliases, combine short flags (`-rf`), enforce `conflicts_with` / `requires` rules, and let users override positional arguments by name.

## 1. Nested Subcommands & Aliases

```solix
package demo;

import solix_cli.*;

public class CliSetup {
    public static CommandApp create_app() {
        CommandApp app = new CommandApp("tool").about("Demo tool").version("2.1.0");
        Command world_cmd = new Command("world")
            .add_alias("w")
            .about("World management")
            .require_subcommand(true)
            .subcommand(
                new Command("save")
                    .add_alias("s")
                    .about("Save world")
                    .arg(Arg::flag("force").short_name('f').help("Force save"))
                    .on_execute((CommandContext ctx) => {
                        ctx.reply("saved:" + ctx.get_bool("force"));
                    })
            )
            .subcommand(
                new Command("load")
                    .arg(Arg::string_arg("name").required(true))
                    .on_execute((CommandContext ctx) => {
                        ctx.reply("loaded:" + ctx.get_string("name"));
                    })
            );
        app.register(world_cmd);
        return app;
    }
}
```

## 2. Ordered Positionals & Named Overrides

Arguments defined in order can be supplied positionally **or** overridden by flag name anywhere on the command line:

```text
/tp 10 64 -20.5        # all positional (negative numbers are NOT misread as flags!)
/tp --z 30 10 20 -r    # override z by flag, fill x and y positionally
/teleport 1 --z=3 2    # command alias + --flag=value form
```

> [!TIP]
> `CliLexer::is_numeric_token("-20.5")` returns `true`, so negative numbers (`-20.5`, `+42`, `.5`, `1e-3`) pass cleanly as positional values without needing `--`.

## 3. Groups, Conflicts & Requirements

Use `Arg` constraints (`conflicts_with`, `requires`, range/choice/path checks, and custom validators) to reject invalid combinations before your `on_execute` callback ever runs.

> [!WARNING]
> Always check `res.ok` before reading parsed values from `res.context`, and check `res.executed` to distinguish help/version output from a command handler execution.

See the full [API Reference](../api/README.md) for every builder method.
