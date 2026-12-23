# Permux Linux

**Debian 13 for the ASUS Chromebook CM14 / CM1406 (MediaTek MT8189, board `google,tarkin`)**, with a custom Linux kernel,
GPU drivers and its own installer.

Permux turns this ARM Chromebook into a complete Debian laptop: KDE Plasma on Wayland, or XFCE on Xorg, chosen at install time.
It starts with the Chromebook's own kernel in reserve, never touches the firmware, and updates through its own signed APT repository.

| | |
|---|---|
| Source code, scripts, kernel patches and documentation | [permuxlinux/permux](https://github.com/permuxlinux/permux) |
| Installer image (`.img.xz`) | [Releases](https://github.com/permuxlinux/releases/releases) |
| Website and full guide (in French) | [permux.qd.je](https://permux.qd.je/) |
| APT repository | [apt.permux.qd.je](https://apt.permux.qd.je/) |
| Website source | [permuxlinux/website](https://github.com/permuxlinux/website) |

## What works

- **OpenGL** through our Panfrost (Mesa) build: OpenGL 3.3, 4.3 on request. Stable on the real device.
- **Vulkan** through a community Mali-G57 driver, with our fixes. Experimental.
- **Hardware video decoding** (H.264, VP9) through VA-API.
- Screen, HDMI, keyboard, touchpad, Wi-Fi, Bluetooth, speakers and microphone.
- Suspend on an internal-storage install; trial boot for new kernels.
- Optional Android apps with Waydroid (KDE, experimental).

## Getting started

1. Read the [wiki](https://github.com/permuxlinux/wiki/blob/main/INSTALL.md) OR the[developper guide](https://github.com/permuxlinux/permux/tree/main/docs) (may be not updated).
2. Download `permux-installer.img.xz` from the [Releases](https://github.com/permuxlinux/releases/releases).
3. Write the image to a USB drive, boot it on the CM14 and follow the installer.

To build Permux yourself, start with [docs/build.md](https://github.com/permuxlinux/permux/blob/main/docs/build.md).
Developers and AI agents should read [AGENTS.md](https://github.com/permuxlinux/permux/blob/main/AGENTS.md) and
[UPDATE_THINGS.md](https://github.com/permuxlinux/permux/blob/main/UPDATE_THINGS.md) first.

## Credits

Permux builds on the work of [Lenovo Slim 3 Chromebook Omarchy](https://github.com/zoan37/lenovo-slim3-chromebook-omarchy),
[Velvet OS](https://velvet-os.github.io/), the [postmarketOS port for Tarkin](https://github.com/lino739815-ai/postmarketOS-sur-Google-Tarkin-CM1406-MT8189),
[mesa-panvk-g57](https://github.com/ut-slayer/mesa-panvk-g57), the Linux kernel, Mesa and Debian.
The full list with authors and licences is in [ACKNOWLEDGEMENTS.md](https://github.com/permuxlinux/permux/blob/main/ACKNOWLEDGEMENTS.md).
