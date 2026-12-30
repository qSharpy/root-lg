# root-lg

Notes and findings for rooting / de-bloating an **LG 43UR78003LK** TV.

## TL;DR

- **Rooting is not possible on this TV right now.** Its firmware (**33.31.90**) is on the
  public tools' *known-patched* list — LG fixed the bug the root tools rely on, and this
  build is past the fix. See [docs/rootability.md](docs/rootability.md).
- **The Magic Remote was never the problem.** It survives rooting fine; the blocker is the
  firmware, not the remote.
- **A non-root de-bloat has been applied instead** (AdGuard DNS + a settings cleanup). This
  removes most front-page ads and speeds up loading without touching the system.
  See [docs/debloat-no-root.md](docs/debloat-no-root.md).
- **Keep auto-update OFF.** A future exploit for build 33.31.90 may appear; updating would
  close that door. See [docs/future-root.md](docs/future-root.md).

## Contents

| Doc | What's in it |
|-----|--------------|
| [docs/device.md](docs/device.md) | The exact TV: model, firmware, storage, region |
| [docs/rootability.md](docs/rootability.md) | Whether it can be rooted, and why not (with sources) |
| [docs/debloat-no-root.md](docs/debloat-no-root.md) | The non-root de-bloat that was applied |
| [docs/future-root.md](docs/future-root.md) | What to watch for, and how to stay rootable later |

## Goals this was all aimed at

1. Parents keep using the TV normally — live TV channels and YouTube must not break.
2. The LG Magic Remote must keep working.
3. Speed up the UI and remove the front-page ads / bloat (internal storage is nearly full).
4. Keep Romanian in the interface.

> **Status:** goals 1, 2 and 4 are unaffected. Goal 3 is **partially** met without root
> (ads/tracking blocked via DNS, bloat trimmed in settings); the deeper fixes (freeing the
> cramped internal storage, replacing the slow home screen) need root, which this firmware
> blocks for now.
