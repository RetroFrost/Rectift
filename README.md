<p align="center">
    <img src="logo.png" alt="Rectify11 Logo" width="300">
</p>

---

<div align="center">

[![GitHub issues](https://img.shields.io/github/issues/RetroFrost/Rectift?style=flat-square)](https://github.com/RetroFrost/Rectift/issues)
[![GitHub pr](https://img.shields.io/github/issues-pr/RetroFrost/Rectift?style=flat-square)](https://github.com/RetroFrost/Rectift/pulls)
![GitHub license](https://img.shields.io/github/license/RetroFrost/Rectift?style=flat-square)
![GitHub release](https://img.shields.io/github/v/release/RetroFrost/Rectift?style=flat-square)
![GitHub Repo stars](https://img.shields.io/github/stars/RetroFrost/Rectift?style=flat-square)

</div>

<br/>

# **Rectify11 (Active Fork)**

Welcome to the actively maintained, community-driven fork of **Rectify11**.

While upstream development transitioned away, this fork is dedicated to delivering continuous updates, performance enhancements, bug fixes, and expanded theme/icon support to make Windows 11 truly consistent and seamless.

---

## **Why Choose This Fork?**

- **Active Maintenance & Support**: Regular updates, bug fixes, and community contributions.
- **Enhanced UI Consistency**: Replaces legacy Win32 icons, dialogs, and controls across modern Windows 11 builds (22H2, 23H2, 24H2).
- **Control Panel Integration**: Modernized DirectUI Control Panel applets and theme switcher options.
- **Safer Patching System**: Improved Phase 2 patch execution and system resource safety checks.
- **Multilingual Support**: Updated localized string resources across 20+ languages.

---

## **Features**

- **System Icon Rectification**: Modernized icons for core Windows binaries, DLLs, and system utilities.
- **Themes & Styling**: Native dark/light theme enforcement via `libmsstyle` and `SecureUxTheme`.
- **Customization Options**: Configurable installer options for Defender tweaks, Context Menu enhancements, and Start styling.
- **DirectUI Control Panel**: Modernized legacy Windows Control Panel pages.

---

## **Building from Source**

### **Prerequisites**
- **Windows 10/11**
- **Visual Studio 2022** with the following workloads:
  - .NET desktop development (.NET Framework 4.8 Target)
  - Desktop development with C++ (v143 toolset)
- **Git**

### **Build Steps**

1. Clone the repository:
   ```bash
   git clone https://github.com/RetroFrost/Rectift.git
   cd Rectift
   ```

2. Open `Rectify11Installer.sln` in Visual Studio 2022.

3. Select `Release` configuration and build the solution (`Ctrl+Shift+B`).

---

## **Contributing**

Contributions are welcome! Please feel free to open an issue or submit a pull request. Check out [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

---

## **License**

This project is licensed under the terms described in the [LICENSE](LICENSE) file.
