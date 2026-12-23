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
| [`proved_discount`](./proved_discount) | A contract that the build proves |
| [`proved_count`](./proved_count) | A loop with an exact contract: code, a definition and a loop invariant in three files |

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

## Proofs

GitCall checks the proofs of the whole program when it builds the node. If a
statement has no proof, the build fails and the build log shows the statement.
The last line of a successful build log is `proofs: CHECKED`.

What you get with no extra work: Rattle proves that code in the Rust dialect is
memory safe. The code may still return an error, stop or give a wrong answer.

To prove more, write a contract. This function promises that a discount is
never above 50 percent:

```rust
#![dialect(Rust)]

use gitcall::Value;

/// Keeps a discount between 0 and 50 percent, whatever the task says.
pub fn safe_discount(percent: u64) -> u64
    ensures { result ≤ 50 }
{
    if percent > 50 { 50 } else { percent }
}

pub fn handle(mut data: Value) -> Result<Value, String> {
    let Some(asked) = data.get("discount").and_then(Value::as_i64) else {
        return Err(String::from("discount must be an integer"));
    };
    let percent = if asked < 0 { 0 } else { asked as u64 };
    data.set("discount", Value::from(safe_discount(percent) as i64));
    Ok(data)
}
```

`{"discount": 80}` gives `{"discount": 50}`. Now make a mistake: write
`percent > 60` in place of `percent > 50`. The build fails, and the log names
an input that breaks the promise: `args.percent` = `51`.

- `requires { ... }` is what the caller must ensure. `ensures { ... }` is what
  the function promises. The text in the braces is mathematics, not Rattle code.
- Rattle tries to prove each contract automatically. If it can't, simplify the
  contract, or write the proof by hand: keep the code in a Git repository and
  add the folders `proofs/`, `specs/` and `lemmas/` beside `usercode.rt`. See the
  [language guide](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md).
- A proof can't use axioms.
- To build without proofs, add this line to `usercode.rt`:
  `// gitcall: unproved`. The log then says `proofs: OFF`. Nothing checks the
  contracts, and even safe code can corrupt its own memory.

A checked proof covers what the contract says, and nothing more. Rattle is
experimental and has known bugs, so do not use the result as a security guarantee.

## Limits

- Only the Rattle standard library is available. There is no package manager and no HTTP client.
- Architecture: amd64 only.
- A build script is not supported.
- One task runs for 30 seconds at most.
- Task data: 16 MiB at most. JSON nesting: 128 levels at most.
- One build has 2 GiB of memory and 5 minutes. A usual build takes 1 to 2 minutes, because it checks the proofs.
- Proofs need GitCall 2.12.3 or later. GitCall 2.12.2 builds the same code but does not check the contracts.

## Links

- Language guide: <https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md>
- Rust dialect: <https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md>
- Threat model of Rattle: <https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md>
