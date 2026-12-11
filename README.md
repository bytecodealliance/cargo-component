<div align="center">
  <h1><code>cargo component</code></h1>

<strong>A <a href="https://bytecodealliance.org/">Bytecode Alliance</a> project</strong>

  <p>
    <strong>A cargo subcommand for building WebAssembly components according to the <a href="https://github.com/WebAssembly/component-model/">component model proposal</a>.</strong>
  </p>

  <p>
    <a href="https://github.com/bytecodealliance/cargo-component/actions?query=workflow%3ACI"><img src="https://github.com/bytecodealliance/cargo-component/workflows/CI/badge.svg" alt="build status" /></a>
    <a href="https://crates.io/crates/cargo-component"><img src="https://img.shields.io/crates/v/cargo-component.svg?style=flat-square" alt="Crates.io version" /></a>
    <a href="https://crates.io/crates/cargo-component"><img src="https://img.shields.io/crates/d/cargo-component.svg?style=flat-square" alt="Download" /></a>
    <a href="https://bytecodealliance.github.io/cargo-component/"><img src="https://img.shields.io/badge/docs-latest-blue.svg?style=flat-square" alt="docs.rs docs" /></a>
  </p>
</div>

> [!CAUTION]
> **`cargo component` is no longer maintained.**
>
> The maintainers no longer have the resources to support this project, and the
> repository will be archived. No further releases, bug fixes, or security
> fixes are planned, and new issues and pull requests will not be reviewed.
>
> Rust now builds WebAssembly components natively with
> `cargo build --target wasm32-wasip2` (WASI 0.2) or
> `cargo build --target wasm32-wasip3` (WASI 0.3). New projects should start from the
> [Rust guide in the Component Model book][book-rust], and existing projects
> should follow [Migrating away from `cargo component`](#migrating-away-from-cargo-component)
> below.
>
> This status is tracked as [RUSTSEC-2025-0174][rustsec] (informational,
> unmaintained) and in [#410][issue-410]; see the
> [maintainer discussion][zulip] for background.

[book-rust]: https://component-model.bytecodealliance.org/language-support/building-a-simple-component/rust.html
[rustsec]: https://rustsec.org/advisories/RUSTSEC-2025-0174.html
[issue-410]: https://github.com/bytecodealliance/cargo-component/issues/410
[zulip]: https://bytecodealliance.github.io/zulip-archive/stream/407292-cargo-component/topic/On.20archiving.20cargo-component.html

## Migrating away from `cargo component`

Everything `cargo component` did is now covered by the upstream Rust toolchain
and other Bytecode Alliance tools. The
[Component Model book][book-rust] walks through each step in full; the short
version is:

1. **Pick a WASI version and add its target.** Rust has a component target
   for each WASI release:

   | Target | WASI | Use it when |
   |---|---|---|
   | `wasm32-wasip2` | 0.2 | You need the widest runtime support. `cargo component` produced WASI 0.2 components, so this is the drop-in replacement. Stable since Rust 1.82. |
   | `wasm32-wasip3` | 0.3 | You want native async (`async func` in WIT, streams and futures) and your runtime supports WASI 0.3, for example Wasmtime 46 or later. Stable since Rust 1.100. |

   ```sh
   rustup target add wasm32-wasip2   # or wasm32-wasip3
   ```

   All of your tools must agree on the WASI version: the target, the WIT
   packages you fetch (`wasi:cli@0.2.x` vs `wasi:cli@0.3.0`), and the runtime.

2. **Build with plain `cargo`.** Replace `cargo component build` with:

   ```sh
   cargo build --target wasm32-wasip2 --release   # or wasm32-wasip3
   ```

   The output is already a component, at
   `target/<target>/release/<name>.wasm`. No WASI adapter is needed, so
   remove any `adapter = ...` setting.

   Library (reactor) components still need a `cdylib` crate type in
   `Cargo.toml`:

   ```toml
   [lib]
   crate-type = ["cdylib"]
   ```

3. **Generate bindings with `wit-bindgen`.** Remove the generated
   `src/bindings.rs` and the `mod bindings;` declaration, then add
   [`wit-bindgen`](https://github.com/bytecodealliance/wit-bindgen):

   ```sh
   cargo add wit-bindgen
   ```

   and generate the bindings from your `wit/` directory with the macro:

   ```rust
   wit_bindgen::generate!({ world: "example" });

   struct Component;

   impl Guest for Component {
       fn hello_world() -> String {
           "Hello, World!".to_string()
       }
   }

   export!(Component);
   ```

   If you would rather keep a checked-in bindings file, generate it with the
   `wit-bindgen` CLI instead (`wit-bindgen rust wit/ --out-dir src/`).

   For WASI 0.3, `async func` exports become `async fn` in the generated
   traits. This needs `wit-bindgen`'s `async` feature, which recent releases
   enable by default (`cargo add wit-bindgen --features async` on older ones).

   If your component only uses WASI interfaces and exports nothing custom,
   you may not need `wit-bindgen` at all: use the
   [`wasip2`](https://docs.rs/wasip2) (or [`wasi`](https://docs.rs/wasi)) crate
   for WASI 0.2, or the [`wasip3`](https://docs.rs/wasip3) crate for WASI 0.3.

4. **Fetch WIT dependencies with `wkg`.** Replace the
   `[package.metadata.component]` dependency tables and `cargo component add`
   / `cargo component update` with
   [`wkg`](https://github.com/bytecodealliance/wasm-pkg-tools), which resolves
   the packages your `wit/` files reference into `wit/deps`:

   ```sh
   cargo install wkg
   wkg wit fetch
   ```

   Local or custom package sources go in a `wkg.toml`; see
   [Importing and reusing components][book-import] in the book. Once
   migrated, delete the `[package.metadata.component]` table and the
   `Cargo-component.lock` file that `cargo component` created.

5. **Publish with `wkg`.** Replace `cargo component publish` with
   `wkg publish`, which pushes components and WIT packages to OCI registries.

6. **Compose components with `wac`.** If you relied on component
   dependencies being linked together, use
   [`wac`](https://github.com/bytecodealliance/wac) (`wac plug` or
   `wac compose`) to compose the built components.

7. **Reset your editor configuration.** Remove the
   `rust-analyzer.check.overrideCommand` setting that `cargo component new`
   wrote to `.vscode/settings.json`. Plain `cargo check` works with
   `wit_bindgen::generate!`.

8. **Uninstall `cargo component`** and drop it from CI:

   ```sh
   cargo uninstall cargo-component
   ```

For targets other than `wasm32-wasip2` and `wasm32-wasip3` (for example a core module built for
`wasm32-unknown-unknown` or `wasm32-wasip1`), use
[`wasm-tools component new`](https://github.com/bytecodealliance/wasm-tools)
to turn the core module into a component, passing `--adapt` with a WASI
adapter when the module imports WASIp1.

[book-import]: https://component-model.bytecodealliance.org/language-support/importing-and-reusing-components/rust.html

---

_The rest of this README is the original documentation, kept for existing
users of the final release (0.21.1)._

## Overview

`cargo component` is a `cargo` subcommand for creating [WebAssembly components](https://github.com/WebAssembly/component-model)
using Rust as the component's implementation language.

## Requirements

1. The `cargo component` subcommand is written in Rust, so you'll want the
  [latest stable Rust installed](https://www.rust-lang.org/tools/install).
2. `cargo component` requires a working OpenSSL install on Linux. See the installation instructions [here](https://docs.rs/openssl/0.10.64/openssl/index.html#automatic).
3. `cargo component` also requires a working C toolchain. Make sure to have a
working `cc` command (or equivalent) for your environment.

## Installation

> [!NOTE]
> These instructions install the final, unmaintained release. New projects
> should not install `cargo component`; see
> [Migrating away from `cargo component`](#migrating-away-from-cargo-component).

To install the `cargo component` subcommand from source, run the following
command:

```
cargo install cargo-component --locked
```

If you have the [cargo-binstall](https://github.com/cargo-bins/cargo-binstall)
utility installed, `cargo component` can also be installed via a prebuilt
release artifact, saving time on the installation:

```
cargo binstall cargo-component
```

## Motivation

Today, developers that target WebAssembly typically compile a monolithic
program written in a single source language to a WebAssembly module. The
WebAssembly module can then be used in all sorts of places: from web
browsers to cloud compute platforms. WebAssembly was intentionally designed
to provide the portability and security properties required for such
environments.

However, WebAssembly modules are not easily _composed_ with other modules
into a single program or service. WebAssembly only has a few primitive
value types (integer and floating point types) and those are inadequate
to describe the complex types that developers would desire to exchange
between modules.

To make things even more challenging, WebAssembly modules typically define
their own local linear memories, meaning one module can't access the
(conceptual) _address space_ of another. Something must sit between the
two modules to facilitate communication when pointers are passed around.

While it is possible to solve these challenges with the existing
WebAssembly standard, doing so is burdensome, error-prone, and requires
foreknowledge of how the WebAssembly modules are implemented.

## WebAssembly Component Model

The WebAssembly component model proposal provides a way to
simplify the process of building WebAssembly applications and services
out of reusable pieces of functionality using a variety of source
languages, all while still maintaining the portability and
security properties of WebAssembly.

At its most fundamental level, WebAssembly components may be used to
wrap a WebAssembly module in a way that describes how its _interface_,
a set of functions using complex value types (e.g. strings, variants,
records, lists, etc.), is translated to and from the lower-level
representation required of the WebAssembly module.

This enables WebAssembly runtimes to know specifically how they must
facilitate the exchange of data between the discrete linear memories
of components, eliminating the need for developers to do so by hand.

Additionally, components can describe their dependencies in a way
that modules simply cannot today; they can even control how their
dependencies are _instantiated_, enabling a component to
_virtualize_ functionality needed by a dependency. And because
different components might have a shared dependency, hosts may even
share the same implementation of that dependency to save on host
memory usage.

## Cargo Component

A primary goal of `cargo component` is to try to imagine what
first-class support for WebAssembly components might look like for Rust.

That means being able to reference WebAssembly components via
`Cargo.toml` and have WebAssembly component dependencies used in the
same way as Rust crate dependencies:

* add a dependency on a WebAssembly component to `Cargo.toml`
* reference it like you would an external crate (via `bindings::<name>::...`) in
  your source code
* build using `cargo component build` and out pops your component!

To be able to use a WebAssembly component from any particular
programming language, _bindings_ must be created by translating
a WebAssembly component's _interface_ to a representation that
a specific programming language can understand.

Tools like [`wit-bindgen`](https://github.com/bytecodealliance/wit-bindgen)
exist to generate those bindings for different languages,
including Rust.

`wit-bindgen` even provides procedural macros to generate the
bindings "inline" with the component's source code.

Unlike `wit-bindgen`, `cargo component` generates bindings directly into your
project at `src/bindings.rs` so that bindings are generated based on the
resolved dependencies from `Cargo.toml` rather than parsing a local definition
of the component's interface.

The hope is that one day (in the not too distant future...) that
WebAssembly components might become an important part of the Rust
ecosystem such that `cargo` itself might support them.

Until that time, there's `cargo component`!

## WASI Support

Currently `cargo component` uses the `wasm32-wasip1` target to produce core
Wasm modules, and then adapts them into WASIp2 aka "preview2" components.

The adaptation is automatically performed when `wasm32-wasip1` is targeted using
a built-in WASI adapter snapshotted out of the Wasmtime repository.

You may override the built-in adapter `cargo component` uses by setting the
`adapter` setting in the `[package.metadata.component]` table in `Cargo.toml`
to the path to the adapter module to use.

To build the adapter module, clone the [Wasmtime repository](https://github.com/bytecodealliance/wasmtime)
and run the following commands:

```bash
# Add the wasm32-unknown-unknown target if you haven't already
rustup target add wasm32-unknown-unknown

git checkout $REV

git submodule update --init

cargo build -p wasi-preview1-component-adapter --target wasm32-unknown-unknown --release

cp target/wasm32-unknown-unknown/release/wasi_snapshot_preview1.wasm $PROJECT
```

where `$REV` is the Wasmtime commit hash you want to use and `$PROJECT` is the
path to your component project.

Next, edit `Cargo.toml` to point at the adapter:

```toml
[package.metadata.component]
adapter = "wasi_snapshot_preview1.wasm"
```

The Rust compiler now has an [upstream Rust wasm32-wasip2 target] that produces
components directly; use it instead of `cargo component`.

[upstream Rust wasm32-wasip2 target]: https://blog.rust-lang.org/2024/11/26/wasip2-tier-2.html

## Relationship with wasm32-wasip2 and wasm32-wasip3

As of Rust 1.82, there is an [upstream Rust wasm32-wasip2 target], which
produces WASI 0.2 components using plain `cargo` without `cargo-component`.
As of Rust 1.100, the [`wasm32-wasip3` target] does the same for WASI 0.3,
with native async support. Together
with [`wit-bindgen`](https://github.com/bytecodealliance/wit-bindgen) for
custom WIT interfaces, [the `wasi` crate] for WASI interfaces, and
[`wkg`](https://github.com/bytecodealliance/wasm-pkg-tools) for WIT
dependencies, it replaces `cargo component` for both WASI-only and custom WIT
interfaces. See [Migrating away from `cargo component`](#migrating-away-from-cargo-component).

[the `wasi` crate]: https://docs.rs/wasi
[`wasm32-wasip3` target]: https://doc.rust-lang.org/rustc/platform-support/wasm32-wasip3.html

## Getting Started

Use `cargo component new --lib <name>` to create a new library (reactor)
component.

A library component doesn't have a `run` (i.e. `main` in Rust) function
exported and is meant to be used as a library rather than a command that runs
and exits. Without the `--lib` flag, `cargo component` defaults to creating
a command component.

This will create a `wit/world.wit` file describing the world that the
component will target:

```wit
package my-org:my-component;

/// An example world for the component to target.
world example {
    export hello-world: func() -> string;
}
```

The component will export a `hello-world` function returning a string.

The implementation of the component will be in `src/lib.rs`:

```rust
#[allow(warnings)]
mod bindings;

use bindings::Guest;

struct Component;

impl Guest for Component {
    /// Say hello!
    fn hello_world() -> String {
        "Hello, World!".to_string()
    }
}

bindings::export!(Component with_types_in bindings);
```

The `bindings` module contains the the types and traits that correspond to the
world targeted by the component; it is automatically generated by
`cargo component`.

## Usage

The `cargo component` subcommand has some analogous commands to cargo itself:

* `cargo component new` — creates a new WebAssembly component Rust project.
* `cargo component add` — adds a component interface dependency to a cargo
  manifest file.
* `cargo component update` — same as `cargo update` but also updates the
  dependencies in the component lock file.
* `cargo component publish` - publishes a WebAssembly component to a [warg](https://github.com/bytecodealliance/registry/)
  component registry.

Unrecognized commands are passed through to `cargo` itself, but only after the
bindings information for component packages has been updated.

Some examples of commands that are passed directly to `cargo` are: `build`,
`check`, `doc`, `clippy` and extension commands such as `expand` from
`cargo-expand`.

Certain command line options, like `--target` and `--release`, are detected by
`cargo component` to determine what output files of a `build` command should be
componentized.

## Using `rust-analyzer`

[rust-analyzer](https://github.com/rust-analyzer/rust-analyzer) is an extremely
useful tool for analyzing Rust code and is used in many different editors to
provide code completion and other features.

rust-analyzer depends on `cargo metadata` and `cargo check` to discover
workspace information and to check for errors.

To ensure that rust-analyzer is able to discover the latest bindings
information, rust-analyzer must be configured to use `cargo component check` as
the check command.

To configure rust-analyzer to use the `cargo component` executable, set the
`rust-analyzer.check.overrideCommand` setting to the following:

```json
{
    "rust-analyzer.check.overrideCommand": [
        "cargo",
        "component",
        "check",
        "--workspace",
        "--all-targets",
        "--message-format=json"
    ],
}
```

By default, `cargo component new` will configure Visual Studio Code to use
`cargo component check` by creating a `.vscode/settings.json` file for you. To
prevent this, pass `--editor none` to `cargo component new`.

Please check the documentation for rust-analyzer regarding how to set settings
for other IDEs.

## Contributing to `cargo component`

`cargo component` is no longer maintained, so new issues and pull requests
will not be reviewed. Bug reports and feature requests for building components
in Rust belong in the projects that replace it:

* [`wit-bindgen`](https://github.com/bytecodealliance/wit-bindgen) for Rust bindings
* [`wasm-pkg-tools`](https://github.com/bytecodealliance/wasm-pkg-tools) (`wkg`) for WIT package fetching and publishing
* [`wac`](https://github.com/bytecodealliance/wac) for component composition
* [`component-docs`](https://github.com/bytecodealliance/component-docs) for the Component Model book
* [`rust-lang/rust`](https://github.com/rust-lang/rust) for the `wasm32-wasip2` and `wasm32-wasip3` targets

You are welcome to fork this repository under the terms of its
[license](LICENSE). Forks are not affiliated with the Bytecode Alliance, so
please publish them under a different crate name.

`cargo component` was a [Bytecode Alliance](https://bytecodealliance.org/)
project and followed the Bytecode Alliance's [Code of Conduct](CODE_OF_CONDUCT.md)
and [Organizational Code of Conduct](ORG_CODE_OF_CONDUCT.md).

### Publishing

Publication is automated via CI: pushing a tag publishes the crates and
binaries to crates.io. To publish a release, open a PR that bumps the version
numbers (see the `ci/publish.rs` script), merge it, then tag the merge commit
and push the tag.
