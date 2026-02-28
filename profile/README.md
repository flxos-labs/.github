<p align="center">
  <img src="https://raw.githubusercontent.com/flxos-labs/flxos/main/assets/branding/logo.svg" alt="FlxOS Labs" width="420" />
</p>

<p align="center">
  <strong>Building the future of embedded operating systems</strong>
</p>

<p align="center">
  <a href="https://github.com/flxos-labs/flxos/actions/workflows/build.yml"><img src="https://github.com/flxos-labs/flxos/actions/workflows/build.yml/badge.svg" alt="Build" /></a>
  <a href="https://github.com/flxos-labs/flxos/actions/workflows/code-quality.yml"><img src="https://github.com/flxos-labs/flxos/actions/workflows/code-quality.yml/badge.svg" alt="Code Quality" /></a>
  <a href="https://github.com/flxos-labs/flxos/releases"><img src="https://img.shields.io/github/v/release/flxos-labs/flxos?include_prereleases&label=latest%20release&color=4f46e5" alt="Release" /></a>
  <a href="https://github.com/flxos-labs/flxos/blob/main/LICENSE"><img src="https://img.shields.io/github/license/flxos-labs/flxos?color=0891b2" alt="License" /></a>
</p>

---

## About Us

**FlxOS Labs** is an open-source organization dedicated to developing **FlxOS** — a modular, profile-driven operating system that started on ESP32-family microcontrollers and is growing toward **desktop platforms**. We believe every device — from a tiny MCU to a full desktop — deserves a rich, well-architected software platform that is both powerful and easy to work with.

## 🚀 FlxOS

FlxOS provides a complete application framework with a graphical user interface, modular hardware abstraction, and a powerful profile-based build system — all from a single codebase.

### ✨ Highlights

| | Feature | Description |
|---|---|---|
| 🖥️ | **Rich Touch UI** | LVGL-powered interface with theming, animations, and smooth interactions |
| 🔌 | **Multi-Board Support** | Profile system targeting ESP32, ESP32-S2, S3, C3, C6, H2, and P4 |
| 📱 | **Built-in Applications** | Calendar, File Manager, Image Viewer, Text Editor, Settings, System Info & more |
| 🛜 | **Connectivity** | WiFi, networking, and related system services |
| 🧩 | **Modular Architecture** | Clean separation across Core, Kernel, HAL, UI, and Services layers |
| ⚡ | **One-Command Builds** | Unified CLI for profile selection, building, flashing, and releasing |
| 🎨 | **Display-Agnostic** | LovyanGFX backend supporting ILI9341, ST7789, and many more controllers |
| 🔧 | **Headless Mode** | Run without a display for embedded or server use cases |

### 🏗️ Architecture

```
FlxOS
├── Applications/     User-facing apps (calendar, files, settings, tools, …)
├── Apps/             App framework and lifecycle management
├── Core/             Core OS headers and utilities
├── Firmware/         Firmware entry point and initialization
├── HalModule/        Hardware Abstraction Layer (HAL)
├── Kernel/           Kernel services (tasks, memory, logging)
├── Connectivity/     WiFi and networking modules
├── Services/         System services
├── System/           Drivers, buses, and peripherals
├── UI/               LVGL UI framework, themes, and widgets
├── Profiles/         Board/device profiles (YAML-driven)
└── Buildscripts/     CMake modules, profile loader, HW code generator
```

### ⚙️ Quick Start

```bash
# Clone
git clone --recurse-submodules https://github.com/flxos-labs/flxos.git && cd flxos

# Select a profile and build
python flxos.py select esp32s3-ili9341-xpt
python flxos.py build

# Flash to device
python flxos.py flash --port /dev/ttyUSB0
```

> **Prerequisites:** [ESP-IDF v5.5+](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/), Python 3.10+, CMake 3.16+

## 📦 Repositories

| Repository | Description |
|---|---|
| [`flxos`](https://github.com/flxos-labs/flxos) | The main FlxOS operating system |
| [`flxos-labs.github.io`](https://github.com/flxos-labs/flxos-labs.github.io) | Project website and documentation |

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/ESP--IDF-v5.5-E7352C?logo=espressif&logoColor=white" alt="ESP-IDF" />
  <img src="https://img.shields.io/badge/LVGL-9.x-6B3FA0?logo=data:image/svg+xml;base64,&logoColor=white" alt="LVGL" />
  <img src="https://img.shields.io/badge/LovyanGFX-1.x-00A98F" alt="LovyanGFX" />
  <img src="https://img.shields.io/badge/C++-17-00599C?logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/CMake-3.16+-064F8C?logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python" />
</p>

## 🗺️ Roadmap

- ✅ **ESP32 Embedded** — Full OS with touch UI, HAL, apps, and profile-driven builds
- 🔜 **Desktop Support** — Expand FlxOS to run natively on Linux, macOS, and Windows desktops
- 🔜 **Simulator** — Desktop-based simulator for rapid UI and app development without hardware
- 🔜 **Plugin Ecosystem** — Community-driven app and driver extensions

## 🤝 Contributing

We welcome contributions from the community! Whether it's reporting bugs, suggesting features, improving documentation, or submitting code — every contribution matters.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please ensure your code passes the CI checks before submitting:

```bash
bash scripts/code_format.sh    # Format code
bash scripts/code_quality.sh   # Run quality checks
```

## 📄 License

FlxOS is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)** — see the [LICENSE](https://github.com/flxos-labs/flxos/blob/main/LICENSE) for details.

---

<p align="center">
  <sub>Built with ❤️ by <strong>FlxOS Labs</strong></sub>
</p>
