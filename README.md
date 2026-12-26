# hyprland-enhancements

Patches for **Aquamarine** and **Hyprland** implementing Retina-style 2× supersampled fractional scaling (hardware KMS display-plane scaling + 2-pass separable GPU downsampling) and macOS-style trackpad gesture & scrolling physics.

## Patches

| Patch | Target Base | Summary |
| --- | --- | --- |
| `patches/0001-aquamarine-drm-hardware-plane-scaling.patch` | Aquamarine `v0.16.0` | Exposes DRM/KMS atomic hardware display-plane scaling (`SRC_W`/`SRC_H` vs `CRTC_W`/`CRTC_H`) so a supersampled primary framebuffer can be scanned out and downscaled directly by the display controller when supported. |
| `patches/0002-hyprland-supersample-2x-hw-and-dcp-gpu.patch` | Hyprland `v0.57.2` | Decouples render resolution from physical display resolution on unrotated, fractional-scaled DRM monitors (`1.01 < scale < 1.99`). Clients render at true integer `2×` logical scale (e.g. `5760×3240` for a `2880×1620` logical desktop on 4K `3840×2160` @ `1.3333×`) and downsample via hardware KMS scaling (`hw-kms`) or a 2-pass separable GPU shader (`gpu-2pass`) with selectable reconstruction filters. |
| `patches/0003-hyprland-macos-gesture-physics.patch` | Hyprland `v0.57.2` (on top of `0002`) | Native trackpad gesture and scrolling physics: logarithmic rubberband resistance (`f(x, d) = (x * d * c) / (d + c * x)`), velocity-adaptive per-vblank exponential tracking filter smoothing 90 Hz trackpad input on 240 Hz displays, sub-pixel drag positioning without redundant client configures, velocity + distance commit/cancel thresholds, edge rebound springs, virtual empty-neighbor glide, and full-desktop sliding below the top bar with a matte-black divider. |

### Utilities

- `tools/probe_drm.c` — Small `libdrm` helper to inspect `/dev/dri/card*` framebuffer dimension limits and cursor capabilities (`cc -O2 tools/probe_drm.c $(pkg-config --cflags --libs libdrm) -o probe_drm`).

## Configuration

After building and running the patched Aquamarine + Hyprland, set this in `hyprland.lua`:

```lua
hl.config({
    render = {
        supersample_2x = 1,     -- 0: off, 1: try KMS first, 2: use the GPU path
        supersample_filter = 0, -- 0: Catmull-Rom, 1: Lanczos2, 2: Mitchell
    },
})
```

Inspect active supersampling status with `hyprctl monitors`, which reports e.g.:

```text
supersample: gpu-2pass (5760x3240 -> 3840x2160)
```

or `hw-kms (...)` when hardware KMS plane scaling is active.

## Applying the Patches

```bash
# 1. Aquamarine (v0.16.0)
git clone --branch v0.16.0 --depth 1 https://github.com/hyprwm/aquamarine.git
git -C aquamarine apply /path/to/hyprland-enhancements/patches/0001-aquamarine-drm-hardware-plane-scaling.patch

# 2. Hyprland (v0.57.2)
git clone --branch v0.57.2 --depth 1 --recurse-submodules https://github.com/hyprwm/Hyprland.git
git -C Hyprland apply /path/to/hyprland-enhancements/patches/0002-hyprland-supersample-2x-hw-and-dcp-gpu.patch
git -C Hyprland apply /path/to/hyprland-enhancements/patches/0003-hyprland-macos-gesture-physics.patch
```

## Related Repositories

- **[config](https://github.com/DjDeveloperr/config)** — Full Omarchy / Hyprland Lua config and `hypr-workspace-clip` plugin.
- **[libglass](https://github.com/DjDeveloperr/libglass)** — 240 Hz Liquid Glass compositor plugin for Hyprland.
- **[clearstem](https://github.com/aurora-silicon/clearstem)** — CoreText-inspired text rendering (`freetype2`, `cairo`, `gtk4`).
- **[kineticd](https://github.com/aurora-silicon/kineticd)** — Sigmoid input physics daemon.
