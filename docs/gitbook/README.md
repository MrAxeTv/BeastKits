# BeastKits

<figure><img src="assets/logo.png" alt="BeastKits logo"></figure>

BeastKits is a kit platform for servers that want polished progression without sacrificing safety or extensibility. Kits may have unlimited levels, typed requirements, prices from registered economies, automatic armor delivery, previews, upgrade actions, secure vouchers, categories, and animated Triumph GUIs.

The defaults tell one visual story: cyan trailheads, violet rifts, gold ascension, and rose apex rewards. MiniMessage gradients, modern and legacy hex, and classic color codes share the same formatting pipeline, with safe color downsampling on legacy clients.

## Design promises

- Every native GUI position is one-based. Slot 1 is top-left.
- Claims, purchases, upgrades, and vouchers use request ids and keyed mutation guards.
- Player storage is loaded asynchronously before mutable actions are accepted.
- Configuration reloads are whole-snapshot and atomic.
- Missing required hooks and malformed security/economy requirements fail closed.
- BeastLib is required and supplies the shared compatibility and Triumph GUI layer.
- Public API models are immutable and do not expose live YAML documents.

## Start here

Read [Installation](getting-started/installation.md), then [Configuration Overview](configuration/overview.md), [Kit Files](configuration/kits.md), and [Validation](troubleshooting/validation.md).

Compatibility entries are earned through testing. They are not inferred from version strings. See [Compatibility](getting-started/compatibility.md).

