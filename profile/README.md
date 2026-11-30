# Lazily

**Cross-language reactive state. One model, native libraries.**

A Rust service can publish state to a TypeScript UI as a snapshot, then send only what changes. On each side, Lazily tracks which computations read which values, so an update touches only the parts that depend on it. A shared wire protocol lets the runtimes exchange state while each runs its own reactive graph.

- **Fine-grained reactivity.** Sources hold state. Computed values track dependencies and recompute on read. Eager signals stay current, effects react to changes, and batched writes settle together.
- **State sync.** Snapshots initialize a mirror, deltas keep it current, and CRDTs let replicas merge concurrent edits to shared state.
- **Structured state.** Keyed maps and trees preserve entry identity. Statecharts define transitions. Queues and topics handle work and events.
- **Portable UI behavior.** Lazily View describes layout, reactive expressions, and semantic events that different hosts can evaluate and render. [View specification](https://github.com/lazily-hub/lazily-spec/blob/main/docs/view.md)

## Pick a runtime

[Rust](https://github.com/lazily-hub/lazily-rs) · [Python](https://github.com/lazily-hub/lazily-py) · [Go](https://github.com/lazily-hub/lazily-go) · [Kotlin/JVM](https://github.com/lazily-hub/lazily-kt) · [JavaScript/TypeScript](https://github.com/lazily-hub/lazily-js) · [C#/.NET](https://github.com/lazily-hub/lazily-cs) · [C++](https://github.com/lazily-hub/lazily-cpp) · [Zig](https://github.com/lazily-hub/lazily-zig) · [Dart/Flutter](https://github.com/lazily-hub/lazily-dart)

For UI, see the [HTML renderer](https://github.com/lazily-hub/lazily-html), [React/Preact adapter](https://github.com/lazily-hub/lazily-react), and staged [GDScript addon for Godot](https://github.com/lazily-hub/lazily-gd).

Support varies by runtime. The spec tracks what each binding ships and supplies shared conformance fixtures. [Feature coverage](https://github.com/lazily-hub/lazily-spec/blob/main/docs/coverage.md) · [Wire protocol](https://github.com/lazily-hub/lazily-spec/blob/main/protocol.md) · [Lean 4 models](https://github.com/lazily-hub/lazily-formal)
