# Rattle examples (alpha)

[Rattle](https://github.com/anthropics/rattle) is a Rust-like language with
contracts and proofs, published by Anthropic as a research preview.

> **Alpha.** Rattle is experimental. Its authors state that it is not security
> audited and not for production use. Use the Rattle runtime of GitCall for
> experiments, not for production processes. The API below can change.

## Examples

| Folder | What it shows |
|---|---|
| [`hello_world`](./hello_world) | Read a field, add a field |
| [`user_error`](./user_error) | Fail the task with your own message |
| [`order_total`](./order_total) | Arrays, integers, checked arithmetic, input validation |

## Connect an example

1. Add a **GitCall** node to a process.
2. Select the language **Rattle (Alpha)**.
3. Paste the code of `usercode.rt` into the editor. Or set this repository and the path, for example `rattle/hello_world`.
4. Save and build the node.

## The handler

The file name is `usercode.rt`. It must have this function:

```rust
#![dialect(Rust)]

use gitcall::Value;

pub fn handle(mut data: Value) -> Result<Value, String> {
    data.set("lang", Value::from("rattle"));
    Ok(data)
}
```

- `data` is the task data, a JSON object.
- `Ok(value)` sets the new task data. `value` must be an object.
- `Err(message)` fails the task with `message`.
- `#![dialect(Rust)]` selects the Rust dialect of Rattle. Arithmetic overflow and a bad index then stop the task with an error.

## `gitcall::Value`

`Value` is a JSON value: `Null`, `Bool(bool)`, `Number(String)`, `String(String)`, `Array(Vec<Value>)`, `Object(Vec<(String, Value)>)`.

| Call | Result |
|---|---|
| `data.get("key")` | `Option<&Value>`: a member of an object |
| `data.set("key", value)` | Sets a member |
| `data.remove("key")` | `Option<Value>`: removes a member |
| `value.as_str()` | `Option<&str>` |
| `value.as_i64()` | `Option<i64>`: integers only. `1.0` gives `None` |
| `value.as_bool()` | `Option<bool>` |
| `value.as_array()` | `Option<&Vec<Value>>` |
| `value.is_null()` | `bool` |
| `Value::from(x)` | From `bool`, `i64`, `&str`, `String`, `Vec<Value>` |
| `Value::number("1.5")` | `Option<Value>`: a number from its JSON text |
| `Value::object()` | An empty object |

A number keeps its original text. Data that your code does not change goes back unchanged, for example `1.50` stays `1.50`.

## Limits

- Only the Rattle standard library is available. There is no package manager and no HTTP client.
- Architecture: amd64 only.
- A build script is not supported.
- One task runs for 30 seconds at most.
- Task data: 16 MiB at most. JSON nesting: 128 levels at most.
- **GitCall builds the code without proofs.** You can write `requires` and `ensures` contracts, but GitCall does not check them. The result is not a verified program.

## Links

- Language guide: <https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md>
- Rust dialect: <https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md>
- Threat model of Rattle: <https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md>
