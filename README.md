# wit

Wasm Component Model interfaces, defined with the WebAssembly Interface Types
(`.wit`) language.

## Layout

```text
wit/          interface and world definitions
```

## calculator.wit

```wit
package demo:math;

interface arithmetic {
    add: func(a: s32, b: s32) -> s32;
    multiply: func(a: s32, b: s32) -> s32;
}

world component-math {
    export arithmetic;
}
```

## Relationship to other contracts

| Contract | Format |
| --- | --- |
| `json` | JSON Schema |
| `proto` | Protobuf |
| `graphql` | GraphQL SDL |
| `json/openapi` | OpenAPI 3.1 |
| `sql` | SQL DDL |
| **`wit`** | WebAssembly Interface Types |

This repository defines interfaces only. Implementations live in the language
packages (`rust`, `zig`, `cplusplus`) and raw assembly lives in
`webassembly-text`.

## Validation

With the WebAssembly toolchain:

```bash
wasm-tools component wit wit/calculator.wit
```
