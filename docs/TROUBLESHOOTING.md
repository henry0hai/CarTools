# Troubleshooting

**English** · [Tiếng Việt](TROUBLESHOOTING.vi.md)

Some fixes below use `adb` commands. You need [Android platform-tools](https://developer.android.com/tools/releases/platform-tools) on your laptop and the car connected by USB. **Close the WebADB page first.** Only one program can use the car's ADB connection at a time.

## The car doesn't appear when I press Connect head unit

- Use **Chrome or Edge**. Safari and Firefox don't support WebUSB.
- Use a **data** cable, not a charge-only one, in the car's **USB-A** port for CarPlay/Android Auto.
- Check that **ADB is turned on** in the J5 engineering menu.
- **Close other ADB programs.** Quit Android Studio and scrcpy, and run `adb kill-server`. Only one program can hold the connection.
- On **Windows**, you may need a USB driver for the car the first time.

## "The product/device identifier does not match"

The page only installs on the Jaecoo J5 head unit (`x9h_ms`). Other cars and other head units are blocked on purpose.

## "Android 12+, Automotive, root ADB and a completed boot are required"

- Wait until the car has fully started, then press **Run checks again**.
- The **ADB access** row must say **root (uid 0)**. If it shows another uid, this car's ADB isn't rooted, and CarTools can't be installed.

## Install CarTools is greyed out

The button only works when **all** of these are true:

1. The car is connected.
2. The **CarTools** row says **Not installed**.
3. All 4 safety boxes are ticked.

If the page says **"CarTools is already installed. This page will not replace it."**, part of CarTools is still on the car. Run these two commands:

```bash
adb shell pm list packages -u -f com.cartools.ctrl
```

```bash
adb shell ls -l /system/priv-app/CarCtrl/
```

Then find your case:

| First command shows | Second command shows | What it means | What to do |
|---|---|---|---|
| `package:/system/priv-app/CarCtrl/CarCtrl.apk=…` | `CarCtrl.apk` | CarTools is installed correctly. | Nothing to install. Update from the in-app **Update** tab. |
| `package:/data/app/…` | `CarCtrl.apk` | An update is running on top of the system copy. This is usually fine. | See [Permission repair says it requires a privileged install](#permission-repair-requires-a-privileged-install). |
| `package:/system/…`, but there's no CarTools icon on the car | `CarCtrl.apk` | CarTools was hidden for this user, not deleted. | `adb shell cmd package install-existing com.cartools.ctrl` |
| `package:/data/app/…` | `No such file or directory` | CarTools was installed as a normal app, not a system app. | Run `adb uninstall com.cartools.ctrl`. Then use **Install CarTools** on the page. |
| *(nothing)* | `No such file or directory` | CarTools is completely removed. | Press **Run checks again**. **Install CarTools** should now work. |

## Permission repair requires a privileged install

You see this message: **"Permission repair requires a rooted Android 12 J5 with an active privileged CarTools install."**

Check how Android sees CarTools:

```bash
adb shell dumpsys package com.cartools.ctrl | grep -E "codePath|versionName|pkgFlags|privateFlags|installed="
```

- **`privateFlags` includes `PRIVILEGED`.** The install is healthy. Reconnect, press **Run checks again**, then **Check permissions**.
- **`PRIVILEGED` is missing.** A normal `/data` copy is hiding the system copy. Remove the `/data` copy and reboot:

  ```bash
  adb uninstall com.cartools.ctrl
  ```

  ```bash
  adb reboot
  ```

  After the reboot, CarTools runs from `/system` again. It may be an older version. Then:
  1. Open CarTools → **Update** tab, and install the latest version.
  2. On the WebADB page: **Connect head unit** → **Run checks again**. The **CarTools** row should say **system / privileged**.
  3. Tick the 4 safety boxes and press **Check permissions**. If anything is missing, tick the repair box and press **Back up & repair permissions**.

  > ⚠️ `adb uninstall` deletes CarTools' settings and trip history on the car.

## The car rebooted, but Finish installation doesn't appear

- Press **Connect head unit** again after the car's home screen is back.
- Use the **same browser and laptop** you started with. The page remembers the install in progress there.
- If it still doesn't appear, open CarTools on the car. If it opens and the **Update** tab works, the install is done.

## A "Cancel · Check" pop-up keeps appearing

This is the J5's own banner for app notifications, not a CarTools bug. It often comes from Waze Mod's background service, but any app you installed can trigger it. The app's icon sits between Cancel and Check.

On the WebADB page, connect and press **Hide pop-ups from all apps**. This turns off notifications for every app you installed yourself. Apps installed later are covered within about 15 seconds. Built-in car apps, calls and CarTools are not touched, and the apps keep working. Tick an app before pressing the button to keep its notifications. **Turn off the pop-up fix** undoes it.

To fix only Waze, use **Hide Waze pop-ups** instead. Waze and its floating bubble keep working. **Allow Waze notifications** undoes it. Reinstalling Waze also resets it.

## Still stuck?

[Open an issue](../../../issues/new/choose) with:
- a screenshot of the WebADB page, including the diagnostics grid and the message under it
- the output of the commands above, if you ran them
- your CarTools version, if the app opens
