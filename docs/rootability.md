# Rootability verdict

**Can this TV be rooted? No — not on firmware `33.31.90` with any current public tool.**

## The short version

The webOS root tools (SlopBro, ManifestBro, and relatives) all exploit a bug in a system
component called **`jsserver`**. **LG fixed that bug around 2026-10-10**, and the tools are
"not expected to work" on builds released after the fix. This unit's build, **`33.31.90`**, is
one of those later builds — and it appears **by name on ManifestBro's own known-patched list**,
with an explicit "don't update to this" warning.

So: SlopBro, ManifestBro, Homebrew Channel, Glasshouse, Luma and the whole de-bloat-by-root
plan are **off the table on this firmware**.

## How the builds line up

| Firmware build | webOS | Status |
|----------------|-------|--------|
| 33.31.66 | 10.3.x | "Latest known rootable" shown by the checker for this otaId |
| 33.31.75 | 10.3.2-33 | Confirmed rooted (WTFBro) |
| 33.31.80 | 10.3.2-34 | Confirmed rooted (SlopBro) |
| **33.31.90** | **10.3.2-36** | **This TV — on the known-patched list; not rootable** |

Everything that has been successfully rooted is an **older** build than this one. The jsserver
fix sits between `33.31.80` and this unit.

## Why the usual escape hatches don't apply

- **Downgrade to an older, rootable build?** Not safe. LG blocks firmware rollback on these
  sets; downgrade tooling is narrow, model-specific and risky. Not worth bricking a TV the
  parents use daily.
- **A different tool?** WTFBro uses a separate (`voiceweb`) vector and reached some
  "possibly patched" builds, but there is **no report of any current tool getting into
  `33.31.90`**. DangBro is in the same jsserver family (and also needs a DVB tuner).

## What this does *not* change

- The **Magic Remote** would have survived rooting fine — rooting and launchers are user-space
  software and never touch the remote's Bluetooth/RF pairing. The remote was never the blocker.
- **Everyday use** (live TV, YouTube, DRM apps like Prime/Netflix via Widevine) also survives
  root on these sets, per confirmed reports. Again, moot here since root isn't happening.

## Sources

- [SlopBro](https://github.com/throwaway96/slopbro) — README patch notice (jsserver fixed
  ~2026-10-10; not expected to work on later webOS 10/11 builds).
- [ManifestBro](https://github.com/slatinsky/manifestbro) — README lists **`33.31.90`** among
  known-patched firmware, advising against updating to it.
- [SlopBro issue #66](https://github.com/throwaway96/slopbro/issues/66) — confirmed root on
  `10.3.2-34` / `33.31.80` (one build below the fix).
- [caniroot issue #132](https://github.com/webosbrew/caniroot/issues/132) — patch tracking for
  webOS 25 builds.
- [CanI.RootMy.TV](https://cani.rootmy.tv/?q=43UR78003LK) — model/firmware checker.

*Checked 2026-12-30. The root scene moves fast; see [future-root.md](future-root.md).*
