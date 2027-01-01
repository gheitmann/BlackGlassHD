# Black Glass HD for MediaPortal 1.39

## Original project

- Original repository: https://github.com/Tgxcorporation/blackglass
- Original author(s): Tgx
- Licence: No licence file in the upstream repository; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Black Glass HD** skin (upstream 2.8.1 by Tgx) to
MediaPortal 1.39, x86 and x64.

## Status

| Item | Value |
|---|---|
| Version | 2.8.1.999 (port) |
| Package | `BlackGlassHD-2.8.1.999-MP139.mpe1`, 75,433,968 bytes, 2,167 files |
| Resolution | 1920x1080 original layout |
| Static audit | 388 XML files, 0 parse errors, 0 missing includes |
| Client test | x64 and x86: `Main: Skin is Black Glass HD using theme Skin default`; Basic Home renders the original dark tile wall with clock/date and selected `My TV` label |
| Package probe | MPE1 install/uninstall probe: all 2,167 files installed and removed, no leftover files |
| Extension GUID | `7b4956df-b7b5-46ef-8e70-500ebd1e4760` (original) |

## Changes

- Restored the MediaPortal 1.39 kernel includes `common.time.xml`,
  `common.settings.xml`, `common.overlay.xml`, plus the shared plugin overlay
  stubs (`MP-MyTorrents.common.overlay.xml`, `TVSeries.Overlay.xml`) and
  missing shared media assets from the base Black Glass 1.39 port.
- Added the missing `common.window.accessories.xml` and
  `MediaBrowser.Details.MediaInfo.xml` includes.
- Updated legacy window IDs to MediaPortal 1.39 IDs: `topbarhome` 3004 -> 3005,
  `MediaTipOverlay` 7979 -> 79800, `myEmulators` 2497 -> 50910,
  `ScreenControl` 7975 -> 3359, `VolumeControl` 7971 -> 3362 and the Trakt
  list/related windows (87270->87276, 87277->87263, 87278->87262).
- Mapped undefined `mediastream9c`/`mediastream10c` fonts to the existing
  `font9`/`font10` set.
- Complete original skin content is retained; no artwork or window layouts were
  removed.

## Known limits

- Runtime tests cover Basic Home; plugin windows whose plugins are not
  installed in the test client are retained as shipped.
- Source is the 1920x1080 upstream tree; scaling is handled by MediaPortal 1.39.

## Origin

Upstream source: https://github.com/Tgxcorporation/blackglass (commit `d6f7a09`).
Licence and attribution: see `NOTICE.md`.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`BlackGlassHD-2.8.1.999-MP139.mpe1`, then select Black Glass HD in the skin
settings.

## MyFilms skin interface version header (2.8.2.0)

`MyFilms.xml` now carries the `<controls><settings><skininterfaceversion>` block (version 1.0) that the MyFilms plugin reads on every skin change. Without it the plugin shows the "Your MyFilms skin should be updated ... Required Version 'V1.0'" dialog.

Package 2.8.2.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.
