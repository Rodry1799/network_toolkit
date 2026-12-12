# Network Toolkit

A Flutter network toolbox for Android and Windows: ten diagnostic tools that run entirely on the device, with no backend, no accounts and no telemetry.

Arabic-first UI (full RTL, Material 3, light/dark/system theme), one codebase, and a layout that adapts from a phone grid to a desktop side rail.

## Downloads

Prebuilt binaries live on the [Releases page](../../releases/latest):

- **Android:** the release APK. Install it after allowing installs from unknown sources for your file manager or browser.  
- **Windows:** a zip of the whole `Release` folder. Unzip it anywhere and run `networktoolkit.exe` from inside that folder.

These links point at the latest release, so they start working as soon as the first release is published. Until then the Releases page is empty, and the [Build and run](#build-and-run) section below covers building it yourself.

## Screenshots

|  |  |
| :---: | :---: |
| <img src="docs/screenshots/01-home.png" width="260" alt="Home screen with the tool grid"> | <img src="docs/screenshots/02-subnet-calculator.png" width="260" alt="IPv4 subnet calculator"> |
| **Home** — tool grid, Arabic RTL, dark theme | **IPv4 subnet calculator** — mask, wildcard, network, broadcast, usable range |
| <img src="docs/screenshots/03-ping.png" width="260" alt="Ping screen with per-packet results"> | <img src="docs/screenshots/04-port-scan.png" width="260" alt="Port scan setup screen"> |
| **Ping** — per-packet time and TTL, plus a summary | **Port scan** — TCP scan of the local /24 with a stop button |
| <img src="docs/screenshots/05-wifi-info.png" width="260" alt="Wi-Fi information screen"> | <img src="docs/screenshots/06-dns.png" width="260" alt="DNS lookup with A and AAAA records"> |
| **Wi-Fi info** — SSID, BSSID, IP, gateway, signal | **DNS** — A and AAAA records via the system resolver |
| <img src="docs/screenshots/07-windows-subnet-calculator.png" width="520" alt="Network Toolkit on Windows: side rail with the tool list beside the subnet calculator"> |  |
| **Windows build** — side rail with the tool list beside the content, subnet calculator with its result, and the copy button in the result header |  |

## Features

| Tool | What it does | Android | Windows |
| :---- | :---- | :---: | :---: |
| Subnet calculator | CIDR input → network, broadcast, mask, wildcard, binary mask, first/last usable host, host count, class, private/public scope, Arabic validation errors | ✅ | ✅ |
| Ping | Runs the system `ping`, shows every reply (time, TTL) and a summary (sent, received, loss %, min/avg/max) | ✅ | ✅ |
| Traceroute | `traceroute`, `tracert` or TTL-stepped ping, and the screen names the method that ran | ✅ | ✅ |
| Port scan | TCP connect scan of the local /24 on 11 common ports, open ports appear live, progress, stop button | ✅ | ✅ |
| Wi-Fi info | SSID, BSSID, IPv4/IPv6, gateway, mask, broadcast, RSSI, frequency, link speed, standard | ✅ | ✅ |
| DNS lookup | A and AAAA records through the platform resolver, separate errors per record family | ✅ | ✅ |
| IPv6 calculator | Expanded and compressed forms, network, first/last address, address type, what the prefix means | ✅ | ✅ |
| Subnet splitting | Split a network into N equal subnets or by hosts per subnet, with range, broadcast and usable hosts per block | ✅ | ✅ |
| Speed test | Download throughput in Mbit/s from `speed.cloudflare.com`, with cancel | ✅ | ✅ |
| ARP / connected devices | Optional ping sweep, then the ARP table of the local subnet | ❌ explained in-app | ✅ |

**ARP is Windows-only on purpose.** Android has blocked access to the ARP table for apps since Android 10, so the Android screen says so and points to the port scan instead of showing a broken tool.

Also shared by every screen:

- **Copy on every result block** with a confirmation message.  
- **Local history** of the last 20 operations (tool, input, short result, timestamp) in `shared_preferences`, with a history screen, tap-to-reopen the input, and a clear-all action.  
- **Adaptive layout** and **light / dark / system theme**.

## How it works

One Flutter codebase and one set of widgets (`lib/src/widgets.dart`, `lib/src/tool_catalog.dart`) drive both platforms. The shell (`lib/src/shell.dart`) chooses the layout from the platform and the available width: a side rail at 720 px and wider on Windows (900 px elsewhere), rail labels expanding at 1150 px, content capped at 980 px, and the phone grid below that. Tool behaviour follows the platform too: `ping -c/-W` versus `ping -n/-w`, `traceroute` versus `tracert`, `arp -a` on Windows and `/system/bin/ping` on Android. Port scanning is TCP connect with a short timeout rather than raw sockets or ICMP, so it needs no root and reports exactly what answered. All output parsers and the IPv4/IPv6 arithmetic are plain Dart with unit tests.

## Tech stack

| Layer | Choice |
| :---- | :---- |
| Framework | Flutter 3.50.3 / Dart 3.14 |
| UI | `material_ui` (the official Material package that replaces `package:flutter/material.dart`, Flutter 3.47+) |
| Device info | `network_info_plus`, plus a small `MethodChannel` for Wi-Fi RSSI, frequency and link speed |
| Permissions | `permission_handler` 12.x (location for SSID/BSSID) |
| Storage | `shared_preferences` (history only) |

No analytics, no ads, no remote config. The only network traffic is what a tool run produces: ping/traceroute packets, TCP connects to your own subnet, DNS queries, and the speed-test download.

## Build and run

### Prerequisites

- Flutter 3.50.3 or newer (`flutter --version`, `flutter doctor`)  
- Android: JDK 17+ and the Android SDK  
- Windows: Windows 10/11 64-bit and Visual Studio 2022 with the **Desktop development with C++** workload

### Android

```sh
flutter pub get
flutter build apk --release
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

The APK lands in `build/app/outputs/flutter-apk/app-release.apk`. Release builds are signed with the debug key by default so `flutter build apk --release` works out of the box; use your own keystore before distributing it.

### Windows

```sh
flutter config --enable-windows-desktop   # once per machine
flutter pub get
flutter build windows --release
```

Output: `build\windows\x64\runner\Release\`. Run `networktoolkit.exe` from there. To move the app to another machine, copy the **whole Release folder** (`networktoolkit.exe`, `flutter_windows.dll`, `data\`), not just the executable.

### Dependency pins worth knowing

- `permission_handler` is pinned to **12.x**. Version 13.x requires `compileSdk 37`, while Flutter's default is 36, which fails the AAR metadata check.  
- `android.newDsl=false` in `android/gradle.properties` is required by `network_info_plus`; do not remove it.  
- The project uses `material_ui`, so Flutter **3.47+** is required.

## Releasing

1. Bump the version in `pubspec.yaml` (`version: 1.0.0+1` today) and run `flutter pub get`.  
2. `flutter build apk --release` → `build/app/outputs/flutter-apk/app-release.apk`.  
3. `flutter build windows --release` → `build\windows\x64\runner\Release\`.  
4. Zip the **whole** `Release` folder (`networktoolkit.exe`, `flutter_windows.dll`, `data\`). Zipping the exe alone produces a package that will not start.  
5. Create a GitHub release, tag it (for example `v1.0.0`), and attach the APK and the Windows zip.  
6. Nothing else to edit: the Downloads links above use `../../releases/latest`, so they resolve to the newest release once it exists.

## Permissions (Android)

| Permission | Why |
| :---- | :---- |
| `INTERNET` | ping, traceroute, port scan, DNS, speed test |
| `ACCESS_NETWORK_STATE` | network state |
| `ACCESS_WIFI_STATE` | SSID, BSSID, Wi-Fi address |
| `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | Android 8.1+ requires location permission to reveal the SSID and BSSID; the app does not collect or send location |

## Known limits

- **ARP on Android:** blocked for apps since Android 10; the screen explains this instead of failing.  
- **ICMP:** some Android devices refuse ICMP for user apps; the error is shown and the port scan is suggested.  
- **traceroute:** missing on many Android builds; the app falls back to ping with an increasing TTL.  
- **SSID / BSSID:** need location permission and the location service switched on.  
- **Signal strength:** read from `WifiManager`; shown as unavailable when the device does not report it.  
- **Port scan:** TCP only, one /24, 11 ports. Scan only networks you own.  
- **Speed test:** download only, 25 MB per run, from Cloudflare's public endpoint. There is no upload test because that would need an endpoint that accepts uploads on the user's behalf.  
- **DNS:** uses the system resolver, so results may be cached.  
- **Subnetting:** IPv4 only, and splits produce equal-size blocks; per-VLAN variable sizing (VLSM) is not automated.

## What was verified

| Check | Result |
| :---- | :---- |
| `flutter analyze` | No issues found |
| `flutter test` | 10 tests pass: IPv4 /24 and input errors, IPv6 (compressed/expanded, address types, IPv4-mapped, bad input), subnet splitting by count and by host count plus its errors, phone layout, wide rail layout at 1400×900 |
| `./gradlew :app:compileDebugKotlin` | BUILD SUCCESSFUL — Kotlin, all Android plugins, manifest merge, resources and AAR metadata checks |
| Android on a physical phone | Built and run by the author; the screenshots above come from that build |
| Windows build and run | Built and run by the user on Windows; confirmed working |
| Full APK packaging in CI | Not run; there is no CI configuration in this repository |

## Repository layout

```
lib/
  main.dart                 app entry, theme, Arabic locale and RTL
  src/shell.dart            adaptive shell: side rail (desktop/wide) or grid (phone)
  src/tool_catalog.dart     single tool list shared by rail, grid and history
  src/platform.dart         platform detection
  src/history.dart          local history in shared_preferences
  src/proc.dart             process runner that streams output lines
  src/subnet.dart           IPv4 / CIDR arithmetic
  src/subnet_split.dart     equal-size subnet splitting
  src/ipv6.dart             IPv6 parsing, compression and address types
  src/native.dart           Android MethodChannel (RSSI, location settings)
  src/widgets.dart          cards, value rows, notices, copy buttons
  src/screens/              one screen per tool, plus history
android/  windows/          platform runners
test/                       unit and widget tests
```

## العربية

**Network Toolkit** تطبيق Flutter واحد يعمل على أندرويد وويندوز، فيه عشر أدوات شبكة تعمل كلها على الجهاز: حاسبة IPv4 وIPv6، تقسيم الشبكات، ping، traceroute، فحص المنافذ عبر TCP، معلومات الواي فاي، استعلام DNS، قياس سرعة التنزيل، وجدول ARP على ويندوز.

الواجهة عربية بالكامل (RTL، Material 3، وضع ليلي ونهاري)، مع زر نسخ في كل نتيجة وسجل محلي لآخر 20 عملية، وتخطيط يتغيّر تلقائياً: قائمة جانبية على ويندوز والشاشات العريضة، وشبكة أدوات على الهاتف.

البناء: `flutter pub get` ثم `flutter build apk --release` لأندرويد، و`flutter build windows --release` لويندوز بعد تفعيل سطح المكتب مرة واحدة.

الحدود: جدول ARP ممنوع على أندرويد منذ أندرويد 10 (تظهر رسالة توضيحية)، بعض أجهزة أندرويد تمنع ICMP، اسم الشبكة يحتاج صلاحية الموقع، فحص المنافذ TCP فقط على /24 واحدة، وقياس السرعة للتنزيل فقط.