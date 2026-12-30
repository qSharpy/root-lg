# Staying rootable later

Build `33.31.90` is [patched against today's tools](rootability.md), but the LG root scene is
an active cat-and-mouse. A new exploit that works on this build could appear. This note is how
to keep that option alive.

## Do this now

- **Keep auto-update OFF.** This is the one thing that matters. Each new firmware tends to
  close whatever the last exploit used. Staying on `33.31.90` is no worse for rooting than any
  later build, and possibly better.
- At the router, you can also block LG's update hosts as a backstop:
  `snu.lge.com` and `lgtvonline.lge.com`.

## What to watch

A new method would show up in these places first:

- [CanI.RootMy.TV](https://cani.rootmy.tv/?q=43UR78003LK) — re-check the model; it lists the
  latest rootable build.
- [ManifestBro](https://github.com/slatinsky/manifestbro) — watch its supported/patched list.
- [SlopBro](https://github.com/throwaway96/slopbro) and the
  [webosbrew](https://github.com/webosbrew) org — where new tools land.

## If it becomes rootable — the plan that was lined up

Should `33.31.90` get a working exploit, the setup chosen for this TV (parents + Romanian) was:

1. Root → install **Homebrew Channel**.
2. Install **Glasshouse** for de-bloat + ad/tracking blocking (runs as a backend).
3. **Keep the stock Romanian home screen** — do *not* replace it with Luma. Glasshouse strips
   the ads and bloat in place, so the home stays Romanian and familiar for the parents while
   getting faster and ad-free.
4. Set DNS to a blocker (already done — AdGuard) and, optionally, contribute a Romanian
   translation to Luma if you ever want its faster launcher.

All of it is reversible via a factory reset, which removes root and returns the TV to stock.

*The Romanian-only launchers problem and the full reasoning are in
[rootability.md](rootability.md) and [device.md](device.md).*
