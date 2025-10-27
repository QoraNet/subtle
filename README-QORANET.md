# QoraNet Fork of `subtle`

This is a fork of the [dalek-cryptography/subtle](https://github.com/dalek-cryptography/subtle) crate, modified for compatibility with Rust's `-Z build-std` flag used by Substrate/Polkadot SDK projects.

## Changes from Upstream

### Removed `debug_assert!` Statements

The upstream `subtle` crate includes `debug_assert!` statements that are incompatible with the `-Z build-std` compilation flag. These assertions check that `Choice` values are either `0` or `1`, but cause macro expansion errors when compiling WASM runtimes with `-Z build-std`.

**Lines modified:**
- `src/lib.rs:154` - Removed `debug_assert!((source.0 == 0u8) | (source.0 == 1u8));`
- `src/lib.rs:239` - Removed `debug_assert!((input == 0u8) | (input == 1u8));`

### Why This Change Is Safe

According to the upstream documentation, these `debug_assert!` statements:
1. Only execute in debug builds
2. Contain "secret-dependent branches" that **should not be present** in release mode
3. The crate is explicitly "intended to be used in release mode"

Removing these assertions:
- ✅ Does not affect release builds (where they were already no-ops)
- ✅ Eliminates the compilation error with `-Z build-std`
- ✅ Maintains the same runtime behavior
- ✅ Follows the crate's own security recommendations

## Usage

Add this to your `Cargo.toml`:

```toml
[dependencies]
subtle = { git = "https://github.com/QoraNet/subtle.git", branch = "build-std-compatible" }
```

Or for workspace dependencies:

```toml
[workspace.dependencies]
subtle = { git = "https://github.com/QoraNet/subtle.git", branch = "build-std-compatible" }
```

## Upstream Compatibility

This fork is based on `subtle` version **2.6.1** and includes only the minimal changes necessary for `-Z build-std` compatibility. We track the upstream `main` branch and will periodically sync changes.

## License

This fork maintains the same **BSD-3-Clause** license as the original project.

## Contributing

For issues specific to this fork, please open an issue on this repository. For general `subtle` issues, please report them to the [upstream repository](https://github.com/dalek-cryptography/subtle/issues).
