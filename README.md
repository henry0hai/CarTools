# CarTools for Jaecoo J5

**English** · [Tiếng Việt](README.vi.md)

[![Platform](https://img.shields.io/badge/Android%20Automotive-12%20(x9h__ms)-1f6feb?style=flat-square)](https://sweet-violet-587d.henryhairisk.workers.dev/)
[![Release](https://img.shields.io/badge/Community-v1.53%20Signed-2ea043?style=flat-square)](https://sweet-violet-587d.henryhairisk.workers.dev/apk)
[![Language](https://img.shields.io/badge/UI-English%20%7C%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-8957e5?style=flat-square)](https://sweet-violet-587d.henryhairisk.workers.dev/)
[![Install](https://img.shields.io/badge/Install-1--Click%20WebADB-0969da?style=flat-square)](https://sweet-violet-587d.henryhairisk.workers.dev/install)

> [!WARNING]
> **Driving safety: please read.** The driver must **not** use CarTools while driving. CarTools is meant for **passengers**, and for when the car is **stopped**: parked, taking a break or charging. Keep your eyes on the road and obey traffic laws. The developer is **not responsible** for accidents, injuries, fines or damage that happen while CarTools is used during driving. You use the app at your own risk.

CarTools adds a smart control layer to the Jaecoo J5 (BEV & HEV) head unit. You can monitor the car with enlarged Driver Assistance & door alerts, record trips, charging & V2L sessions, play local/online music with a 21-band hardware DSP EQ, watch YouTube in PiP, install curated J5 apps, and use a floating HUD with speed limits and climate controls — all built for the car's portrait screen.

<p align="center">
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/install"><b>➜ Install with WebADB</b></a>
  &nbsp;·&nbsp;
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/">Website</a>
  &nbsp;·&nbsp;
  <a href="https://sweet-violet-587d.henryhairisk.workers.dev/apk">Signed APK (v1.53)</a>
  &nbsp;·&nbsp;
  <a href="docs/INSTALL.md">Install guide</a>
  &nbsp;·&nbsp;
  <a href="docs/TROUBLESHOOTING.md">Troubleshooting</a>
</p>

<p align="center"><img src="docs/screenshots/dashboard.webp" width="360" alt="CarTools drive dashboard with enlarged Driver Assistance"></p>

## Features

| | |
|---|---|
| **Drive & Driver Assistance** | Enlarged live lane view with nearby cars, motorbikes & bicycles (with rider/handlebars and large white distance labels), red open-door/hood/trunk alerts, car/GPS speed, speed limits, gear, regen, battery and range. Dynamically fills the portrait screen when the live map is off. |
| **Floating HUD & Auto Climate** | Choose from 4 HUD styles (Dual Speedometer, Speed Sign Pill, Minimal Capsule, Climate Bubble). Adjust both temperatures, fan, seat ventilation and energy recovery without leaving the map. Auto Climate learns your day/night preferences. |
| **Energy Recovery memory** | The J5 resets the regen level every time it starts. CarTools saves your choice (Low, Medium or High) and sets it again automatically at startup, so you don't have to change it by hand on every trip. |
| **Automatic Trips, Charging & V2L** | Records every drive with distance, energy use, efficiency and parked battery drain. Summarizes **Charging** and **V2L** by All / Week / Month / Year with filter chips and clickable session details (Power & SOC curve, DC/AC badge, V2L device-vs-car split, per-session tariff picker, editable note and Maps link). |
| **Curated J5 App Store** | One-tap install and updates for **VietMap Live**, **Waze**, **NCT Flow**, **Litube**, **ReVanced YouTube**, **MicroG RE**, **Google Maps** and **CarTools EQ Lite** (supports multi-APK XAPK packages). |
| **Wi-Fi always on** | The WebADB install sets the car to turn Wi-Fi on automatically after every start and keep it on, so music, maps and updates are ready when you are. The **Wi-Fi & Apps** tab shows your connection and opens Wi-Fi settings in one tap. |
| **YouTube picture-in-picture** | Watch video in a small window over Waze or VietMap, with the speed-limit HUD on top. Adaptive quality keeps playback smooth on the J5. |
| **Music & 21-band DSP EQ** | USB/local music with prefix grouping, **Baby Sleep** mode and steering-wheel resume, plus ZingMP3, NhacCuaTui and YouTube Music. Tune the J5's 21-band hardware DSP equalizer (also available standalone as **CarTools EQ Lite**). |
| **Bilingual EN / VI & `Aa` Scaling** | Switch instantly between English and Vietnamese, with **Normal / Large / Extra large** text scaling across screens and pop-ups. |
| **Pop-up fix** | Hides the "Cancel · Check" pop-up banners the J5 shows for app notifications (Waze Mod and other apps you installed). Apps installed later are covered too, and the apps keep working. Tick any app that should keep its notifications. Done once from the WebADB page. |
| **Cloud updates (OTA)** | After the first USB install, new signed versions arrive directly inside the car — no laptop needed again. |

## Built for the Jaecoo J5

The J5 head unit has a limited CPU and RAM, so CarTools is made and tuned **for the J5 only**. Screens, video quality (YouTube targets 480p), the floating HUD and background services are all kept light so they don't slow down the car's own system, navigation or music. This is also why the installer refuses other cars and head units.

Every update keeps working on this: making CarTools more efficient and helping the J5 run it smoothly. If something feels slow on your car, please [report it](../../issues/new/choose).

## Screenshots

Real Jaecoo J5 head-unit captures paired with live previews from community v1.53. Personal map and trip details are blurred.

| | | |
|---|---|---|
| <img src="docs/screenshots/dashboard.webp" width="240" alt="Drive dashboard"><br>Drive & Driver Assistance | <img src="docs/screenshots/door-alerts.webp" width="240" alt="Open door and trunk alerts"><br>Open-door & trunk alerts | <img src="docs/screenshots/apps-store.webp" width="240" alt="Curated J5 App Store"><br>Curated J5 App Store |
| <img src="docs/screenshots/hud-navigation.webp" width="240" alt="Floating climate over navigation"><br>Floating climate over navigation | <img src="docs/screenshots/youtube-pip-navigation.webp" width="240" alt="YouTube over navigation"><br>YouTube over navigation | <img src="docs/screenshots/youtube-pip-home.webp" width="240" alt="Home screen with PiP"><br>Home screen with PiP |
| <img src="docs/screenshots/youtube-fullscreen.webp" width="240" alt="Full-screen video"><br>Full-screen video | <img src="docs/screenshots/media-zingmp3.webp" width="240" alt="Online music: ZingMP3"><br>Online music: ZingMP3 | <img src="docs/screenshots/media-nhaccuatui.webp" width="240" alt="NhacCuaTui and more"><br>NhacCuaTui and more |
| <img src="docs/screenshots/trips.webp" width="240" alt="Automatic trips"><br>Automatic trips | <img src="docs/screenshots/hud-settings.webp" width="240" alt="Floating HUD and Auto Climate"><br>HUD styles & Auto Climate | <img src="docs/screenshots/eq-lite.webp" width="240" alt="CarTools EQ Lite"><br>CarTools EQ Lite (21-band DSP) |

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
- The APK is signed (`97B50FAA261A655ACF339B68F0871D95A506B3708E15F1EF22EF2EB51A4137D9`), and the installer checks it before installing.
- When it checks for updates, CarTools sends an anonymous install ID, the app version and how it was installed. The server also keeps a rough location (country and city) and a hashed IP address, not the IP itself. This lets the developer see which versions are in use.
- If the app crashes, it sends a crash report: the error, the app and Android versions, and the car model. Crash reports don't include trips, GPS history or accounts.
- To show speed limits, CarTools looks up nearby roads on the public OpenStreetMap service (overpass-api.de) using the car's current position.
- By default, CarTools also shares anonymous speed-limit points (position, road name and speed limit, with no install ID) to improve community speed limits. You can turn this off with **Contribute Anonymous Data** in the HUD settings. Trip history stays on the car.

## Reporting a problem

Open an [issue](../../issues/new/choose). Include your CarTools version and a screenshot of the WebADB page or the app screen.

---

CarTools is an independent project. It isn't affiliated with Chery or Jaecoo. It is provided as-is, without warranty. Don't use it while driving; use it at your own risk.
