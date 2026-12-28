# 03. Subcommands & Aliases

> [!TIP]
> Organize multi-feature CLIs (like `git` or `cargo`) into nested `Command` trees with short aliases and required subcommands.

## 1. Building a Command Hierarchy

```solix
package my_tool;

import solix_cli.*;

public class RepoCli {
    public static CommandApp create_app() {
        CommandApp app = new CommandApp("repo")
            .about("Manage repositories")
            .version("1.2.0");

        Command remote = new Command("remote")
            .add_alias("r")
            .about("Manage remote endpoints")
            .require_subcommand(true)
            .subcommand(
                new Command("add")
                    .add_alias("a")
                    .about("Register a new remote")
                    .arg(Arg::string_arg("name").required(true))
                    .arg(Arg::string_arg("url").required(true))
                    .on_execute((CommandContext ctx) => {
                        ctx.reply("added " + ctx.get_string("name") + " -> " + ctx.get_string("url"));
                    })
            )
            .subcommand(
                new Command("remove")
                    .add_alias("rm")
                    .about("Remove an existing remote")
                    .arg(Arg::string_arg("name").required(true))
                    .on_execute((CommandContext ctx) => {
                        ctx.reply("removed " + ctx.get_string("name"));
                    })
            );

        app.register(remote);
        return app;
    }
}
```

```text
repo remote add origin https://example.com/repo.git
repo r rm origin
```

## 2. How Routing Works

- `require_subcommand(true)` rejects bare parent invocations (e.g. `repo remote`) with a clear error instead of running an empty handler.
- Subcommand matching inspects the **next token** directly after the parent command.
- Every command can declare multiple aliases via `.add_alias(...)`.

> [!WARNING]
> Avoid assigning the same name or alias to two sibling subcommands under the same parent — the first registered match wins.
