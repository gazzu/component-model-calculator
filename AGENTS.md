# Agent Instructions

## Project structure

- Each Rust component is an independent Cargo package: `adder`, `calculator`,
  `command`, `divisor`, `multiplier`, and `subtractor`.
- `wit/calculator.wit` is the shared interface definition for those packages.
- `exp/` contains the C exponential component and its generated WIT bindings.
- `command.wasm` and `composed.wasm` are checked-in composed artifacts.

## Making changes

- Keep all Rust packages on the toolchain and target pinned in
  `rust-toolchain.toml`; build components for `wasm32-wasip3`.
- When changing component interfaces, update `wit/calculator.wit`, regenerate
  affected Rust bindings with the pinned `wit-bindgen-cli`, and keep the
  component implementations and command dispatch in sync.
- Treat generated bindings as generated files; do not make manual edits to
  `src/bindings.rs` or the generated C bindings in `exp/`.
- Preserve the shared WIT package and world names, since the components are
  composed against those interfaces.
- Use `wac plug` for component composition. Keep the WASI 0.3 toolchain
  compatible: use Wasmtime 46 or newer to run the resulting command component.
- If component behavior or interfaces change, rebuild the checked-in
  `composed.wasm` and `command.wasm` artifacts.

## Validation

- For each changed Rust package, run `cargo test --locked` and `cargo fmt
  --check` from that package directory.
- Build changed components with `cargo build --locked --release --target
  wasm32-wasip3`.
- For composition changes, inspect the output with `wasm-tools component wit`
  and run relevant calculator operations with Wasmtime.
- Follow the prerequisite tool versions and full build workflow in `README.md`.
