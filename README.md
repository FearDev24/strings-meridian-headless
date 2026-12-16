# Throne of Strings | Headless replication baseline

This extract runs the existing authoritative GDScript server and simulated clients using ENet over loopback. It contains no graphical client. Flat synthetic grids and minimal JSON definitions replace game content. The identifiers town and greenwood are compatibility keys for the tests. Performance is specific to these fixtures.

## Requirements

Use the Godot 4.7.1 console build. On Windows use the executable ending in _console.exe. On Linux use the standard Godot executable in a terminal. Linux and the supplied evaluation desktop remain unverified. No renderer, paid API, public host or external database is needed.

Use an isolated, writable, freshly extracted project and a fresh Godot user profile. Allow child processes and UDP loopback. Both ENet listeners bind to 127.0.0.1. Keep external traffic blocked. Leave STRINGS_* service variables unset. Never use real accounts. Run from the directory containing project.godot.

## Commands

Use godot as the executable name on PATH or substitute its path. In PowerShell a quoted path needs the call operator &. No PowerShell wrapper is required.

```sh
godot --version
godot --headless --path . --import
godot --headless --path . --script res://tests/run_tests.gd -- test_smoke
godot --headless --path . --script res://tests/run_tests.gd -- test_netperf
godot --headless --path . --quit-after 100 -- --server --port=29186 --no-dev --no-backup --no-email-confirmation
godot --headless --path . --script res://tools/load_test.gd -- --bots=10 --secs=30 --port=29136
godot --headless --path . --script res://tools/load_test.gd -- --bots=50 --secs=30 --port=29176
```

Run sequentially. The short server check exits automatically. Each load run starts its own headless server and workers, creates disposable synthetic accounts in user data and prints JSON. Reserve each specified UDP port and the following port. Do not use --client or public services. Shutdown resource warnings have been observed.

## Scope

Inspect server/scripts/world/interest_service.gd, server/scripts/core/resume_service.gd and client/scripts/state/client_state.gd. The proposed work is to verify interest management, deltas and reconnect resynchronization against an independent oracle on each tick. Zero discrepancies at 20 ticks/s and global p99 below 50 ms are future targets. Existing load output averages per-second p95 values. It does not establish either oracle agreement or p99.
