# CarTools for Jaecoo J5

**English** · [Tiếng Việt](README.vi.md)

> [!WARNING]
> **Driving safety: please read.** The driver must **not** use CarTools while driving. CarTools is meant for **passengers**, and for when the car is **stopped**: parked, taking a break or charging. Keep your eyes on the road and obey traffic laws. The developer is **not responsible** for accidents, injuries, fines or damage that happen while CarTools is used during driving. You use the app at your own risk.

CarTools adds a smart control layer to the Jaecoo J5 head unit. You can track the car, your trips and energy use, play music and YouTube, and use a floating HUD with speed limits and climate controls. Everything sits in one app built for the car's portrait screen.

<p align="center">
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/install"><b>➜ Install with WebADB</b></a>
  &nbsp;·&nbsp;
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/">Website</a>
  &nbsp;·&nbsp;
  <a href="docs/INSTALL.md">Install guide</a>
  &nbsp;·&nbsp;
  <a href="docs/TROUBLESHOOTING.md">Troubleshooting</a>
</p>

<p align="center"><img src="docs/screenshots/dashboard.webp" width="360" alt="CarTools drive dashboard"></p>

## Features

| | |
|---|---|
| **Drive dashboard** | GPS speed, the road's speed limit, battery and range, and a live map that shows the limits ahead. |
| **Floating HUD and climate** | Change both temperatures, the fan, seat ventilation and energy recovery without leaving the map. |
| **Energy Recovery memory** | The J5 resets the regen level every time it starts. CarTools saves your choice (Low, Medium or High) and sets it again automatically at startup, so you don't have to change it by hand on every trip. |
| **Wi-Fi always on** | The WebADB install sets the car to turn Wi-Fi on automatically after every start and keep it on, so music, maps and updates are ready when you are. The **Wi-Fi & Apps** tab shows which network the car is connected to and opens the car's Wi-Fi settings in one tap. It also lists installed apps and opens the App Store. |
| **YouTube picture-in-picture** | Watch video in a small window over Waze or VietMap, with the speed-limit HUD on top. |
| **Online music** | Play ZingMP3, NhacCuaTui, YouTube Music and more inside CarTools. The music bar shows the current song on every screen. |
| **Automatic trips** | CarTools records every drive with its distance, energy use and efficiency, plus how much battery the car loses while parked. |
| **Pop-up fix** | Hides the "Cancel · Check" pop-up banners the J5 shows for app notifications (Waze Mod and other apps you installed). Apps installed later are covered too, and the apps keep working. Tick any app that should keep its notifications. This is done once from the WebADB page. |
| **Cloud updates** | After the first install, new versions arrive inside the app. You don't need a laptop again. |

## Built for the Jaecoo J5

The J5 head unit has a limited CPU and RAM, so CarTools is made and tuned **for the J5 only**. Screens, video quality (YouTube plays at 480p), the floating HUD and background services are all kept light so they don't slow down the car's own system, navigation or music. This is also why the installer refuses other cars and head units.

Every update keeps working on this: making CarTools more efficient and helping the J5 run it smoothly. If something feels slow on your car, please [report it](../../issues/new/choose).

## Screenshots

These were taken on a real Jaecoo J5 head unit. Personal map and trip details are blurred.

| | | |
|---|---|---|
| <img src="docs/screenshots/hud-navigation.webp" width="240"><br>Floating climate over navigation | <img src="docs/screenshots/youtube-pip-navigation.webp" width="240"><br>YouTube over navigation | <img src="docs/screenshots/youtube-pip-home.webp" width="240"><br>Home screen with PiP |
| <img src="docs/screenshots/youtube-fullscreen.webp" width="240"><br>Full-screen video | <img src="docs/screenshots/media-zingmp3.webp" width="240"><br>Online music: ZingMP3 | <img src="docs/screenshots/media-nhaccuatui.webp" width="240"><br>NhacCuaTui and more |
| <img src="docs/screenshots/trips.webp" width="240"><br>Automatic trips | <img src="docs/screenshots/hud-settings.webp" width="240"><br>Floating HUD and controls | |

## Requirements

- A **Jaecoo J5** on **Android 12 (Automotive)** with **root ADB**. The installer checks the car's fingerprint and won't install on other cars.
- A **laptop with Chrome or Edge**. WebUSB doesn't work in Safari or Firefox.
- A **USB data cable** plugged into the car's USB-A port for CarPlay/Android Auto. A charge-only cable won't work.
- About **15 minutes** with the car in **Park**, the parking brake on and the screen on.

## Installing

1. Put the car in Park and turn on ADB in the J5 engineering menu.
2. Connect the laptop with the USB cable and open the **[WebADB installer](https://sweet-violet-587d.henryhairisk.workers.dev/install)** in Chrome or Edge.
3. Press **Connect head unit**, approve USB debugging on the car, then tick the 4 safety boxes.
4. Press **Install CarTools**. The head unit reboots once.
5. Reconnect and press **Finish installation**.

The full guide is in **[docs/INSTALL.md](docs/INSTALL.md)**. If a button stays grey or you see an error, see **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)**.

## Safety and privacy

- CarTools only changes **its own app**. It never flashes the car's ECU or firmware.
- WebADB runs **on your laptop**. ADB data is never sent through a server.
- The APK is signed, and the installer checks it before installing.
- When it checks for updates, CarTools sends an anonymous install ID, the app version and how it was installed. The server also keeps a rough location (country and city) and a hashed IP address, not the IP itself. This lets the developer see which versions are in use.
- If the app crashes, it sends a crash report: the error, the app and Android versions, and the car model. Crash reports don't include trips, GPS history or accounts.
- To show speed limits, CarTools looks up nearby roads on the public OpenStreetMap service (overpass-api.de) using the car's current position.
- By default, CarTools also shares anonymous speed-limit points (position, road name and speed limit, with no install ID) to improve community speed limits. You can turn this off with **Contribute Anonymous Data** in the HUD settings. Trip history stays on the car.

## Reporting a problem

Open an [issue](../../issues/new/choose). Include your CarTools version and a screenshot of the WebADB page or the app screen.

---

CarTools is an independent project. It isn't affiliated with Chery or Jaecoo. It is provided as-is, without warranty. Don't use it while driving; use it at your own risk.
