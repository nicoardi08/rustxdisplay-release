<div align="center">
  <img src="assets/icon-512x512.png" alt="RustXDisplay Icon" width="88" />
  <h1>RustXDisplay</h1>
  <p><strong>Turn any Android phone or tablet into a low-latency wired USB second monitor, touchpad, and macro pad for Windows.</strong></p>
  <p>
    <a href="https://github.com/nicoardi08/rustxdisplay-release/releases"><strong>Download Latest Release</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://play.google.com/store/apps/details?id=com.na.rustxdisplay"><strong>Google Play (Android)</strong></a>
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

Get the latest Windows desktop binaries and SHA-256 checksums on the **[Releases](https://github.com/nicoardi08/rustxdisplay-release/releases)** page. Every Windows package is self-contained and bundles `RustXDisplay.exe`, Google ADB `platform-tools`, and the optional built-in `VoxelForgeVDD` virtual screen driver. Install the Android companion app from **[Google Play](https://play.google.com/store/apps/details?id=com.na.rustxdisplay)**.

| Package | Platform | Best For |
| :--- | :--- | :--- |
| **`RustXDisplay-Setup-x.x.x-x64.exe`** | Windows 10 / 11 (x64) | **Recommended.** Per-user install with no admin prompt required (or all-users on choice) + Start Menu / Desktop shortcuts. |
| **`RustXDisplay-Portable-x.x.x-x64.zip`** | Windows 10 / 11 (x64) | Extract anywhere and run `RustXDisplay.exe` with no installation. |
| **`SHA256SUMS.txt`** | Windows | Verify desktop download integrity after download. |

> [!NOTE]
> **Windows SmartScreen:** Because this free release is not signed with a paid EV code-signing certificate yet, Windows SmartScreen may show *"Windows protected your PC"*. Click **More info** -> **Run anyway**, and verify the SHA-256 hash against `SHA256SUMS.txt`:
> ```powershell
> Get-FileHash .\RustXDisplay-Setup-1_0_0+13-x64.exe -Algorithm SHA256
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
1. Download **`RustXDisplay-Setup-1_0_0+13-x64.exe`** (or extract **`RustXDisplay-Portable-1_0_0+13-x64.zip`**) from **[Releases](https://github.com/nicoardi08/rustxdisplay-release/releases)**.
2. Run the installer and open **RustXDisplay**.

### Step 2: Connect Your Android Phone
1. On your phone, open **Settings -> About phone** and tap **Build number** 7 times to unlock **Developer options**.
2. Open **Settings -> System -> Developer options** and turn on **USB debugging**.
3. Install **RustXDisplay** on your phone from **[Google Play](https://play.google.com/store/apps/details?id=com.na.rustxdisplay)**.
4. Plug your phone into your PC using a USB data cable and tap **Allow** on the USB debugging prompt.
5. Open **RustXDisplay** on your phone (or click **Open Phone App** in the Windows app's **Android Phone (USB)** panel once your phone appears as connected).

---

### Step 3A: Mirror an Existing Monitor (No Driver Needed)
Use this mode if you want your phone to mirror an existing Windows screen right away with zero driver installation:

1. Stay on the **Extend Monitor** tab at the top of RustXDisplay.
2. On the **Display Stage**, click the physical screen you want to mirror (for example, **Monitor 1 ... Main**).
3. *(Optional)* Adjust **Video Quality for Phone**:
   - Pick **Media 480p (24fps)** for older or smaller phones to save battery and reduce heat, or **Standard 720p** for sharper text.
   - Or choose a custom **Resolution**, **Frame rate**, and **Bitrate**.
4. Click the orange **`Start Mirroring Monitor 1 (...)`** button. Your phone will begin displaying the screen within a second.
5. Click **`Stop Display Stream`** when finished (unplugging the USB cable also stops the stream automatically).

---

### Step 3B: Create & Extend a Virtual Second Monitor (Built-in VoxelForge Virtual Display)
Use this mode if you want your phone to act as an **independent extra Windows monitor** where you can drag chat windows, docs, music players, or terminals off your main screen:

1. Click the **Virtual Screen** tab at the top of RustXDisplay.
2. Under **VoxelForge Built-in Virtual Display**, click **`Install Built-in Driver`** and approve the Windows UAC prompt **once**.
   - This installs a lightweight user-mode virtual display driver and leaves your existing GPU drivers and main monitor resolution untouched.
3. Click **`Turn On Virtual Screen`** (no UAC prompt is needed after installation).
4. If Windows defaults the newly created screen to Duplicate (`1|2`), click **`Switch to Extend (1 | 2)`** directly inside RustXDisplay.
5. *(Optional)* Customize the virtual screen:
   - Edit resolutions or refresh rates in the **Virtual Screen** tab and click **`Apply Modes Live`**.
   - Click **`Display Settings`** on the **Extend Monitor** tab to open Windows Display Settings and drag the virtual monitor to the left, right, or bottom of your main monitor.
6. Switch back to the **Extend Monitor** tab, click the **Virtual** monitor tile on the **Display Stage** (click **`Refresh`** if it does not appear immediately), and click **`Start Extending Monitor N (...)`**.
7. Drag any Windows window off the edge of your main monitor onto your phone screen.
8. When finished, click **`Stop Display Stream`** and **`Turn Off Virtual Screen`**, or simply close RustXDisplay.
   - By default, RustXDisplay automatically unplugs the virtual screen when you close the app so Windows never keeps ghost monitors or loses your mouse cursor.
   - To remove the driver completely anytime, open the **Virtual Screen** tab and click **`Uninstall Built-in Driver`**.

---

### Step 4: In-Stream Phone Controls

| Gesture | Action |
| :--- | :--- |
| **Single tap** | Toggle the quick HUD bar (**Keyframe**, **Touch**, **Mousepad**, **Eco**). |
| **Double tap** | Open or close the customizable 8-button **Macro Pad** (long-press any button to edit its label or Windows hotkey). |
| **Long press** | Enter dimmed OLED-friendly **Desk Clock / Standby** view (tap anywhere to wake). |

---

## Requirements

- **Windows:** Windows 10 or Windows 11 (64-bit / x64)
- **Android:** Android 7.0 (API 24) or higher with USB Debugging enabled

## Privacy & Support

- **Local-First Streaming:** All video frames, touch/mousepad input, and macro commands stay strictly over your local USB cable (or optional local Wi-Fi) with no user accounts or cloud servers. The free Android app displays a compact Google AdMob banner only on the idle home screen (hidden and paused during streaming and Desk Clock mode).
- **Privacy Policy:** [PRIVACY_POLICY.md](PRIVACY_POLICY.md)
- **License:** [MIT License](LICENSE) &copy; 2026 VoxelForge ([nicoardi08](https://github.com/nicoardi08))
- **Third-Party Notices & Attributions:** [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) (includes [VirtualDrivers/Virtual-Display-Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) MIT reference)
- **Bug Reports & Feedback:** [GitHub Issues](https://github.com/nicoardi08/rustxdisplay-release/issues)
