# GeoPort: Complete iOS & Desktop GPS Location Ecosystem 🌍

**Self-contained desktop studio on Windows, macOS & Linux. Complete untethered freedom on iPhone & iPad.**

[![GeoPort Website](https://img.shields.io/badge/Website-geoport.me-38bdf8?style=for-the-badge)](https://geoport.me)
[![Download Desktop v6.0.5](https://img.shields.io/badge/Download_Desktop-v6.0.5-38bdf8?style=for-the-badge)](https://github.com/GeoPortApp/geoport-desktop/releases/latest)
[![Untethered iOS App](https://img.shields.io/badge/GeoPort_for_iOS-v6.0.1-2dd4bf?style=for-the-badge)](https://geoport.me/ios.html)
[![Virtual GPS PRO](https://img.shields.io/badge/Virtual_GPS-PRO_%E2%80%A2_Experimental-a855f7?style=for-the-badge)](https://geoport.me/guide.html#virtual-gps)
[![112+ Global Hotspots](https://img.shields.io/badge/Catalog-112+_Hotspots-10b981?style=for-the-badge)](https://geoport.me/hotspots.html)
[![Discord Community](https://img.shields.io/badge/Discord-Join_Community-818cf8?style=for-the-badge)](https://discord.gg/genRca55Nb)

---

## 🛰️ New: GeoPort Virtual GPS (`PRO • Experimental Release`)

Included with **every GeoPort PRO pass at no extra cost** (and available to test during an active **Built-In Free PRO Trial**). GeoPort Virtual GPS delivers accessory-grade satellite coordinates with **3D Altitude**, zero external hardware required.

### Three Flexible Connection Methods for PRO Members

When GeoPort PRO (or an active PRO Trial) is unlocked on GeoPort Desktop `v6.0.5`, choose how you want to connect directly inside the **iOS Device** card *(Free-tier users automatically use standard USB/Wi-Fi Developer Tunnel simulation; when a trial expires and returns to Free, Virtual GPS and Desktop Server stop automatically)*:

1. **🔌 Legacy (Software Simulation Only):** Standard USB or Wi-Fi Developer Tunnel (`RSD`) location simulation.
2. **📱 Remote (Control GeoPort iOS Virtual GPS):** GeoPort for iOS `v6.0.1` runs On-Device Virtual GPS natively on your iPhone while you search places, draw multi-stop street routes, pick Australian Fuel stations, and adjust 3D Altitude wirelessly from GeoPort Desktop over Wi-Fi.
3. **💻 Desktop Server (Computer Runs Directly as GPS Server):** Your computer connects directly to your iPhone as a Wi-Fi, Bluetooth, or USB GPS source, **no GeoPort iOS app and no iOS Developer Mode required**:
   - **✅ Windows 10/11 & Linux:** Hardware-proven over Wi-Fi (`wifi://auto`), built-in Bluetooth (`Windows 10/11`), USB Bluetooth dongles (`Linux`), and wired USB cable (`usb://auto`). *Note: On Windows and macOS, your computer advertises under its machine Bluetooth name (e.g. `NUC12`), whereas dedicated Linux USB Bluetooth dongles advertise as `GeoPort GPS`.*
   - **🧪 macOS Desktop Server (`Experimental`):** Wi-Fi (`wifi://auto`) and wired USB cable (`usb://auto`) work out of the box, with wireless Bluetooth pairing included in `GeoPort.app` as an **Experimental** release.

### 🛡️ Long-Distance Travel (`> 17 km` / `> 10.5 mi`) & Location Shield (`.mobileconfig`)

When teleporting farther than **`17 km` (`10.5 mi`)** from your physical location in Virtual GPS mode, iOS checks nearby Wi-Fi networks against Apple's network location cache unless **GeoPort Location Shield** is active:

1. **Install GeoPort Location Shield (`.mobileconfig`) Once:** Scan the QR code inside GeoPort Desktop (**🛡️ >17 km / >10.5 mi Guide**) or tap **Install Location Shield** in GeoPort iOS (`Settings › Virtual GPS`). Open **iOS Settings › Profile Downloaded › Install**, then confirm **iOS Settings › General › VPN & Device Management › DNS** is set to **GeoPort Location Shield**. *(Blocks only Apple's Wi-Fi location lookup, normal internet browsing and Apple Maps street directions work untouched without using a VPN slot.)*
2. **Quick 3-Second Location Refresh:** After jumping `> 17 km` (`> 10.5 mi`), open **iOS Settings › Privacy & Security › Location Services**, toggle **OFF for 3 seconds**, then toggle back **ON** so iOS locks immediately onto your new Virtual GPS destination.

| Clean 3-Tab Spatial Studio & 3-Way PRO Mode Selector | Settings › Virtual GPS (`PRO • Experimental`) |
|---|---|
| ![Clean Spatial Studio & 3-Way Connection Modes](static/screenshots/desktop-v54/06-clean-teleport-3way-connection-modes.png) | ![Settings Virtual GPS Experimental](static/screenshots/desktop-v54/09-settings-virtual-gps-experimental.png) |

| Unified Settings › Simulation, Realism & Multi-Stop | Unit-Aware `> 17 km` / `> 10.5 mi` Shield & QR Guide |
|---|---|
| ![Settings Simulation Realism and Multi-Stop](static/screenshots/desktop-v54/08-settings-simulation-realism-itinerary.png) | ![Long Distance Shield Guide Modal](static/screenshots/desktop-v54/10-long-distance-shield-guide-modal.png) |

---

## 🖥️ GeoPort Desktop `v6.0.5` (Windows · macOS · Linux)

Download the latest installer from **[GitHub Releases](https://github.com/GeoPortApp/geoport-desktop/releases/latest)** (`Windows .exe`, `macOS Apple Silicon .dmg`, `macOS Intel .dmg`, or `Ubuntu Linux .zip`). No jailbreak, no kernel drivers, and no administrator elevation required.

### ✨ Desktop Highlights

- **🪟 Self-Contained Native Desktop Window:** Opens directly as a native macOS `GeoPort.app` window or dedicated Windows 10/11 desktop app window, with 1-click browser pop-out anytime.
- **🧭 Streamlined 3-Tab Command Deck + Unified Settings Hub:** Clean **Teleport**, **Fuel**, and **Routes** workspace with top-bar **Install on iPhone** access and all simulation, realism, traffic light, speed limit, multi-stop `A -> B -> C` itinerary, Scheduled Playback, and Virtual GPS engine controls consolidated inside **Settings** (plus 1-click *Advanced Simulation & Realism…* shortcuts in Teleport and Routes).
- **🚦 Real Traffic Lights, Road Speed Limits & 360° Joystick / Gamepad:** Follow real OpenStreetMap posted road speed limits (`km/h` or `mph`), obey 3-lamp street traffic lights, schedule automated GPX route runs with natural human variability, and steer smoothly (`1` to `500 km/h` / `310 mph`) with the on-screen stick or any Xbox/PlayStation/Bluetooth controller.
- **🎨 14 Studio Color Themes & 21 Map Styles:** 4 Free Core palettes + 10 PRO Studio themes and 3D Skyline pitch camera.

### 🎁 Free Core, Built-In Free PRO Trial & Unified GeoPort PRO

- **Free Core Included:** Standard USB & Wi-Fi Developer Tunnel location simulation, 4-Step Untethered iOS Installer, single-destination street routes, GPX preview & export, 112+ Global Hotspots, Australian Fuel Finder, and 4 Free Studio Themes.
- **GeoPort PRO Unlocks (Same Price, Full Virtual GPS Suite Included):** Virtual GPS (`Experimental Release`: On-Device iOS Virtual GPS, Desktop Remote Control, and Desktop GPS Server with 3D Altitude & Location Shield), Scheduled Route Playback with natural variability, real OpenStreetMap traffic lights and posted road speed limit pacing, 360° joystick & gamepad steering, multi-stop `A -> B -> C` itineraries, Smart Travel Cooldown guardrails, 10 PRO Studio Themes, and 2-way Desktop <-> iOS Cloud Sync.
- **One Unified Pass for iOS + Unlimited Computers:** Licensed per iPhone across unlimited Windows, macOS, and Linux computers with Day, Weekly, Monthly, Annual (2 iPhones), and Fleet 5/10 options at **[geoport.me](https://geoport.me/)**.

---

## 📱 GeoPort for iOS `v6.0.1` (Untethered iPhone & iPad, iOS 16 to iOS 27+)

Explore the visual tour at **[geoport.me/whats-new.html](https://geoport.me/whats-new.html)** or read the step-by-step setup guide at **[geoport.me/guide.html](https://geoport.me/guide.html)**.

- **🛰️ Dual-Engine Location Modes:** Run **On-Device Virtual GPS (`PRO • Experimental`)** with 3D Altitude and no VPN slot required, or standard Loopback Tunnel simulation (`10.7.0.1` via WireGuard On-Demand).
- **📅 Scheduled Route Playback & Fast Street Snapping:** Automate recurring walks/runs with natural pace variability, instant Apple MapKit + OpenStreetMap failover street routing, 14 themes, 112+ Global Hotspots, Australian Fuel Finder, and **20 Built-In Languages** (*English, Español, Português, Français, Deutsch, Italiano, Nederlands, Polski, Русский, Türkçe, العربية, हिन्दी, ไทย, Tiếng Việt, Bahasa Indonesia, Bahasa Melayu, 日本語, 한국어, 简体中文, 繁體中文*).

| Slate-Navy HUD & Preview-First Joystick | 14 Curated Dark, Slate & Daylight Themes |
|---|---|
| ![Slate-Navy Spatial Map HUD](https://geoport.me/images/screenshots/framed/v52-slate-hud.png) | ![14 Modern Color Themes](https://geoport.me/images/screenshots/framed/v52-themes.png) |

| Streamlined iPhone Settings Hub | 3D Skyline Camera & Street Chase-Cam |
|---|---|
| ![Streamlined iPhone Settings Hub](https://geoport.me/images/screenshots/framed/v52-settings-hub.png) | ![3D Skyline Camera](https://geoport.me/images/screenshots/framed/app-3d-map.png) |

Need help or have questions? Check **[geoport.me/guide.html](https://geoport.me/guide.html)** or join our **[Discord Community](https://discord.gg/genRca55Nb)**.
