# eggnostic-alpha

**eggnostic-alpha** is a client-side Forge 1.12.2 mod and companion Android app that replaces desktop MCEF/Chromium with an Android `WebView` streamed over a local loopback TCP bridge. It allows **WebDisplays** to load and run on Android Minecraft launchers such as **PojavLauncher** and **Zalith Launcher 2** without desktop native libraries.

---

## Alpha Notice

This project is an early, experimental alpha (`0.1.0-alpha`).
* Expect rough edges, latency, and occasional dropped frames.
* Video playback capture relies on Android's `PixelCopy` API (Android 8.0 / API 26+) with a `Canvas` fallback.
* Because `PixelCopy` reads the composited window surface, status bars or floating overlays covering the companion `WebView` can appear in captured frames.
* DRM-protected video streams are not supported.

---

## How It Works

Instead of embedding desktop Chromium inside the JVM, Eggnostic splits rendering into two parts communicating over localhost:

```text
+-----------------------------------+        127.0.0.1:17865        +-----------------------------------+
|      Minecraft 1.12.2 (Forge)     | <---------------------------> |        eggnostic-companion        |
|          eggnostic-alpha          |   Control Opcodes & RGBA      |          (Android APK)            |
|  - MCEF API Shim (modid: "mcef")  |       (EGGNET/1)              |  - Hardware-accelerated WebView   |
|  - TCP Loopback Server            |                               |  - PixelCopy / Canvas Capture     |
+-----------------------------------+                               +-----------------------------------+
```

1. **Mod (`eggnostic-alpha`)**: Runs a loopback TCP `ServerSocket` on `127.0.0.1:17865` and implements the `net.montoyo.mcef.api` interfaces plus a dummy `mcef` mod entry to satisfy WebDisplays' dependency check.
2. **Companion App (`eggnostic-companion.apk`)**: Connects as a TCP client, executes browser control opcodes (create, navigate, resize, JS, mouse, keyboard), and streams captured RGBA frames back to the mod over opcode `100`.

---

## Installation

1. Download the pre-built `eggnostic-alpha-0.1.0-alpha.jar` and `eggnostic-companion.apk` from the **Releases** page.
2. Install `eggnostic-companion.apk` on your Android device.
3. Place `eggnostic-alpha-0.1.0-alpha.jar` and **WebDisplays (1.12.2)** into your launcher's `mods/` folder.
   * **Do not** install the desktop version of MCEF alongside it.
4. Launch `eggnostic-companion` and start Minecraft 1.12.2 via PojavLauncher or Zalith Launcher 2.

---

## Credits

* Inspired by **MCEF** and **WebDisplays** by `montoyo`.
