Core transformations use `const fn` where the compiler supports their existing
implementation. `missing_const_for_fn` warns when further conversions become
available. Input construction receives definition data rather than execution
sessions. Comparison planning produces values before workspace creation.

Remaining const blockers:

| Code | Blocking calls |
| --- | --- |
| Suite definition and comparison | Trait hooks, `HashSet`, generic `Hash`/`Eq` |
| Yosys and synthesis planning | Formatting, path operations, collection building, callbacks |
| Statistics, perf and paper parsing | Serde, string parsing, iterators and collection building |
| Metric extraction | Trait calls and allocated metric groups |
| Coefficient generation | `rand` and floating-point distribution functions |
| Content identity | `sha2` |
| Generic constructors | `Into::into` |
| Some forwarding accessors | `getset` 0.1.7 generates non-const getters |

These are limitations of const evaluation, not unexpected I/O. Runtime execution,
tool discovery, executable identity reads, clocks and artifact writing stay at
the execution boundary.

Stable Rust permits inherent `const fn` and associated constants, including
constants declared by ordinary traits. Const trait implementations require
nightly `const_trait_impl`. Tested on the installed Rust 1.97 nightly:

```rust
#![feature(const_trait_impl)]
pub const trait Compute {
    fn value(&self) -> u32;
}
impl const Compute for u32 {
    fn value(&self) -> u32 { *self + 1 }
}
pub const fn compute<T: [const] Compute>(input: &T) -> u32 {
    input.value()
}
```

That works for scalar operations. A metrics implementation returning
`vec![format!("{}", 1)]` still fails on allocation and formatting. Adopting const
traits alone cannot make the current planning and parsing APIs const.
Associated constants could hold static metric schemas after changing their
representation to borrowed slices; runtime metric extraction would remain.

[Const traits](https://doc.rust-lang.org/unstable-book/language-features/const-trait-impl.html)
and [const evaluation](https://doc.rust-lang.org/reference/const_eval.html).
