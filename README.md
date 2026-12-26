# hyprland-enhancements

Patches for **Aquamarine** and **Hyprland** implementing Retina-style 2× supersampled fractional scaling (hardware KMS display-plane scaling + 2-pass separable GPU downsampling) and macOS-style trackpad gesture & scrolling physics.

## Patches

| Patch | Target Base | Summary |
| --- | --- | --- |
| `patches/0001-aquamarine-drm-hardware-plane-scaling.patch` | Aquamarine `v0.16.0` | Exposes DRM/KMS atomic hardware display-plane scaling (`SRC_W`/`SRC_H` vs `CRTC_W`/`CRTC_H`) so a supersampled primary framebuffer can be downscaled directly by the display controller when supported. Negotiates protocol versions with the parent compositor in nested mode. |
| `patches/0002-hyprland-supersample-2x-hw-and-dcp-gpu.patch` | Hyprland `v0.57.2` | Decouples render resolution from physical display resolution on fractional-scaled DRM monitors (`1.01 < scale < 1.99`). Clients render at true integer `2×` logical scale (e.g. `5760×3240` for a `2880×1620` logical desktop on 4K `3840×2160` @ `1.3333×`) and downsample via hardware KMS scaling (`hw-kms`) or a 2-pass separable GPU shader (`gpu-2pass`) with selectable reconstruction filters. |
| `patches/0003-hyprland-macos-gesture-physics.patch` | Hyprland `v0.57.2` (on top of `0002`) | Native trackpad gesture and scrolling physics: logarithmic rubberband resistance (`f(x, d) = (x * d * c) / (d + c * x)`), velocity-adaptive per-vblank exponential tracking filter smoothing 90 Hz trackpad input on 240 Hz displays, sub-pixel drag positioning without redundant client configures, velocity + distance commit/cancel thresholds, edge rebound springs, virtual empty-neighbor glide, and full-desktop sliding below the top bar with a matte-black divider. |
| `patches/0004-hyprland-output-geometry.patch` | Hyprland `v0.57.2` (requires `0002`) | Report the actual output mode and applied fractional scale to monitor configuration tools instead of the internal 2× render buffer. Works with hardware and GPU downsampling. |

### Utilities

- `tools/probe_drm.c` — Small `libdrm` helper to inspect `/dev/dri/card*` framebuffer dimension limits and cursor capabilities (`cc -O2 tools/probe_drm.c $(pkg-config --cflags --libs libdrm) -o probe_drm`).

## Configuration

Apply the patches to the tags below and build Hyprland against the patched Aquamarine. These are source changes, not a plugin. For a Lua config:

```lua
hl.config({
    render = {
        supersample_2x = 3,      -- 0 off (default), 1 auto on DRM, 2 force GPU, 3 hardware only
        supersample_filter = 0,  -- 0 Catmull-Rom, 1 Lanczos 2, 2 Mitchell
    },
})
```

Inspect active supersampling status with `hyprctl monitors`, which reports e.g.:

```text
supersample: gpu-2pass (5760x3240 -> 3840x2160)
```

or `hw-kms (...)` when hardware KMS plane scaling is active.

Use `3` to request hardware scaling without the two-pass GPU fallback. If the DRM test or modeset fails, Hyprland restores the original output size and fractional scale. `hyprctl -j monitors | jq '.[] | {name, supersample}'` should show `hw-kms` when the plane scales the framebuffer or `none` when normal scaling is in use. A nested session cannot test the DRM plane. Hardware scaling still requires rendering the larger framebuffer.

## Compare in a window

From a Wayland desktop with `foot` installed, run `tools/try-nested.sh /path/to/patched/Hyprland`. Use a build linked to the patched Aquamarine (check `ldd` before launching). The preview uses a temporary home and runtime directory, no physical seat, and a 4/3 scale. Press **1** for normal fractional rendering, **2** for Catmull-Rom, **3** for Lanczos 2, **4** for Mitchell, and **Esc** to close it.

Forced GPU mode also works on the nested Wayland backend. The host may rescale the preview window. This compares the renderer, not DRM plane support, battery draw, or native touchpad handling. On a real output, auto mode tests the plane before using it. It falls back to GPU rendering if the driver rejects the larger buffer. At 4/3 scale, rendering at 2× requires about 2.25 times as many pixels per full frame before downsampling.

## Applying the Patches

```bash
# 1. Aquamarine (v0.16.0)
git clone --branch v0.16.0 --depth 1 https://github.com/hyprwm/aquamarine.git
git -C aquamarine apply /path/to/hyprland-enhancements/patches/0001-aquamarine-drm-hardware-plane-scaling.patch

# 2. Hyprland (v0.57.2)
git clone --branch v0.57.2 --depth 1 https://github.com/hyprwm/Hyprland.git
git -C Hyprland apply /path/to/hyprland-enhancements/patches/0002-hyprland-supersample-2x-hw-and-dcp-gpu.patch
git -C Hyprland apply /path/to/hyprland-enhancements/patches/0003-hyprland-macos-gesture-physics.patch
git -C Hyprland apply /path/to/hyprland-enhancements/patches/0004-hyprland-output-geometry.patch
```

With `0004`, `hyprctl monitors` (text and JSON), Lua monitor dimensions and scale, and Wayland output management agree on the display settings. For example, `hyprmoncfg` can save and reapply `3024×1964` at `1.33333×` instead of trying to set `4536×2946` at `2×`. The `supersample` line still shows the render size and downsampling path. Applications still render at 2× when supersampling is active.

## Related Repositories

- **[config](https://github.com/DjDeveloperr/config)** — Full Omarchy / Hyprland Lua config and `hypr-workspace-clip` plugin.
- **[libglass](https://github.com/DjDeveloperr/libglass)** — 240 Hz Liquid Glass compositor plugin for Hyprland.
- **[clearstem](https://github.com/aurora-silicon/clearstem)** — CoreText-inspired text rendering (`freetype2`, `cairo`, `gtk4`).
- **[kineticd](https://github.com/aurora-silicon/kineticd)** — Sigmoid input physics daemon.
