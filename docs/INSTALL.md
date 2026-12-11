# Installing CarTools with WebADB

**English** · [Tiếng Việt](INSTALL.vi.md)

> [!WARNING]
> **Driving safety: please read.** The driver must **not** use CarTools while driving. CarTools is meant for **passengers**, and for when the car is **stopped**: parked, taking a break or charging. Keep your eyes on the road and obey traffic laws. The developer is **not responsible** for accidents, injuries, fines or damage that happen while CarTools is used during driving. You use the app at your own risk.

You only need to do this once per car. After that, CarTools updates itself from the in-app **Update** tab.

Installer: **https://sweet-violet-587d.henryhairisk.workers.dev/install**

## Before you start

- A **Jaecoo J5** on Android 12 with **root ADB**.
- A **laptop** with **Chrome or Edge**. Safari and Firefox don't support WebUSB.
- A **USB data cable** for the car's USB-A port (the CarPlay/Android Auto port).
- About **15 minutes**. The head unit reboots once during the install.

## 1. Prepare the car

1. Shift to **P** and apply the **parking brake**.
2. Keep the screen on. The head unit must stay powered for at least 10 minutes.
3. Turn on **ADB** in the J5 engineering menu.
4. Plug the laptop into the car's USB-A port.

## 2. Confirm safety conditions

Open the installer page and tick all 4 boxes in **1. Confirm safety conditions**:

- [ ] The car is in Park with the parking brake applied.
- [ ] The head unit will stay powered for at least 10 minutes; keep USB connected.
- [ ] J5 ADB is enabled and USB debugging is approved.
- [ ] I own/am authorized for this car and approve installing CarTools into /system.

You can't press **Install CarTools** or **Finish installation** until all 4 boxes are ticked.

## 3. Connect and inspect

1. Press **Connect head unit** and pick the car in Chrome's USB pop-up.
2. If the car screen asks you to **allow USB debugging**, tap **Allow**.
3. The page checks the car automatically. Look at the **CarTools** row:
   - **Not installed**: go to step 4.
   - **Any other value**: CarTools is already on the car. Don't install again. See [Troubleshooting](TROUBLESHOOTING.md#install-cartools-is-greyed-out).

## 4. Install

1. Under **3. First-time installation**, press **Install CarTools**.
2. The page downloads the APK, checks its signature, installs CarTools as a system app and reboots the head unit.
3. **Keep USB connected and don't close the page** while the car reboots.

## 5. Finish

1. When the car's home screen is back, press **Connect head unit** again.
2. Press **Finish installation**. The page grants CarTools its permissions and sets up cloud updates.
3. Open **CarTools** on the car.

## After installing

- **Updates**: open CarTools → **Update** tab. You won't need the laptop again.
- **Check permissions**: if a feature stops working after an update, connect again and use **Check permissions** on the installer page. If anything is missing, tick the repair box and press **Back up & repair permissions**.
- **Pop-ups from apps**: if you keep seeing a "Cancel · Check" pop-up, connect and press **Hide pop-ups from all apps**. It turns off notifications for every app you installed yourself, including apps you install later. Built-in car apps, calls and CarTools are not touched. Tick an app first to keep its notifications. **Turn off the pop-up fix** undoes it. To fix only Waze instead, use **Hide Waze pop-ups**; **Allow Waze notifications** undoes that.

Stuck? See **[Troubleshooting](TROUBLESHOOTING.md)**.
