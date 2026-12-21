# Hyper Front Offline — updates by Zuzong

## Latest: V3.13 Hotfix 4

**A one-time APK upgrade is required for Hotfix 4.** The old V3.13 APK cannot receive this patch through its old updater channel.

### Existing V3.13 players

1. Download the APK from the [Hotfix 4 release](https://github.com/zuzongdnt/hyper-front-offline-updates/releases/tag/v3.13-hotfix4).
2. Install it over your existing official Zuzong V3.13 app and choose **Update** in Android. **Do not uninstall or clear app data.** Keep a personal save backup.
3. Open **UPDATES**. The new update address is filled in automatically.
4. Press **CHECK FOR UPDATES**, then **DOWNLOAD CHANGED GAME FILES**. Wait for completion, then choose **PLAY OFFLINE**.

Only three game files (about 712 KiB) change. Existing installed base data/OBB is reused. Matching files are kept. Future compatible data patches can be installed through the new updater. A future APK update still needs Android's installation confirmation.

The same Android package and signing certificate are retained. Install-over, all five personal save files, native saved settings and BlueStacks controls were checked on the test installation. Back up your own save before upgrading; physical-phone testing is still pending. If Android reports a signing conflict, stop and report it; do not uninstall to force an upgrade.

### New players

Install the new Hotfix 4 APK, import the base V3.13 **Data ZIP** from the existing [MediaFire folder](https://www.mediafire.com/folder/t6j7itan9sjuc/3.13), then follow steps 3–4 above. Use this release's APK rather than the older APK in that folder.

The APK is about 2.14 GB and the base Data ZIP is about 2.60 GB. Allow additional space for installation and temporary files.

### Update address

Normally no manual entry is needed:

```text
https://raw.githubusercontent.com/zuzongdnt/hyper-front-offline-updates/main/stable-v2.json
```

The legacy `stable.json` channel remains at Hotfix 3 for the old APK. Installing the new APK once switches the standard old address to the new channel. Custom LAN addresses remain configurable.

### Changes and verification

- Repaired missing offline Ranked member star/flag fields and allowed-rank data. The Bronze I native rank UI fault was reproduced and corrected. Ranked mode is retained during match travel.
- Added selected Civic navigation recovery changes while retaining native collision, floor checks and processing budgets.
- Kept full cosmetics, unlimited Gold/Gems and account/hero EXP x3. Existing levels, EXP, equipment and Ranked progress are retained.
- Renewed updater signing through the APK upgrade. New downloads retain signature and file-hash checks, protected paths, transaction recovery and rollback protection.

The gameplay candidate completed a 13-round Civic Ranked match (6–7), native result/scoreboard/lobby flow and cold persistence on BlueStacks. That full match used authorized QA x2 speed; the released build runs at normal speed. Native Ranked UI tiers and a Casual regression were checked again on the new APK. Real changed-file download and interrupted-update recovery were also tested.

### Remaining limits

Not every Civic stuck spot is verified. Physical-phone Ranked (including OPPO Reno 12F 4G), dark-map and FPS reports still need confirmation. LAN Preview is experimental; a complete two-device match remains unverified. Internet update hosting does not enable Internet multiplayer.

### Credits

Thanks to **SMOKEY (KHOI / ygsmoke69)** for identifying the Ranked fault and contributing fixes. Thanks to **VEX, Aegir, wisp, RoxyTzy, Ysacaiah, Dinglenut69, ItsDriiin, Ken, BLK, Arvin Viliano, Izzme, ditzyspeedrun, .EsXi, Panda, SVCO, pendudukmasadepan, VXIE, ELDANn Reno, sleepy.jeyms, Monochrome, Sammy, Absolute nut-cracker** and everyone who submitted bug reports, screenshots, videos and device information.

Zuzong
