## Latest: V3.13 Hotfix 3 — Unlimited Gold and Gems

Gold and Gems no longer decrease when spent in the offline build. Existing account/hero levels, EXP, Ranked progress and equipment are retained. Full cosmetics and EXP x3 remain enabled. The existing V3.13 APK and OBB still work.

**First-time updater setup:** paste this address into the **Update address** field (it is blank in the base APK):

```
https://raw.githubusercontent.com/zuzongdnt/hyper-front-offline-updates/main/stable.json
```

Fully close and reopen the app, open **UPDATES**, press **CHECK FOR UPDATES**, then **DOWNLOAD CHANGED GAME FILES**. Wait for completion before pressing **PLAY OFFLINE**. The APK installation button being grey is expected for a data-only patch. Do not uninstall or clear app data. The address is saved after a successful check.

New players install V3.13 and its base data first, then follow those update steps. [Hotfix 3 notes, tests and remaining issues](https://github.com/zuzongdnt/hyper-front-offline-updates/releases/tag/v3.13-hotfix3).

Some Civic paths and phone-specific Ranked, dark-map and FPS reports still need confirmation. This currency-only patch retains the prior gameplay fixes.

Thanks to everyone who reported bugs and shared screenshots and videos.

Zuzong

---

# Hyper Front Offline — updates by Zuzong

Public Android release files and signed update metadata. Game progress stays on your device.

## Latest patch: V3.13 Hotfix 2

[Hotfix 2 release notes](https://github.com/zuzongdnt/hyper-front-offline-updates/releases/tag/v3.13-hotfix2)

Fixed native bot skill animation stalls, repaired offline Ranked entry callbacks and character preview initialization, and removed the empty round-details button that interfered with camera swipes. Bot checks now avoid unnecessary actor scanning, and material quality settings are synchronized.

The cosmetic collection available in this build is unlocked. Existing levels, EXP, gems and gold are retained; account and hero EXP ×3 remains enabled. This changes three game files (about 692 KiB) and reuses the existing V3.13 APK. Use **CHECK FOR UPDATES**, then **DOWNLOAD CHANGED GAME FILES**.

Some Civic navigation spots, phone-specific Ranked errors, dark maps and performance reports still need further confirmation. LAN Preview remains experimental. Please include your device model, Android version, map/hero and steps when reporting a remaining issue.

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

Install the APK. At **DATA SETUP**, select **ONLINE / WI-FI UPDATES**, enter the public update address, check for updates, and download the game files. All 216 files required by this release are hosted here. You can also import the base V3.13 Data ZIP if you already have it, then check for updates and download the latest changed files.

The APK is approximately 2.14 GB and complete game data is approximately 2.60 GB. Make room for downloaded files and temporary installation data. Changed-file updates download each changed file in full; a new APK still requires its full APK download.

## Known issues

- Civic City includes earlier navigation fixes, but not every bot stuck spot is confirmed resolved.
- Hotfix 2 repairs the confirmed native first-person animation stall. Other skill paths and every Civic navigation spot are not all verified.
- A full 10-round Civic Ranked match completed (7–3) in accelerated QA, with normal-speed bot checks and cold persistence checks. One earlier accelerated run exited unexpectedly; its cause remains unconfirmed.
- Ranked UI checks passed on BlueStacks; phone-specific Ranked failures remain unverified.
- Other reported skill, visibility, spawning, and map-collision issues are not all confirmed resolved.
- **LAN PREVIEW remains unfinished.** A host can start, but the last test stalled during match initialization with no bots. A complete two-device match is unverified.

Internet update hosting does not enable Internet multiplayer. Future fixes will be available here when published. This release does not claim to fix every report.

## Credits

Thanks to **ItsDriiin, Ken, BLK, Arvin Viliano, VEX, Ægir, wisp, RoxyTzy, Ysacaiah, and Dinglenut69** for reports, screenshots, and videos. Thanks also to **VXIE, ELDANn Reno, and sleepy.jeyms** for helping clarify the issues.

Thanks also to **Izzme, ditzyspeedrun, .EsXi, Panda, SVCO and pendudukmasadepan**, and to **VXIE** for the device information and follow-up reports.

— Zuzong
