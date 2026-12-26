# `base` — Tess Standard Base Library

Official freestanding and host-layered base library for the Tess programming language (`/*` modules: `/ctrl`, `/mem`, `/ops`, `/math`, `/fixed`, `/bits`, `/hash`, `/compress`, `/str`, `/unicode`, `/io`, `/fs`, `/process`, `/host`, `/time`, `/thread`, `/async`, `/net`, `/crypto`, `/tls`, `/http`, `/ws`, `/json`, `/markdown`, `/asset`, `/ext`, `/gpu`, `/c`, `/refl`, `/testing`, `/build`).

## Usage

The Tess compiler (`tess`) automatically discovers `base/` relative to its binary or workspace root, or via `--base-root <path>` (legacy alias: `--stdlib-root`) or `$TESS_BASE_ROOT`.

Modules are imported directly from the root namespace:

```tess
/io/stdout.println "Hello from Tess!"
```

## Formatting & Documentation

```sh
# Check formatting across base/
tess fmt --check *.tess

# Regenerate API reference
tess doc --base --base-root . -o ../docs/base
```
