# Non-root de-bloat (applied)

Since [root is blocked](rootability.md) on this firmware, this is the next-best cleanup — all
reversible, none of it touches the system. It targets the two things root was wanted for:
**front-page ads** and **sluggishness**.

## 1. DNS-level ad & tracking blocking — the big win ✅ applied

The TV's DNS is pointed at **AdGuard DNS**:

```
94.140.14.14
94.140.15.15   (secondary)
```

Set on the TV at *Settings → Network → Wi-Fi/Wired → Edit → DNS* (or, to cover every device,
on the router). This blocks most of LG's ad and telemetry servers, so:

- most **front-page ad banners** stop loading, and
- menus/thumbnails load faster, because the TV no longer waits on ad/tracking calls.

> Alternatives if you ever want them: **NextDNS** (free tier, custom blocklists + per-device
> stats) or a **Pi-hole** on the local network. AdGuard DNS is the zero-maintenance pick.

## 2. Settings cleanup ✅ applied

Turned off, in the TV settings:

- [x] **User Agreements** — ad/personalization consents revoked
- [x] **Advertisement / limit ad tracking** — off
- [x] **Live Plus (ACR / content recognition)** — off *(stops the TV fingerprinting what you watch)*
- [x] **Home recommendations / promotional content** — off
- [x] **AI / voice features** not used — off
- [x] **Auto-update — OFF and staying off** (see below)
- [x] **Unused pre-installed apps** — uninstalled to reclaim space

Exact paths move around between webOS builds, but these live under *General → System*,
*General → AI Service*, and the *Home* settings. The Romanian labels differ in wording but map
to the same toggles.

## 3. Keep auto-update OFF ⚠️ important

Do **not** let the TV update. Build `33.31.90` is already patched against rooting; a newer
build only risks closing a *future* root method too. Leaving auto-update off keeps the door
open. More in [future-root.md](future-root.md).

## What this does and doesn't fix

| Pain | Fixed without root? |
|------|---------------------|
| Front-page ads | ✅ Mostly gone (DNS + settings) |
| Tracking / telemetry | ✅ Blocked |
| Slow menus from ad/thumbnail calls | ✅ Improved |
| ~300 MB cramped internal storage | ❌ Needs root to clear bloat |
| Fundamentally slow SoC | ❌ Needs root, or sidestep with an external player |

If the remaining slowness is the dealbreaker, a cheap **external player** (Google TV stick,
Fire TV, Apple TV, ~€40–150) bypasses the webOS home entirely while the Magic Remote still
handles power/volume. Often better value than fighting the TV.
