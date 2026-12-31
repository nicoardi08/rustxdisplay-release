# Privacy Policy for RustXDisplay

**Effective Date:** December 31, 2026  
**Developer:** VoxelForge (nicoardi08)  
**Contact:** https://github.com/nicoardi08

## 1. Overview
RustXDisplay is a local wired USB and local-network display receiver that turns an Android device into a secondary monitor, touch/mousepad input, and macro pad for a Windows PC running the companion RustXDisplay desktop app.

## 2. Data Collected by RustXDisplay
RustXDisplay itself does **not** collect, transmit, store, or share personal information, contacts, location data, or screen recordings to any developer server.

- **Network access (`INTERNET` permission):** Used to connect to the user's own Windows PC over USB ADB loopback (`127.0.0.1`) or the user's local Wi-Fi IP address to receive video frames and send input/macro commands, and to load Google AdMob banner ads on the home screen when online.
- **Local preferences:** App settings (host IP, port, theme, battery/thermal options, and custom Macro Pad labels/commands) are stored locally on your device using Android `SharedPreferences` and are never uploaded by us.
- **Battery & thermal status:** Read locally from Android system broadcasts solely to display battery percentage/temperature and protect older devices from overheating.

## 3. Third-Party Advertising (Google AdMob)
The Android app displays non-intrusive banner advertisements on the setup/home screen (never over the live video stream) using **Google AdMob (Google Mobile Ads SDK)**.

Google AdMob may automatically collect and process certain device and usage information, including:
- Android Advertising ID (`com.google.android.gms.permission.AD_ID`),
- Approximate location derived from IP address,
- Device model, OS version, and ad interaction/crash diagnostics.

For details on how Google uses data from apps using AdMob, see Google's Privacy & Terms: https://policies.google.com/technologies/ads. You can opt out of personalized ads or reset/delete your Advertising ID anytime in Android **Settings -> Google -> Ads**.

## 4. Children's Privacy
RustXDisplay is not directed to children under 13 and does not knowingly collect personal information from children.

## 5. Changes to This Policy
Updates to this Privacy Policy will be posted at this location with an updated effective date.

## 6. Contact
If you have questions about this Privacy Policy, contact VoxelForge (nicoardi08) via GitHub: https://github.com/nicoardi08.
