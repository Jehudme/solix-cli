# 02. Arguments, Flags & Options

> [!TIP]
> `solix-cli` supports positional arguments, long/short flags, short flag clusters (`-vf`), negation (`--no-color`), count flags (`-vvv`), `--flag=value`, negative numbers, and the `--` end-of-flags sentinel.

## 1. Declaring Typed Arguments

| Factory | Purpose | Getter on `CommandContext` |
| :--- | :--- | :--- |
| `Arg::string_arg(name)` | Text argument or option | `get_string(name)` |
| `Arg::int_arg(name)` | 32-bit/64-bit integer | `get_int(name)` |
| `Arg::float_arg(name)` | Floating-point number | `get_float(name)` |
| `Arg::flag(name)` | Boolean switch (`false` by default) | `get_bool(name)` |
| `Arg::list_arg(name)` | Repeated / multi-value list | `get_list(name)` |
| `Arg::map_arg(name)` | `key=value` pairs | `get_map(name)` |

## 2. Example: Compiler-Style Flags

```solix
package my_tool;

import solix_cli.*;

public class BuildCli {
    public static Command make_build_cmd() {
        return new Command("build")
            .about("Build a target")
            .arg(Arg::string_arg("input").required(true).help("Input file"))
            .arg(Arg::string_arg("output").short_name('o').default_value("out.bin").help("Output path"))
            .arg(Arg::int_arg("jobs").short_name('j').default_value("4").help("Parallel jobs"))
            .arg(Arg::flag("verbose").short_name('v').count(true).help("Increase log verbosity"))
            .arg(Arg::flag("color").default_value("true").allow_negation(true).help("Color output"))
            .on_execute((CommandContext ctx) => {
                ctx.reply(
                    "in=" + ctx.get_string("input")
                    + " out=" + ctx.get_string("output")
                    + " jobs=" + ctx.get_int("jobs")
                    + " color=" + ctx.get_bool("color")
                );
            });
    }
}
```

Users can invoke it with any familiar CLI style:
```text
my_tool build main.slx -o app.bin -j8 -vvv --no-color
my_tool build --output=app.bin main.slx
my_tool build -- -weird-filename.slx
```

## 3. Positional Overrides & Negative Numbers

- Ordered positional arguments can be overridden by `--name <val>` anywhere in the command line.
- Negative numeric literals (such as `-20.5`, `-10`, `.5`, `1e-3`) are recognized by `CliLexer::is_numeric_token` and parsed as values instead of unknown short flags.
- Anything after `--` is treated strictly as a positional token.

> [!NOTE]
> `Arg::list_arg` defaults to `is_positional = true`. Call `.positional(false)` when you want a repeated option like `--tag a --tag b`.
