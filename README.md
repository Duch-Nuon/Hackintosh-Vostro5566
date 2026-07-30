# Hackintosh Setup — Dell Vostro 5566

> **Hardware:** Intel Core i5 7th Gen (Kaby Lake) · 16 GB RAM · 256 GB SSD · Intel HD 620
>
> **Platform:** Same as Dell Inspiron 15 5566/5567 — well-supported for Hackintosh.

---

## Folder Structure

```
Hackintosh-Vostro5566/
├── 01-downloads/              # Raw files you download
│   ├── OpenCore/              # OpenCore release ZIP
│   ├── macOS/                 # macOS installer (when you have it)
│   ├── kexts/                 # Individual kext downloads
│   └── tools/                 # USB creation & EFI tools
│
├── 02-EFI/                    # Your working EFI (copy to USB/SSD later)
│   ├── BOOT/
│   │   └── BOOTx64.efi
│   └── OC/
│       ├── ACPI/              # SSDT patches (.aml files)
│       ├── Drivers/           # .efi drivers
│       ├── Kexts/             # Kernel extensions
│       ├── Resources/         # OpenCore theme/images (optional)
│       ├── Tools/             # OpenCore shell tools
│       └── config.plist       # Main config (edit this!)
│
├── 03-backup/                 # BIOS settings notes, original EFI backup
│   ├── bios-settings.txt
│   └── original-efi-backup/
│
├── 04-reference/              # EFI from similar Dell laptops (study only)
│   └── inspiron-5567-efi/
│
└── README.md                  # This file
```

### Quick-create command (Linux)

```bash
mkdir -p ~/Hackintosh-Vostro5566/{01-downloads/{OpenCore,macOS,kexts,tools},02-EFI/OC/{ACPI,Drivers,Kexts,Resources,Tools},03-backup/original-efi-backup,04-reference}
```

---

## Downloads Checklist

| Item | URL | Destination |
|------|-----|-------------|
| OpenCore (latest stable) | https://github.com/acidanthera/OpenCorePkg/releases | `01-downloads/OpenCore/` |
| ProperTree (edit config.plist) | https://github.com/corpnewt/ProperTree | `01-downloads/tools/` |
| GenSMBIOS (generate serial/MLB) | https://github.com/corpnewt/GenSMBIOS | `01-downloads/tools/` |
| Lilu.kext | https://github.com/acidanthera/Lilu/releases | `02-EFI/OC/Kexts/` |
| VirtualSMC.kext | https://github.com/acidanthera/VirtualSMC/releases | `02-EFI/OC/Kexts/` |
| WhateverGreen.kext | https://github.com/acidanthera/WhateverGreen/releases | `02-EFI/OC/Kexts/` |
| AppleALC.kext | https://github.com/acidanthera/AppleALC/releases | `02-EFI/OC/Kexts/` |
| RestrictEvents.kext | https://github.com/acidanthera/RestrictEvents/releases | `02-EFI/OC/Kexts/` |
| VoodooPS2Controller.kext | https://github.com/acidanthera/VoodooPS2/releases | `02-EFI/OC/Kexts/` |
| VoodooI2C + VoodooI2CHID | https://github.com/VoodooI2C/VoodooI2C | `02-EFI/OC/Kexts/` |
| Intel WiFi (itlwm) — if Intel 3165 | https://github.com/OpenIntelWireless/itlwm | `02-EFI/OC/Kexts/` |
| ComboJack (headphone jack) | https://github.com/hackintosh-stuff/ComboJack | `02-EFI/OC/Kexts/` |

### Reference EFI (study only — do NOT copy as-is)

- [Hackintosh Dell Inspiron 15 5567](https://github.com/AmrMohamad/Hackintosh_Dell_Inspiron_15_5567) — closest match
- [Dell Vostro 3568 OpenCore EFI](https://github.com/abbasabidii/hackintosh-Dell-Vostro-3568-macOS-EFI-OpenCore) — same 7th gen i5 platform

---

## Hardware Compatibility

| Component | Expected | Hackintosh Notes |
|-----------|----------|------------------|
| CPU | i5 7th Gen (Kaby Lake) | Good support; use `MacBookPro14,1` SMBIOS |
| GPU | Intel HD 620 | Works with WhateverGreen |
| RAM | 16 GB | Plenty for macOS |
| SSD | 256 GB | Fine; leave ~50 GB free after install |
| Audio | Realtek ALC3246 | Try layout-id `56` or `11`; may need ComboJack |
| WiFi | **Check yours first!** | Intel AC 3165 → itlwm/HeliPort. Qualcomm → replace card or USB WiFi |
| Ethernet | Realtek | Usually works out of the box |
| Trackpad | Synaptics/I2C | VoodooI2C kexts |
| Fingerprint | Likely present | Won't work — disable in BIOS if possible |

### Check your WiFi card (run on Linux)

```bash
lspci -nn | grep -i network
```

- **Intel 3165 / 3160** → Good, use itlwm kext
- **Qualcomm QCA9565 / QCA9377** → Replace M.2 card (~$15–25 for Intel 9260/AX200) or use USB WiFi

---

## BIOS Settings

Save these in `03-backup/bios-settings.txt` before making changes:

| Setting | Value |
|---------|-------|
| SATA Operation | **AHCI** |
| Secure Boot | **Disabled** |
| Legacy/CSM | **Disabled** (UEFI only) |
| VT-d | **Disabled** (or enable + `DisableIoMapper` in config) |
| CFG Lock | **Disabled** if available (may need modded BIOS) |
| Fast Boot | **Disabled** |
| USB Boot | **Enabled** |

---

## Recommended macOS Version

| Version | Notes |
|---------|-------|
| **Ventura 13** | Well supported — recommended starting point |
| **Sonoma 14** | Well supported |
| **Sequoia 15** | Possible but more tuning; 16 GB RAM is minimum |

Start with **Ventura** or **Sonoma** for the smoothest experience.

---

## Setup Steps

### Phase 1 — Prepare (on Linux)

- [ ] Create folder structure (command above)
- [ ] Check WiFi card model (`lspci`)
- [ ] Download OpenCore release ZIP
- [ ] Download all required kexts
- [ ] Download ProperTree and GenSMBIOS
- [ ] Clone reference EFI repos into `04-reference/`
- [ ] Note current BIOS settings in `03-backup/bios-settings.txt`

### Phase 2 — Build EFI

- [ ] Extract OpenCore → copy `X64/EFI` contents into `02-EFI/`
- [ ] Add kexts to `02-EFI/OC/Kexts/`
- [ ] Build `config.plist` using [Dortania Kaby Lake laptop guide](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/kaby-lake.html)
- [ ] Generate unique SMBIOS with GenSMBIOS (`MacBookPro14,1`) — **never use someone else's serial**
- [ ] Add SSDTs from reference EFI if needed (SSDT-EC, SSDT-PNLF, SSDT-XOSI, etc.)
- [ ] Validate config with OpenCore Sanity Checker

### Phase 3 — Create Bootable USB

- [ ] Get a 16 GB+ USB drive
- [ ] Create macOS installer on USB (method depends on how you obtain macOS)
- [ ] Copy your `02-EFI/` folder to the USB's EFI partition
- [ ] Configure BIOS settings (see table above)

### Phase 4 — Install macOS

- [ ] Boot from USB → OpenCore picker → macOS installer
- [ ] Disk Utility → erase target partition as APFS
- [ ] Install macOS
- [ ] Reboot → boot from USB again → finish setup
- [ ] Copy `EFI` folder from USB to SSD's EFI partition (use MountEFI or similar)
- [ ] Reboot from SSD — should boot without USB

### Phase 5 — Post-Install

- [ ] Install HeliPort app (if using itlwm for Intel WiFi)
- [ ] Install ComboJack daemon (if headphone jack doesn't work)
- [ ] Test: sleep/wake, brightness keys, audio, trackpad gestures
- [ ] Sign into iCloud (after valid SMBIOS)
- [ ] Update OpenCore and kexts as needed

---

## Key Guides

- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [Kaby Lake Laptop config.plist](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/kaby-lake.html)
- [Post-Install](https://dortania.github.io/OpenCore-Post-Install/)

---

## Important Warnings

1. **Back up** all data before partitioning — you will lose everything on the target drive.
2. **Never use another person's EFI/config as-is** — always generate your own SMBIOS serial numbers.
3. **256 GB SSD** is tight for dual-boot — consider a larger drive or external storage.
4. **Dual-boot with Windows:** leave space unpartitioned or create APFS during macOS install; keep Windows EFI entries.
5. **Fingerprint reader** will not work on macOS — disable in BIOS if possible.
6. **Qualcomm WiFi** does not work natively — budget for an Intel M.2 card swap.

---

## My Hardware Notes

> Fill these in when you check your laptop:

- WiFi card model: _______________
- Current OS: _______________
- BIOS version: _______________
- Target macOS version: _______________
- Dual-boot plan (yes/no): _______________

---

## Troubleshooting Quick Reference

| Problem | Likely Fix |
|---------|------------|
| Stuck at Apple logo | Verbose boot (`-v`), check kexts and config.plist |
| No WiFi | Check card model; install itlwm + HeliPort, or swap card |
| No audio | Try different layout-ids (56, 11, 28); install ComboJack |
| No trackpad | Add VoodooI2C + VoodooI2CHID kexts |
| Sleep/wake issues | Add/fix SSDT-GPRW, check `_PR.Wak` patches |
| iCloud won't sign in | Regenerate unique SMBIOS with GenSMBIOS |
| Boot loop after install | Copy EFI to SSD EFI partition; reset NVRAM |
