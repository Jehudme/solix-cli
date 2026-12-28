# 01. Getting Started

> [!TIP]
> `solix-cli` is a general-purpose, CLI11-inspired command-line parser for Solix. Use `dispatch_args(args)` for standard OS CLI tools, or `dispatch(line)` for interactive REPLs and command consoles.

## 1. Add the Dependency

Declare `solix_cli` inside `manifest.yaml` under each profile's `dependencies:`:

```yaml
configuration:
  name: my_tool
  version: "0.1.0"
  license: Apache-2.0

profiles:
  release:
    entrypoint: Main::main
    sources:
      - src
    platforms:
      - universal
    dependencies:
      solix_cli:
        version: "0.2.0"
        profile: release
        github: "Jehudme/solix-cli"
```

## 2. Build a Standard OS CLI App

```solix
package my_tool;

import solix.io.Console;
import solix_cli.*;

public class Main {
    public static int32 main(string[] args) {
        CommandApp app = new CommandApp("my_tool")
            .about("Greet someone from the command line")
            .version("1.0.0");

        app.register(
            new Command("greet")
                .about("Print a greeting")
                .arg(Arg::string_arg("name").required(true).help("Recipient name"))
                .arg(Arg::flag("shout").short_name('s').help("Print in uppercase"))
                .on_execute((CommandContext ctx) => {
                    string name = ctx.get_string("name");
                    if (ctx.get_bool("shout")) {
                        ctx.reply("HELLO, " + name + "!");
                    } else {
                        ctx.reply("Hello, " + name + ".");
                    }
                })
        );

        CliResult res = app.dispatch_args(args);
        if (!res.ok) {
            Console::error("error: " + res.error);
            return 1;
        }
        if (res.context != null && res.context.output != null) {
            Console::println(res.context.output);
        }
        return 0;
    }
}
```

```bash
solix run -- greet Ada -s
```

**Expected Output:**
```text
HELLO, Ada!
```

## 3. Understanding `CliResult`

Every `dispatch` / `dispatch_args` call creates an isolated `CommandContext` and returns a `CliResult`:
- **`res.ok == false`** — lexing, routing, or validation failed; display `res.error`.
- **`res.ok == true && res.executed == false`** — built-in output (such as `--help` or `--version`) was produced without running a handler.
- **`res.ok == true && res.executed == true`** — the matched command's `on_execute` callback ran; read any messages appended with `ctx.reply(...)` from `res.context.output`.

> [!NOTE]
> `dispatch_args(args)` skips `command_prefix` matching automatically, making it safe for normal OS `argv` arrays.
