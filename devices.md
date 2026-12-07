# Computers

Hardware reference for Gabriel's and Delsy's computers. Source: DxDiag reports dated 2026-12-07. Update when hardware changes; free space and drivers go stale quickly.

## KEHLSTEINHAUS - Gabriel's desktop

| Spec | Value |
|---|---|
| Type | Custom-built desktop, ASUS motherboard (BIOS 3607; board model not in the report) |
| Processor | AMD Ryzen 9 5950X, 16 cores / 32 threads |
| Memory | 64 GB |
| Graphics | AMD Radeon RX 570, 4 GB dedicated (driver 31.0.21924.61, Dec 2025) |
| Storage | Samsung 990 PRO 2 TB (C: 1,606 GB, D: 300 GB); Crucial P3 500 GB (E: 117 GB, F: 360 GB) |
| Monitor 1 | PW27EFI-144Hz, 1920 x 1080, DisplayPort, running at 60 Hz |
| Monitor 2 | LG UltraGear, 2560 x 1440, DisplayPort, 144 Hz |
| OS | Windows 11 Pro 64-bit, build 26300 |

Notes (as of 2026-12-07):
- The graphics card is the weak part; processor and memory could drive a much faster one.
- Monitor 1 runs at 60 Hz although the model is 144 Hz (cable or input setting suspected).
- E: nearly full (10 GB free).
- Ten identical LiveKernelEvent entries in the Windows error log; cause not determined.

## DUCHESS - Delsy's laptop

| Spec | Value |
|---|---|
| Type | Lenovo Yoga 9i 2-in-1 Aura Edition 14" Gen 10 (model 83LC), BIOS Q9CN25WW |
| Processor | Intel Core Ultra 7 258V, 8 cores (4 performance + 4 efficiency), 8 threads |
| Memory | 32 GB, built into the processor package, not upgradable |
| Graphics | Intel Arc 140V, integrated (driver 32.0.101.6326) |
| Storage | WD SN7100S 1 TB NVMe (C: 974.5 GB) |
| Display | 14" OLED touchscreen, 3840 x 2400, 60 Hz, HDR; reports 400 nits full-screen, about 617 peak |
| Battery | 75 Wh, 65 W charger (model spec, not from the report) |
| Ports | 2 x Thunderbolt 4, 1 more USB-C, 1 x USB-A, headphone jack (model spec) |
| OS | Windows 11 Pro 64-bit, build 26200 |

Notes (as of 2026-12-07):
- Graphics driver is old (late 2024); updating helps games.
- Windows error log shows repeated servicing failures naming the Spanish (Mexico) language pack.
- For games use 1920 x 1200, not native resolution.
