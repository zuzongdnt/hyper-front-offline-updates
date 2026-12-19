# Hyper Front Offline — updates by Zuzong

Public Android release files and signed update metadata. Game progress stays on your device.

**Latest data patch: [V3.13 Hotfix 1](https://github.com/zuzongdnt/hyper-front-offline-updates/releases/tag/v3.13-hotfix1)** — Civic bot recovery and safer Ranked initialization. Existing V3.13 players download 2 changed files (about 562 KB); the APK stays V3.13 code19.

## Update address

Copy this address into the V3.13 game's update screen:

```text
https://raw.githubusercontent.com/zuzongdnt/hyper-front-offline-updates/main/stable.json
```

An Internet connection is required to download updates. You do not need to share Wi-Fi with Zuzong, and Zuzong's PC does not need to stay on. Offline play remains available after the required game data is installed.

## Existing V3.13 players

1. Open Hyper Front and stay on the **UPDATES** screen before playing.
2. Paste the update address above and choose **CHECK FOR UPDATES**. The game remembers the address after successful verification.
3. Choose **DOWNLOAD CHANGED GAME FILES** and wait for completion. Already matching files are kept.
4. If a newer APK is offered, choose **DOWNLOAD / INSTALL APK UPDATE** and confirm **Update** in Android. Android may ask you to allow installation from Hyper Front first.
5. Choose **PLAY OFFLINE** when the data is ready.

If you have already entered the game, close and reopen Hyper Front before updating. **Do not uninstall the game or clear app data to upgrade.** Keep a backup of your save.

## Upgrading from V3.12

1. Download [the V3.13 APK](https://github.com/zuzongdnt/hyper-front-offline-updates/releases/download/v3.13-code19/Hyper_Front_Offline_V3_13.apk).
2. Install it over the existing game and confirm **Update**. Do not uninstall the old version.
3. Follow the V3.13 instructions above to update the game files. Existing matching V3.12 data does not need to be downloaded again.

## First installation

Install the APK. At **DATA SETUP**, select **ONLINE / WI-FI UPDATES**, enter the public update address, check for updates, and download the game files. All 216 files required by this release are hosted here. You can also import the V3.13 Data ZIP if you already have it, then check for updates and download the Hotfix 1 changed files.

The APK is approximately 2.14 GB and complete game data is approximately 2.60 GB. Make room for downloaded files and temporary installation data. Changed-file updates download each changed file in full; a new APK still requires its full APK download.

## Known issues

- Civic City includes earlier navigation fixes, but not every bot stuck spot is confirmed resolved.
- Hotfix 1 adds recovery for Praetorian bots stuck holding the turret preview. Turret skill casting/preview defects can still occur; not every Civic stuck spot is confirmed resolved.
- Ranked UI checks passed on BlueStacks; phone-specific Ranked failures remain unverified.
- Other reported skill, visibility, spawning, and map-collision issues are not all confirmed resolved.
- **LAN PREVIEW remains unfinished.** A host can start, but the last test stalled during match initialization with no bots. A complete two-device match is unverified.

Internet update hosting does not enable Internet multiplayer. Future fixes will be available here when published. This release does not claim to fix every report.

## Credits

Thanks to **ItsDriiin, Ken, BLK, Arvin Viliano, VEX, Ægir, wisp, RoxyTzy, Ysacaiah, and Dinglenut69** for reports, screenshots, and videos. Thanks also to **VXIE, ELDANn Reno, and sleepy.jeyms** for helping clarify the issues.

— Zuzong
