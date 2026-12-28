# 01. Getting Started with `solix-cli`

> [!TIP]
> `solix-cli` is a CLI11-inspired command, subcommand, flag, and argument parser for Solix — usable for both OS command-line apps (`dispatch_args`) and in-game/REPL slash commands (`prefix("/")` + `dispatch`).

## 1. Add the Dependency

Declare `solix_cli` under `profiles.<name>.dependencies:` in `manifest.yaml`:

```yaml
profiles:
  release:
    dependencies:
      solix_cli:
        version: "0.2.0"
        profile: release
        github: "Jehudme/solix-cli"
```

## 2. Build Your First Command

```solix
package demo;

import solix.io.Console;
import solix_cli.*;

public class Main {
    public static int32 main() {
        CommandApp app = new CommandApp("greeter")
            .about("Friendly greeting CLI")
            .version("1.0.0");

        app.register(
            new Command("hello")
                .about("Say hello to someone")
                .arg(Arg::string_arg("name").required(true).help("Person to greet"))
                .arg(Arg::flag("loud").short_name('l').help("Use uppercase greeting"))
                .on_execute((CommandContext ctx) => {
                    string name = ctx.get_string("name");
                    if (ctx.get_bool("loud")) {
                        ctx.reply("HELLO, " + name + "!");
                    } else {
                        ctx.reply("Hello, " + name + ".");
                    }
                })
        );

        CliResult res = app.dispatch("hello Ada -l");
        if (res.ok && res.executed) {
            Console::println(res.context.output);
        } else if (!res.ok) {
            Console::println("Error: " + res.error);
        }
        return 0;
    }
}
```

## 3. Core Building Blocks

- **`CommandApp`** — top-level registry holding commands, prefix, version, help/completion generation, and `dispatch(...)` / `dispatch_args(...)`.
- **`Command`** — defines a command name, aliases, help text, arguments, nested subcommands, and `on_execute` callback.
- **`Arg`** — fluent builder for positional args, flags, options, counts, lists, maps, defaults, choices, ranges, and validators.
- **`CommandContext`** — per-invocation parsed values (`get_string`, `get_int`, `get_float`, `get_bool`, etc.) and `reply(...)` output.
- **`CliLexer`** — quote- and escape-aware tokenizer used by `dispatch(string)`.

> [!NOTE]
> Every call to `app.dispatch(...)` creates a fresh `CommandContext`, so parsing state never leaks across repeated invocations.
