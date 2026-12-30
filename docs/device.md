# Device facts

The exact unit these notes are about. The firmware build in particular is what decides
everything else — root tooling is matched against the OTA build number, not the marketing
"webOS 25" label.

| Field | Value |
|-------|-------|
| Model | **43UR78003LK** (43", LED, UR series) |
| Model code | UR78003LK.AEU (EU/`AEU` region) |
| Platform | webOS 25 |
| webOS version string | `10.3.2-36` |
| **OTA firmware build** | **`33.31.90`** |
| Machine / SoC id | `lm21ann` |
| otaId | `HE_DTV_W23A_AFADATAA` |
| Internal storage free | **~0.30 / 1.44 GB** on the app/data partition (nearly full) |
| Region / UI language | Romania — **interface already in Romanian** |

## Why two version numbers

- `10.3.2-36` is the **webOS version string** shown in *TV Information*.
- `33.31.90` is the **OTA firmware build**, shown in *Settings → Support → Software Update*.

The root tools and the [CanI.RootMy.TV](https://cani.rootmy.tv/?q=43UR78003LK) checker compare the
**`33.31.xx` build**, so that is the number that matters. This unit reports `33.31.90`.

## Romanian note

Because this is a Romanian-region set, the **stock webOS interface is already fully in
Romanian**. That matters for any "replace the home screen" idea: the popular rooted launchers
(Luma, Glasshouse Home) are **English-only**, so swapping the launcher would have traded away
the Romanian home screen. With root off the table, this is moot — the stock Romanian UI stays.
