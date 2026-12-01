# ArchNet VPN Application

<p align="center">
  <img src="assets/images/logo.png" alt="ArchNet logo" width="220">
</p>

A **Flutter** client for the **ArchNet** VPN service.

## Overview

ArchNet is a cross-platform mobile application that connects to the ArchNet VPN network. Users sign in with their account, browse and select from available servers, and manage their VPN connection â with session details kept on-device.

## Key Features

- ð **Email & password login** against the ArchNet API, with inline validation and friendly error dialogs
- ð **Server list** and selection UI for choosing a VPN endpoint
- âï¸ **V2Ray connection control** (start/stop) through a platform channel, with a live status indicator (connecting / connected / disconnected)
- ð¾ **Local persistence** of user and session data with **Hive**
- ð **Device information** capture (Android hardware details)
- ð§¾ **Configuration file** handling (`conf.json`) for the VPN profile
- ð **RTL (Persian) UI** using the Vazir font
- ð± Multi-platform: Android, iOS, desktop and web targets included

## Technologies

- **Flutter / Dart**
- **dio** â HTTP client
- **hive / hive_flutter** â local storage
- **provider** â state management
- **device_info_plus** â device details
- **crypto** â hashing
- **flutter_expandable_fab** â expandable action UI

## Getting Started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone and run:

```bash
git clone https://github.com/Melika2082/ArchNet-VPN-Application.git
cd ArchNet-VPN-Application
flutter pub get
flutter run
```

> This client talks to the ArchNet backend API. A valid ArchNet account and network access are required to connect.

## Project Structure

```
lib/
âââ data/             # User info, preferences and server list models
âââ pages/            # Login, home and navbar screens
âââ services/         # Utility services
âââ snackBar/         # SnackBar helpers
âââ textFormFields/   # Email and password input fields
âââ vpnService/       # VPN manager and status provider
âââ widgets/          # Reusable UI widgets
âââ main.dart
```
