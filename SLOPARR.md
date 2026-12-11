# lightningcss, sloparr's fork

This is lightningcss as sloparr builds its native addon (`sloparr-lightningcss.node`, the `node` crate), which sloparr-vite's isolate loads (`crates/vite` in sloparr). The branch is `sloparr/<upstream tag>`: our commits on top of the tag. sloparr pins the commit in `crates/vite/native/forks.toml`, and `crates/vite/PORTING.md` says how to move to a newer tag.

The rule is that **lightningcss reads no file from the disk.** Vite only transforms CSS (`transform`, for `cssMinify`) and bundles with `bundleAsync` and its own `resolver.read` and `resolve`, all of which go through sloparr's VFS in JS. This fork exists only for sloparr, so its changes are unconditional.

## Changes

- **`bundler::FileProvider::read` refuses** (`Unsupported`) instead of reading the disk. lightningcss-napi's sync `bundle`, and its `bundleAsync` without a `resolver`, fail on their first file.
- **lightningcss-napi's `JsSourceProvider`** refuses a read without `resolver.read`, instead of falling back to `std::fs::read_to_string`.

## What to keep when porting

- **Nothing outside a `#[cfg(test)]` may read the disk.** sloparr's audit (`crates/vite/native/audit.ts`) lists every such call in what the `node` crate compiles. The CLI (`src/main.rs`) isn't in the addon, and the audit leaves it out.
