# Building a Calculator of Wasm Components

This tutorial walks through how to compose a component to build a Wasm calculator.
The WIT package for the calculator consists of a world for each mathematical operator
add an `op` enum that delineates each operator. The following example interface only
has an `add` operation:

```wit
package docs:calculator@0.1.0;

interface calculate {
    enum op {
        add,
    }
    eval-expression: func(op: op, x: u32, y: u32) -> u32;
}

interface add {
    add: func(a: u32, b: u32) -> u32;
}

world adder {
    export add;
}

world calculator {
    export calculate;
    import add;
}
```

To expand the exercise to add more components, add another operator world, expand the enum, and modify the `command` component to call it.

## Prerequisites

- Rust 1.100.1 with the `wasm32-wasip3` target (pinned in `rust-toolchain.toml`)
- `wit-bindgen-cli` 0.64.1 (`cargo install wit-bindgen-cli --version 0.64.1`)
- [`wasm-tools`](https://github.com/bytecodealliance/wasm-tools) 1.264.0+
- `wac-cli` 0.12.1 (`cargo install wac-cli --version 0.12.1`)
- `wasmtime` 46.0.0+ (if running with wasmtime; required for WASI 0.3)

## Building and running the example

To compose a calculator component with an add operator, run the following:

```sh
(cd calculator && cargo build --target wasm32-wasip3 --release)
(cd adder && cargo build --target wasm32-wasip3 --release)
(cd subtractor && cargo build --target wasm32-wasip3 --release)
(cd multiplier && cargo build --target wasm32-wasip3 --release)
(cd divisor && cargo build --target wasm32-wasip3 --release)
(cd command && cargo build --target wasm32-wasip3 --release)
```

```sh
cd exp
wit-bindgen c --autodrop-borrows yes --world exponential  ../wit/calculator.wit
```

For the C component

```sh
/opt/wasi-sdk/bin/clang exp.c exponential.c exponential_component_type.o -o exponential-core.wasm -mexec-model=reactor
wasm-tools component new ./exponential-core.wasm -o exponential-component.wasm
wasm-tools component wit exponential-component.wasm
```

Create the composed and the command

```sh
wac plug calculator/target/wasm32-wasip3/release/calculator.wasm --plug adder/target/wasm32-wasip3/release/adder.wasm --plug subtractor/target/wasm32-wasip3/release/subtractor.wasm --plug multiplier/target/wasm32-wasip3/release/multiplier.wasm --plug divisor/target/wasm32-wasip3/release/divisor.wasm --plug exp/exponential-component.wasm -o composed.wasm

wac plug command/target/wasm32-wasip3/release/command.wasm --plug composed.wasm -o command.wasm
```

## Running with wasmtime

You must have wasmtime 46.0.0+ for this to work. Make sure to follow the build step above first.

```sh
wasmtime run command.wasm 1 2 add
1 + 2 = 3
wasmtime run command.wasm 6 2 sub
6 - 2 = 4
wasmtime run command.wasm 6 2 add
6 + 2 = 8
wasmtime run command.wasm 6 2 mul
6 * 2 = 12
wasmtime run command.wasm 6 2 div
6 / 2 = 3
wasmtime run command.wasm 6 2 exp
6 ^ 2 = 36
```