# Lexer

> **Package:** `solix_cli`  
> **Source:** [src/Lexer.slx](file:///home/jehud/Projects/solix-cli/src/Lexer.slx)

## Overview

`Lexer.slx` provides the low-level lexical, string, numeric/boolean parsing, and fuzzy-matching utilities used by `CommandApp`, `Command`, `Arg`, and `CommandContext`. All methods on `CliLexer` are `static`, so it requires no instantiation.

---

## `LexResult`

```solix
public class LexResult
```

Return type of `CliLexer::tokenize`.

| Field | Type | Description |
| :--- | :--- | :--- |
| `ok` | `bool` | `true` if tokenization succeeded, `false` on unclosed quote. |
| `tokens` | `string[]` | Token array (guaranteed non-null; defaults to `new string[0]` if `null` is passed to the constructor). |
| `error` | `string` | Error description when `ok` is `false`; `""` on success. |

### Constructor & Factories

- `public LexResult(bool is_ok, string[] token_array, string error_message)` — Constructs a result; normalizes a `null` `token_array` to an empty array.
- `public static LexResult success(string[] token_array)` — Returns `new LexResult(true, token_array, "")`.
- `public static LexResult failure(string error_message)` — Returns `new LexResult(false, new string[0], error_message)`.

---

## `KeyValueResult`

```solix
public class KeyValueResult
```

Return type of `CliLexer::parse_key_value`.

| Field | Type | Description |
| :--- | :--- | :--- |
| `ok` | `bool` | `true` if a non-empty key followed by `=` was found. |
| `key` | `string` | Substring before the first `=`. |
| `value` | `string` | Substring after the first `=` (may be empty, and may contain additional `=` characters). |

- `public KeyValueResult(bool is_ok, string parsed_key, string parsed_value)` — Stores fields directly.

---

## `CliLexer`

```solix
public class CliLexer
```

### Tokenization

#### `public static LexResult tokenize(string input)`
Splits a command line into tokens with shell-like quoting and escaping:
- Whitespace (`' '`, `'\t'`, `'\n'`, `'\r'`) separates unquoted tokens.
- **Single quotes (`'...'`):** Literal characters; no backslash escaping inside single quotes.
- **Double quotes (`"..."`):** Supports `\n`, `\t`, `\r`; any other `\x` yields literal `x`.
- **Outside quotes:** `\x` escapes the next character literally (e.g., spaces or quotes).
- Empty quoted strings (`""` or `''`) still emit an empty string token because `has_token` is set to `true`.
- **Null input:** Returns `LexResult::success(new string[0])`.
- **Errors:** Returns `LexResult::failure("Unclosed quote in command input")` if a single or double quote is never closed.

> [!NOTE]
> Inside double quotes, `\n`, `\t`, and `\r` are unescaped to newline, tab, and carriage return. Outside quotes, `\n` produces a literal `n` character.

### String & Character Helpers

#### `public static bool is_whitespace(char ch)`
Returns `true` for `' '`, `'\t'`, `'\n'`, and `'\r'`.

#### `public static bool is_digit(char ch)`
Returns `true` for ASCII digits `'0'` through `'9'`.

#### `public static bool str_eq(string left, string right)`
Null-safe equality check. Returns `true` if both are `null`, `false` if only one is `null`, otherwise `left == right`.

#### `public static bool starts_with(string text, string prefix)`
Null-safe prefix test. Returns `false` if either argument is `null` or `prefix.length > text.length`.

#### `public static bool ends_with(string text, string suffix)`
Null-safe suffix test. Returns `false` if either argument is `null` or `suffix.length > text.length`.

#### `public static string substring(string text, int32 start_idx, int32 end_idx)`
Clamps `start_idx` to `>= 0` and `end_idx` to `<= text.length`. Returns `""` if `text == null` or `start_idx >= end_idx`. Otherwise returns the slice `[start_idx, end_idx)`.

#### `public static int32 index_of_char(string text, char target)`
Returns the zero-based index of the first occurrence of `target`, or `-1` if `text == null` or not found.

#### `public static string to_lower(string text)`
Returns `""` for `null`; otherwise delegates to `new String(text).to_lower().data`.

#### `public static string char_to_str(char ch)`
Converts a single `char` to a 1-character `string`.

#### `public static string[] split_by_char(string text, char delimiter)`
Splits `text` on every occurrence of `delimiter`. Returns `new string[0]` if `text == null || text.length == 0`. Preserves empty segments (e.g., `"a,,b"` splits into `["a", "", "b"]`, and `"a,"` splits into `["a", ""]`).

#### `public static KeyValueResult parse_key_value(string text)`
Splits on the first `'='`. Returns `new KeyValueResult(false, "", "")` if `text` is `null`, has no `'='`, or starts with `'='` (`eq_idx <= 0`). Otherwise returns `ok = true` with `key` and `value`.

### Typed Value Parsers

All `try_parse_*` methods write the parsed result into index `0` of a single-element output array and return `true` on success or `false` on failure.

#### `public static bool is_numeric_token(string token)`
Detects numeric literals such as `"-1"`, `"-12.5"`, `"+3"`, `".5"`, `"-.5"`, and scientific notation (`"1e-3"`). Returns `false` for `null`, `""`, bare `"-"`, bare `"+"`, or malformed exponents. Used by `Command` so negative numbers bind as positional values instead of triggering unknown short flag errors.

#### `public static bool try_parse_long(string text, int64[] out_value)`
Parses a signed base-10 64-bit integer with optional leading `'+'` or `'-'`. Accumulates negatively so `int64` minimum (`-9223372036854775808`) parses without overflow. Rejects whitespace, underscores, empty strings, bare signs, non-digits, and overflow.

#### `public static bool try_parse_int(string text, int32[] out_value)`
Delegates to `try_parse_long` and checks that the value fits in `[-2147483648, 2147483647]`.

#### `public static bool try_parse_float(string text, float64[] out_value)`
Validates with `is_numeric_token` first, then parses integer, optional fractional part, and optional exponent (`e`/`E` with optional `+`/`-`).

> [!WARNING]
> `try_parse_float` computes the exponent with a `while (step < exp_val)` loop multiplying `factor` by `10.0`. Very large exponents can overflow to infinity or take many iterations. It also does not recognize `NaN`, `inf`, or `-inf`.

#### `public static bool try_parse_bool(string text, bool[] out_value)`
Case-insensitive boolean parser (returns `false` for `null` or any other string):
- **`true`:** `"true"`, `"1"`, `"yes"`, `"y"`, `"on"`
- **`false`:** `"false"`, `"0"`, `"no"`, `"n"`, `"off"`

### Fuzzy Matching

#### `public static int32 levenshtein(string source, string target)`
Computes the standard Levenshtein edit distance (insert = 1, delete = 1, substitute = 1) using two rolling `int32[]` rows of length `target.length + 1`. Null strings are treated as empty (distance equals the other string's length).

#### `public static string find_closest_match(string needle, string[] candidates, int32 max_distance)`
Scans `candidates` and returns the first candidate with the smallest edit distance strictly `<= max_distance`. Returns `""` if `candidates == null` or no candidate is within `max_distance`.

### Package-Internal Array Helpers

`list_to_array(List<string> list)` and `array_to_list(string[] arr)` have package visibility and convert null-safely between `List<string>` and `string[]`.

---

## Example

```solix
import solix_cli.*;

LexResult lex = CliLexer::tokenize("say \"hello\\nworld\" 'raw \\n'");
if (lex.ok) {
    // lex.tokens == ["say", "hello\nworld", "raw \\n"]
}

int32[] port = new int32[1];
if (CliLexer::try_parse_int("8080", port)) {
    // port[0] == 8080
}

KeyValueResult kv = CliLexer::parse_key_value("host=localhost");
// kv.ok == true, kv.key == "host", kv.value == "localhost"

string suggestion = CliLexer::find_closest_match("statu", new string[] { "start", "status", "stop" }, 2);
// suggestion == "status"
```
