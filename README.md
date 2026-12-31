<div align="center">
  <img src="assets/icon-512x512.png" alt="RustXDisplay Icon" width="88" />
  <h1>RustXDisplay</h1>
  <p><strong>Turn any Android phone or tablet into a low-latency wired USB second monitor, touchpad, and macro pad for Windows.</strong></p>
  <p>
    <a href="https://github.com/nicoardi08/rustxdisplay-release/releases"><strong>Download Latest Release</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="#how-to-set-up--use">How to Set Up</a>
    &nbsp;&middot;&nbsp;
    <a href="#screenshots">Screenshots</a>
    &nbsp;&middot;&nbsp;
    <a href="PRIVACY_POLICY.md">Privacy Policy</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/nicoardi08/rustxdisplay-release/issues">Report an Issue</a>
  </p>
  <br />
  <img src="assets/feature-graphic-1024x500.png" alt="RustXDisplay by VoxelForge" width="100%" />
</div>

---

## Download Installer

Get the latest Windows desktop binaries and SHA-256 checksums on the **[Releases](https://github.com/nicoardi08/rustxdisplay-release/releases)** page. Every Windows package is self-contained and bundles `RustXDisplay.exe`, Google ADB `platform-tools`, and the optional built-in `VoxelForgeVDD` virtual screen driver. Install the Android companion app from **Google Play**.

| Package | Platform | Best For |
| :--- | :--- | :--- |
| **`RustXDisplay-Setup-x.x.x-x64.exe`** | Windows 10 / 11 (x64) | **Recommended.** Per-user install with no admin prompt required (or all-users on choice) + Start Menu / Desktop shortcuts. |
| **`RustXDisplay-Portable-x.x.x-x64.zip`** | Windows 10 / 11 (x64) | Extract anywhere and run `RustXDisplay.exe` with no installation. |
| **`SHA256SUMS.txt`** | Windows | Verify desktop download integrity after download. |

> [!NOTE]
> **Windows SmartScreen:** Because this free release is not signed with a paid EV code-signing certificate yet, Windows SmartScreen may show *"Windows protected your PC"*. Click **More info** -> **Run anyway**, and verify the SHA-256 hash against `SHA256SUMS.txt`:
> ```powershell
> Get-FileHash .\RustXDisplay-Setup-0.0.2-x64.exe -Algorithm SHA256
> ```

---

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshot-01-usb-console-1920x1080.png" alt="USB Console and Live Diagnostics" width="100%" />
      <br />
      <strong>USB Console &amp; Live Diagnostics</strong><br />
      <sub>At-a-glance USB, ADB, PC link, and battery temperature status on a compact zero-scroll layout.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshot-02-extended-touch-1920x1080.png" alt="Extended Desktop with Touch and Mousepad Input" width="100%" />
      <br />
      <strong>Extended Desktop + Touch &amp; Mousepad</strong><br />
      <sub>Mirror any monitor immediately, or extend with the built-in virtual screen and control Windows directly from your phone.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshot-03-macro-pad-1920x1080.png" alt="Double-Tap 8-Button Macro Pad" width="100%" />
      <br />
      <strong>Double-Tap 8-Button Macro Pad</strong><br />
      <sub>Trigger media keys, volume controls, and custom Windows hotkeys; long-press any pad to customize.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshot-04-desk-clock-eco-1920x1080.png" alt="Long-Press Desk Clock and Eco Mode" width="100%" />
      <br />
      <strong>Desk Clock &amp; Eco / Thermal Guard</strong><br />
      <sub>OLED-friendly dimmed standby clock with pixel shift, 30fps Eco cap, and automatic battery thermal protection.</sub>
    </td>
  </tr>
</table>

---

## How to Set Up & Use

### Step 1: Install RustXDisplay on Windows
1. Download **`RustXDisplay-Setup-0.0.2-x64.exe`** (or the Portable ZIP) from **[Releases](https://github.com/nicoardi08/rustxdisplay-release/releases)**.
2. Run the installer and launch **RustXDisplay**.

### Step 2: Enable USB Debugging on Android
1. On your phone, open **Settings -> About phone** and tap **Build number** 7 times to unlock **Developer options**.
2. Open **Settings -> System -> Developer options** and enable **USB debugging**.
3. Connect your phone to your PC with a USB data cable and tap **Allow** on the USB debugging authorization dialog.

### Step 3: Install & Launch the Android Companion App
1. Install **RustXDisplay** on your Android phone from **Google Play**.
2. Open **RustXDisplay** on your phone (or click **Open Phone App** in the Windows app's **Android Phone (USB)** panel).

### Step 4: Mirror or Extend Your Desktop
- **Mirror Mode (Zero Drivers):** Select any existing Windows monitor and click **Start Display Stream**.
- **Extended Virtual Screen (Optional):** Open the **Virtual Screen** tab, install the bundled `VoxelForgeVDD` user-mode driver once, turn on the virtual screen, select it, and click **Start Display Stream**. It leaves your GPU drivers untouched and unplugs cleanly when you close the app.

### Step 5: In-Stream Phone Controls

| Gesture | Action |
| :--- | :--- |
| **Single tap** | Toggle the quick HUD bar (Keyframe, Touch Mode, Mousepad Mode, Eco Mode). |
| **Double tap** | Open or close the customizable 8-button **Macro Pad** (long-press any button to edit). |
| **Long press** | Enter dimmed OLED-friendly **Desk Clock / Standby** view (tap anywhere to wake). |

---

## Requirements

- **Windows:** Windows 10 or Windows 11 (64-bit / x64)
- **Android:** Android 7.0 (API 24) or higher with USB Debugging enabled

## Privacy & Support

- **Local-First Streaming:** All video frames, touch/mousepad input, and macro commands stay strictly over your local USB cable (or optional local Wi-Fi) with no user accounts or cloud servers. The free Android app displays a compact Google AdMob banner only on the idle home screen (hidden and paused during streaming and Desk Clock mode).
- **Privacy Policy:** [PRIVACY_POLICY.md](PRIVACY_POLICY.md)
- **License:** [MIT License](LICENSE) &copy; 2026 VoxelForge ([nicoardi08](https://github.com/nicoardi08))
- **Bug Reports & Feedback:** [GitHub Issues](https://github.com/nicoardi08/rustxdisplay-release/issues)
