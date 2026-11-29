# ALMR-Liddell
A native ARM64 Android port of Alice: Madness Returns, powered by Xbox 360 static recompilation through ReXGlue, with Vulkan rendering via Renut. Bringing Wonderland to Android.
# ALMR-Liddell (`v0.1.0-beta`)

Native recompiled implementation for Android powered by ReXGlue and Vulkan rendering.

> **Disclaimer:** This repository does not include or distribute any copyrighted game files, textures, audio, or assets. You must provide the files extracted from your own legal copy of the game.

---

## Recommended Requirements
* **OS:** Android 10 or higher with **Vulkan 1.1+** support.
* **SoC / GPU:** Qualcomm Snapdragon with **Adreno** GPU (includes a built-in Mesa Turnip driver; also supports loading a custom `.so` driver or using the system Vulkan driver).
* **Storage:** ~8 GB of free space for the `game_root` folder and local pipeline cache.

---

## Installation & Setup Guide

1. **Download and install the APK**
   * Head over to the **Releases** section of this repository, download **`ALMR-Liddell-v0.1.0-beta.apk`**, and install it on your Android device.

2. **Initialize the data directories**
   * Launch **ALMR-Liddell** once so Android creates the app's internal data folder, then close it.
   * On the left panel, you will see `✗ Falta contenido en game_root` — this is expected before copying your files.

3. **Copy the game files (`game_root`)**
   * Connect your phone to a PC via USB (or use a file manager with `Android/data` access, such as *ZArchiver* or *FV File Explorer*).
   * Navigate to:
     `Android/data/com.alice.android/files/`
   * Create a folder named **`game_root`** (if it doesn't already exist) and copy all contents from your legal copy of the game inside it so the final path looks like this:
     `Android/data/com.alice.android/files/game_root/`

4. **Configure the launcher and play**
   * Open **ALMR-Liddell** again and verify that the status card displays **`✓ Carpeta game_root lista`**.
   * On the right panel, select your preferred **Game Language** and pick a **Quick Profile** suited for your hardware.
   * Tap the green **JUGAR** (Play) button.
   * *Note:* On first boot, the app will generate `renut_pipelines.bin` locally (all 29,701 shaders are already precompiled inside the APK to prevent missing enemies, broken lighting, or black textures).

---

## What's Included in `v0.1.0-beta`
* **29,701 Precompiled Shaders:** Full rendering of environments, characters, enemies, and lighting right out of the box.
* **Built-in Mesa Turnip Vulkan Driver:** Enabled by default for Adreno GPUs, with a launcher toggle to switch to a custom `.so` driver or the system driver.
* **In-Launcher Graphics Tweaks:** Adjust internal resolution (`640x360` up to `1280x720`), anisotropic filtering, dynamic lights, particles, shadows, and clear the pipeline cache anytime.
* **Full Input & Audio Support:** Play with **on-screen touch controls** or connect a **Bluetooth / USB gamepad** out of the box, alongside full audio playback.

---

## Bug Reports & Device Compatibility
If you run into issues or want to share performance results on your device, please open an **Issue** in this repository and include:
* **Device model and GPU** (e.g., *Snapdragon 6 Gen 1 / Adreno 710*).
* **Quick Profile and Vulkan driver** selected in the launcher.
* The latest **`.log`** file generated inside `Android/data/com.alice.android/files/user/logs/`.
* ## Performance Notes & Known Behavior
* **Shader & Pipeline Compilation Stutter:** Even though 29,701 shaders are precompiled inside the APK, your device's Vulkan driver still has to build local pipelines (`renut_pipelines.bin`) the first time you enter new areas or trigger certain visual effects. Brief frame drops or micro-stutters during initial traversal are normal and will smooth out once those areas are cached.
