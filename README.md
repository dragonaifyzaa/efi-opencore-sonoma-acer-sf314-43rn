# 🍎 OpenCore EFI — Acer Swift 3 SF314-43 | macOS Sonoma

<div align="center">

**Stable OpenCore EFI for Acer Swift 3 SF314-43 (AMD Ryzen) running macOS Sonoma**

</div>

---

## ⚠️ Disclaimer

> This repository is intended for educational purposes only. Running macOS on non-Apple hardware violates Apple's macOS End User License Agreement. Use at your own risk. I am not responsible for any hardware damage or data loss.

---

## 💻 Hardware Specifications

| Component | Details |
|---|---|
| **Model** | Acer Swift 3 SF314-43 |
| **CPU** | AMD Ryzen 5 5500U / Ryzen 7 5700U (Lucienne) |
| **GPU** | AMD Radeon RX Vega 7 (iGPU) |
| **RAM** | 8GB / 16GB LPDDR4X 4266MHz |
| **Storage** | NVMe PCIe SSD |
| **Display** | 14" FHD IPS 1920×1080 |
| **WiFi / BT** | Realtek RTL8852BE *(see notes)* |
| **Audio** | Realtek ALC256 |
| **Trackpad** | ELAN / Synaptics I2C |
| **Keyboard** | PS/2 |
| **USB** | USB 3.2 Gen 1 (Type-A × 2), USB Type-C |
| **HDMI** | HDMI 2.0 |
| **Battery** | 56Wh |

---

## ✅ Compatibility Status

### Working
- [x] CPU Power Management (with AMD Power Gadget)
- [x] iGPU AMD Radeon Vega 7 (Hardware Acceleration)
- [x] Display & Brightness Control
- [x] Internal Audio — Speaker + Headphone jack (ALC256)
- [x] Trackpad (multi-finger gestures, click, scroll)
- [x] Keyboard (including all Fn keys)
- [x] USB 3.x Type-A
- [x] USB Type-C
- [x] HDMI Output
- [x] Sleep & Wake
- [x] Battery (percentage + charge indicator)
- [x] Webcam
- [x] iServices (iMessage, FaceTime, AirDrop — requires valid SMBIOS)

### Not Working / Limited
- [ ] **WiFi (Realtek RTL8852BE)** — no macOS driver available *(use a USB WiFi dongle or replace with an Intel/Fenvi card)*
- [ ] **Bluetooth** — depends on WiFi module
- [ ] **AirPlay to Mac** — untested
- [ ] **Continuity Camera** — requires Bluetooth + iPhone

### Untested
- [ ] SD Card Reader
- [ ] Thunderbolt (if applicable)

---

## 📁 EFI Structure

```
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/
    │   ├── SSDT-ALS0.aml
    │   ├── SSDT-EC.aml
    │   ├── SSDT-HPET.aml
    │   ├── SSDT-PLUG-ALT.aml
    │   ├── SSDT-PNLF.aml
    │   └── SSDT-USBX.aml
    ├── Drivers/
    │   ├── HfsPlus.efi
    │   ├── OpenCanopy.efi
    │   └── OpenRuntime.efi
    ├── Kexts/
    │   ├── AMDRyzenCPUPowerManagement.kext
    │   ├── AppleALC.kext
    │   ├── AppleMCEReporterDisabler.kext
    │   ├── BrightnessKeys.kext
    │   ├── ECEnabler.kext
    │   ├── HoRNDIS.kext            ← (optional, Android USB tethering)
    │   ├── Lilu.kext
    │   ├── NVMeFix.kext
    │   ├── RestrictEvents.kext
    │   ├── SMCBatteryManager.kext
    │   ├── SMCLightSensor.kext
    │   ├── SMCProcessor.kext
    │   ├── USBToolBox.kext
    │   ├── UTBMap.kext
    │   ├── VirtualSMC.kext
    │   ├── VoodooI2C.kext
    │   ├── VoodooI2CHID.kext
    │   ├── VoodooPS2Controller.kext
    │   └── WhateverGreen.kext
    ├── Resources/
    ├── Tools/
    └── config.plist
```

---

## 🔧 Configuration

### BIOS Settings

Enter BIOS by pressing `F2` on boot.

**Disable:**
- Secure Boot → **Disabled**
- Fast Boot → **Disabled**
- CSM (Compatibility Support Module) → **Disabled**

**Enable:**
- SATA Mode → **AHCI**
- Above 4G Decoding → **Enabled** *(if available)*

### SMBIOS

This repo does **not include a pre-filled SMBIOS** (Serial Number, MLB, UUID). You must generate your own using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).

Recommended SMBIOS for AMD Ryzen U-series + macOS Sonoma:

```
MacBookPro16,3
```

---

## 🚀 Installation Guide

### Preparation

1. **Download macOS Sonoma** via [OpenCore Legacy Patcher](https://dortania.github.io/OpenCore-Legacy-Patcher/) or the Mac App Store
2. **Flash to USB** (16GB minimum) using `createinstallmedia` or [Balena Etcher](https://etcher.balena.io/) with a recovery image
3. **Copy this EFI** to the EFI partition of your USB installer

### Installation

1. Boot from USB → select **"Install macOS Sonoma"** in the OpenCore picker
2. Format your target drive using **Disk Utility** → APFS + GUID Partition Map
3. Follow the standard macOS installation (may reboot several times — always boot from USB until complete)
4. Once inside macOS, **mount the internal EFI** partition and copy the EFI folder from your USB to it

### Post-Install

```bash
# Mount EFI using MountEFI or OpenCore Configurator
# Generate a new SMBIOS with GenSMBIOS
# Run USBToolBox to remap USB ports if needed
```

---

## 🛠️ Recommended Tools

| Tool | Purpose |
|---|---|
| [OpenCore Configurator](https://mackie100projects.altervista.org/) | Edit config.plist |
| [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) | Generate Serial Number / SMBIOS |
| [MountEFI](https://github.com/corpnewt/MountEFI) | Mount EFI partitions |
| [Hackintool](https://github.com/benbaker76/Hackintool) | USB mapping, system info |
| [IORegistryExplorer](https://github.com/utmapp/IORegistryExplorer) | Debug IOKit tree |
| [ProperTree](https://github.com/corpnewt/ProperTree) | Cross-platform plist editor |

---

## 📸 Screenshots

> *(Add your own screenshots here — About This Mac, System Information, etc.)*

---

## 📝 Changelog

| Version | Date | Notes |
|---|---|---|
| v1.0.0 | 2024-xx-xx | Initial release — macOS Sonoma 14.x |

---

## 🙏 Credits

- [Dortania's OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [AMD OSX Community](https://forum.amd-osx.com/)
- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, WhateverGreen, and more
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) — Trackpad support
- [AppleALC](https://github.com/acidanthera/AppleALC) — Audio support
- [SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor) — CPU power management

---

## 💬 Issues & Support

If you run into problems, please open a new [Issue](../../issues) and include:
- macOS version
- OpenCore version
- Panic log / error message (if any)
- Screenshots

---

<div align="center">
  Made with ☕ | Tested on Acer Swift 3 SF314-43
</div>
