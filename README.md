# Solana Program Example with v3

In official documentation of solana developer, it uses old version of solana-program@2.2.0. To use solana-program@3.0.0, follow these steps(reproducing this repository).

1. Create new cargo project.

```bash
cargo new solana_hello_world --lib
```

Update the `edition` field in `Cargo.toml` to `2021`.

2. Add the solana-program dependency.

```bash
cargo add solana-program
```

This will add solana-program@3.0.0 not 2.2.0.

3. Add the crate-type

Cargo.toml

```toml
[lib]
crate-type = ["cdylib", "lib"]
```

4. Update base64ct dependency(downgrading to edition 2021)

```bash
cargo update --precise 1.6.0 -p base64ct@1.8.0
```
