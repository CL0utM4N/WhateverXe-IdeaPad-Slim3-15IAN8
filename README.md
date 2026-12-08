# WhateverXe for Lenovo IdeaPad Slim 3 15IAN8

A small patch set on top of [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) that enables graphics acceleration on the internal screen of the Lenovo IdeaPad Slim 3 15IAN8. Upstream WhateverXe on its own leaves this laptop on the basic firmware framebuffer (7 MB VRAM, no Metal).

Everything else, including installation, configuration, supported GPUs, known issues and the graphics package, is upstream's work. See the [original repository](https://github.com/b00t0x/WhateverXe) and [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics).

## Target laptop

| | |
|---|---|
| Model | Lenovo IdeaPad Slim 3 15IAN8 (82XB) |
| CPU | Intel Core i3-N305 (Alder Lake-N) |
| iGPU | Intel UHD Graphics `8086:46D0`, revision 0 |
| Internal display | 1920×1080 eDP on DDI A, 8 bpc, 2 lanes |
| Firmware | VBT `panel_type = 255` (no PnP-ID match); DVMT fixed at 60 MB |
| macOS | Tahoe 26.7 |

## Current version: 0.8.7-ideapad

Based on upstream **0.8.7**. Use it with **WhateverXe Graphics 0.4.6**, and load **AMFIAnchor 0.1.2** and `AMFIAnchorInjector.kext` as upstream describes.

1. **Internal panel recognised when `panel_type` is 255.** Upstream 0.8.x picks the panel by PnP ID. When there is no ID match, it accepts the panel only if all 16 VBT panel profiles agree. On this laptop they agree on everything except the backlight PWM frequency (900 Hz in four profiles, 200 Hz in the others), so upstream treats the laptop as having no internal panel. This version ignores a difference in PWM frequency alone, only in that no-ID fallback, and uses profile 0's frequency. The firmware's live backlight setting takes priority anyway. Panels matched by ID or chosen explicitly by the VBT still use upstream's strict check. Covered by new cases in `tests/firmware_panel_identity.cpp`.
2. **Internal screen only.** When an eDP panel is present, the VBT's USB-C/DP outputs are dropped. This avoids a display-clock failure during the first panel mode set, seen in 0.7.0. **USB-C display output is disabled.** Upstream 0.8.x may have fixed the underlying problem, so boot with `-wex-edp-typec` to keep those outputs and test them.

Upstream 0.8.x now handles four of the earlier fixes listed below (CTL2 bit 3, eDP boot port mode, aperture rounding, display wake), so they were dropped in favour of upstream's code.

Required boot-args (from upstream): `-allow3d -disablegfxfirmware`, plus `-igfxdvmt` and the 60 MB framebuffer properties, because DVMT is fixed at 60 MB on this laptop.

## Previous versions

### 0.7.0-ideapad

Based on upstream **0.7.0**. Used with WhateverXe Graphics 0.4.0 and AMFIPass 1.4.1 Mod. These are the six fixes from [WhateverXe issue #22](https://github.com/b00t0x/WhateverXe/issues/22) by diaayousef2-cyber:

1. Treat VBT `panel_type` 255 as profile 0 when every profile fact except the PWM frequency matches.
2. Accept `TRANS_DDI_FUNC_CTL2` bit 3 (CMTG secondary mode) on the panel transcoder.
3. Set the eDP boot port's mode to 1 at firmware handoff.
4. Keep only the internal panel when one exists (disables USB-C display output).
5. Round the framebuffer aperture up to whole pages.
6. Keep interrupts in hotplug-only mode on display wake until pipe A is running.

## Builds

Each version is tagged (`0.8.7-ideapad`, `0.7.0-ideapad`). GitHub Actions builds every push to `main` with upstream's own CI. Each run includes upstream's full test suite and produces RELEASE and DEBUG ZIPs under the kext's real version (for example `WhateverXe-0.8.7-RELEASE.zip`).

## License

WhateverXe is BSD-3-Clause; see [LICENSE.txt](LICENSE.txt). The original code and all copyright belong to b00t0x and the WhateverGreen authors. This repository only adds the changes described above.
