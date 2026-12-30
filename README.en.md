**The current version is on Google Play: [install HomeGrid Monitor](https://play.google.com/store/apps/details?id=com.socmaster.homegrid.monitor&hl=en&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dapk_repo)**

The 1.8.1 APK in this repository is outdated and no longer updated. It stays here only as an archive.

The app runs on an Android phone or TV box, reads your inverter and BMS at home, keeps the history and opens a dashboard in your computer’s browser. The Free plan covers one inverter and one BMS, with no end date. See the [equipment list](https://homegridmonitor.com/en/#equipment) and the [guides](https://homegridmonitor.com/en/guides/).

# HomeGrid Monitor

![HomeGrid Monitor v1.8](photo/homegrid-monitor-v1.8-banner.png)

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Local dashboard](https://img.shields.io/badge/Dashboard-HTTP%20%2B%20WebSocket-2563eb)
![BMS](https://img.shields.io/badge/BMS-JK%20%7C%20Daly%20%7C%20Felicity%20%7C%20SHBMS-16a34a)
![Remote access](https://img.shields.io/badge/Remote%20access-Cloudflare%20Quick%20Tunnel-f97316)
![Languages](https://img.shields.io/badge/Languages-UA%20%7C%20EN-0f172a)

`HomeGrid Monitor` is an Android app for local inverter, BMS, solar generation, and energy monitoring. It turns a regular Android phone into a permanent local hub: the phone reads device telemetry, keeps a background service running, and serves a web dashboard for the phone itself, a PC, or any other device in your network.

The project is built for home off-grid and hybrid energy systems where you want practical monitoring without a separate Raspberry Pi, ESP gateway, Home Assistant instance, or always-on external server.

## What HomeGrid Monitor Does

- shows inverter, battery, grid, load, and PV state in real time;
- collects history, charts, and energy summaries;
- works as a local dashboard hosted on an Android phone;
- opens from other devices on the LAN through a browser;
- supports BMS integrations over BLE/Wi-Fi depending on the model;
- includes a mini Dashboard for quick phone checks;
- manages supported inverter settings through the web UI;
- supports automations for `secondary output` and night tariff behavior;
- sends Telegram notifications for important events;
- can expose remote access through Cloudflare Quick Tunnel;
- includes Ukrainian and English localization.

## Who It Is For

HomeGrid Monitor is useful if you want to:

- see real battery and inverter state without manual checks;
- reuse an old Android phone as an always-on energy monitor;
- have one dashboard for inverter, BMS, PV, and energy data;
- keep monitoring local without requiring a cloud service;
- receive notifications for overheating, grid loss, high load, and other events;
- automate an auxiliary inverter output by SOC, PV, or load.

## Community and Feedback

- Channel: [t.me/homegridmonitor](https://t.me/homegridmonitor)
- User chat: [t.me/+xjeVqEiVlwI1MTky](https://t.me/+xjeVqEiVlwI1MTky)

## Support Development

The project is built and maintained manually. Financial support helps free up more time for development, hardware testing, and new feature work.

- Support: [send.monobank.ua/jar/8vxkAxfVWg](https://send.monobank.ua/jar/8vxkAxfVWg)

## Support Matrix

| Category | Supported |
| --- | --- |
| Inverters | ANENJI 4.2 kW, ANENJI 6.2 kW, ANENJI 11, Aninerel 4.2 kW, Aninerel 6.2 kW, Aninerel 11 |
| Inverter profiles | `4.2`, `6`, `11`, `12` |
| BMS | JK BLE, partial Daly BMS, Felicity Wi-Fi BMS, Felicity BLE, SHBMS / Saihang BLE / Anenji |
| Dashboard | full dashboard, mini Dashboard, BMS pages, inverter settings, PV analytics |
| Access | Android WebView, LAN browser, Cloudflare Quick Tunnel |
| Notifications | Telegram notifications through a separate backend |
| Languages | Ukrainian, English |
| Android | Android 8.0+ |

Verified BMS models:

- `JK-PB2A16S20P (v19)`
- `JK-B1A8S20P (v19)`

Note: JK BLE usually allows only one active client connection at a time. If the official BMS app is open, `HomeGrid Monitor` may fail to connect.

## How It Works

1. An Android phone runs the local background service.
2. The service reads the inverter over TCP/UDP through a Wi-Fi datalogger.
3. BMS data is read through BLE or a Wi-Fi integration when supported by the model.
4. The local backend serves HTTP API, WebSocket, and the web dashboard.
5. The dashboard opens inside the APK or from a browser on the local network.
6. Cloudflare Quick Tunnel can be used for remote access.
7. Telegram notifications can be enabled for important events.

## Core Features

### Live inverter monitoring

- voltage, current, frequency, power, temperature;
- grid state, load, and operating modes;
- phase/output values for supported profiles;
- WebSocket updates without manual refresh.

### BMS monitoring

- SOC / SOH;
- charge, discharge, current, power;
- cells, delta, temperatures;
- balancing, MOS, flags, and status;
- battery cell chart;
- BMS-only mode without requiring an inverter connection.

### Dashboard and mini Dashboard

- full dashboard with `Power`, `Voltage`, `Current`, `Thermal`, `Cells`, and `Energy` charts;
- mini Dashboard for quick phone checks;
- light and dark themes;
- updated UI with navigation, compact blocks, and better mobile layout.

### PV analytics

- dedicated PV analytics section;
- long solar generation history;
- PV power and accumulated energy charts;
- site settings;
- generation model and forecast-oriented logic.

### Automations

- automations for `secondary output`;
- night tariff as part of the automation scenarios;
- scenarios based on SOC, PV generation, load, or combined conditions;
- ready presets and custom rules;
- execution log and automation events.

### Telegram notifications

- important events delivered directly to Telegram;
- notifications for overheating, low charge, high load, grid loss/restore;
- automation success and failure notifications;
- compact user-facing settings.

### Remote access

- Cloudflare Quick Tunnel for remote access to the local dashboard;
- useful when checking the system outside the home network;
- no manual port forwarding required for the typical quick tunnel flow.

### Inverter and BMS settings

- inverter settings page with categories;
- read/write access for supported parameters;
- settings diagnostics, snapshots, and change comparison;
- BMS details with `Settings`, `Flags`, and `Config` sections;
- in-app FAQ page.

### Local API

- local endpoints for status, history, energy summary, BMS, and settings;
- WebSocket for live updates;
- improved Android WebView and local API infrastructure in recent updates.

## Notable Releases

### v1.8

One of the largest project updates:

- automations for `secondary output` and night tariff behavior;
- Telegram notifications;
- remote access through Cloudflare Quick Tunnel;
- new PV analytics section;
- new BMS integrations: Felicity Wi-Fi, Felicity BLE, SHBMS / Saihang BLE / Anenji;
- refreshed interface with light and dark themes;
- updated mini Dashboard;
- improved telemetry, history, energy data, Android WebView, API, and WebSocket behavior;
- manual device geolocation selection;
- Ukrainian and English localization for new screens;
- removal of legacy components replaced by the new interface.

### v1.3

A release focused on stability, a new UI, and user-requested features:

- updated Android setup screen;
- status refresh and improved localization;
- dark theme for the whole app;
- partial Daly BMS support;
- in-app FAQ page;
- battery cell chart;
- optimized BMS-only operation without an inverter;
- bug fixes and stability improvements.

### v1.2

- night tariff as an automation scenario;
- mini Dashboard;
- inverter settings diagnostics;
- expanded inverter profile support;
- improved inverter settings screen;
- minimal PV support;
- bug fixes and stability improvements.

## Repository Contents

- `apk/app-release.1.8.1.apk` - current APK asset in this repository
- `photo/homegrid-monitor-v1.8-banner.png` - banner for the latest major update
- `photo/dashboard-full-v1.8.png` - updated full dashboard
- `photo/mini-dashboard-v1.8.png` - updated mini Dashboard
- `photo/pv-analytics-v1.8.png` - PV analytics
- `photo/pv-settings-v1.8.png` - PV site settings

This README describes the project evolution up to `v1.8`. The current installable APK is stored at `apk/app-release.1.8.1.apk`.

## Screenshots

### Full dashboard
![Full Dashboard](photo/dashboard-full-v1.8.png)

### Mini Dashboard
![Mini Dashboard](photo/mini-dashboard-v1.8.png)

### PV analytics
![PV Analytics](photo/pv-analytics-v1.8.png)

### PV settings
![PV Settings](photo/pv-settings-v1.8.png)

## Quick Start

1. Install the APK on an Android device.
2. Grant the required permissions: Bluetooth, Nearby devices, Notifications, and any other permissions requested by the APK.
3. Configure in the app:
   - BMS MAC or find the BMS with scan;
   - inverter IP;
   - local phone IP;
   - inverter TCP/UDP ports.
4. Tap **Start monitoring**.
5. Open the dashboard:
   - on the phone in the built-in view;
   - or from another device on the LAN at `http://<PHONE_IP>:18899/`.

## Network Recommendations

For stable operation, it is recommended to:

1. Reserve a DHCP IP for the phone.
2. Reserve a DHCP IP for the inverter Wi-Fi datalogger.
3. Keep the phone and inverter in the same subnet.
4. Disable `AP Isolation` / `Client Isolation` on the router.
5. Disable aggressive battery optimization for this app.

This removes a common issue where addresses change after a router or phone reboot and connectivity becomes unstable.

## Default Values

- local dashboard/API: `18899`
- inverter TCP: `8899`
- inverter UDP: `58899`

## Common Problems

### BMS does not connect

- close the official BMS app;
- restart Bluetooth;
- verify the MAC address;
- make sure the BMS is not already occupied by another client.

### Inverter does not respond

- verify IP and ports;
- verify that the phone and inverter are in the same LAN;
- check that the router does not isolate clients.

### Dashboard does not open from PC

- make sure the service is running;
- verify phone IP and port `18899`;
- check firewall, guest Wi-Fi, or other network restrictions.

## Limitations

- this is local monitoring inside your own network;
- BLE BMS access can be limited to a single active client;
- if inverter or network connectivity is lost, the dashboard shows the last available telemetry and connection errors;
- this repository contains a ready APK, not the full application source code.

## Security

Use the app only inside a trusted local network or through your own secure remote-access method.

## License

No separate open-source license is declared for this release repository. Unless the project owner states otherwise, treat the contents as `all rights reserved`.
