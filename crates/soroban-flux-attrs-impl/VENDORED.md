# Vendored from flux-rs/flux

`soroban-flux-attrs-impl`, `soroban-flux-attrs`, and `soroban-flux-rs` are
byte-identical copies of `lib/flux-attrs-impl`, `lib/flux-attrs`, and
`lib/flux-rs` from https://github.com/flux-rs/flux (MIT — see
LICENSE-UPSTREAM) at the rev recorded in COMPATIBILITY.md / the justfile's
FLUX_REV, except for the one doc-example patch below. Otherwise only the
Cargo.toml manifests differ (package renames via cargo dependency renaming,
and `soroban-flux-rs` keeps upstream's `flux_rs` library name, which its
doc examples use).

Local patch: the two `invariant!` doc examples in `soroban-flux-rs/src/lib.rs`
bind `res`, `i` and `n` before the call, and the crate-level one calls the
macro by its `flux_rs::macros::` path. Upstream's versions do not compile
(the macro re-emits its body as a Rust `assert` call), and `cargo test
--workspace` runs doctests. No code is changed.

Why vendor: crates.io forbids git dependencies, and flux publishes no
crates — vendoring is what makes soroban-flux publishable. The driver
interoperates by attribute namespace (`flux_tool::*`, registered by the
flux driver), not by crate identity, so renamed packages verify identically
(proven by this workspace's probe crate under `cargo flux`).

To re-vendor after a FLUX_REV bump:
`git -C <flux-clone> checkout $FLUX_REV && cp -r lib/flux-{attrs-impl,attrs,rs}/src crates/soroban-flux-*/`, re-apply the local patch above if
upstream still needs it, then re-run the full gate set.
