<p align="center"><img src="assets/banner.png" alt="Illusion CarX II Livery Workshop" width="760"></p>

# Illusion CarX II Livery Workshop

Convert KiNO `.knvis` liveries from **CarX Drift Racing Online** into native `.share` files for **CarX Drift Racing Online 2**.

**[Download the latest release](https://github.com/SkyeBuru/Illusion_CarX_II_Livery_Workshop/releases/latest)** · [Report an issue](https://github.com/SkyeBuru/Illusion_CarX_II_Livery_Workshop/issues) · [Changelog](CHANGELOG.md)

## Getting started

1. Download the release ZIP and extract it.
2. Open `Illusion CarX II Livery Workshop.exe`.
3. Select your CarX II installation folder and a KiNO `.knvis` livery.
4. Confirm the destination car and output filename. Type a car name or model code and press Enter, or select it from the dropdown. Adjust scale and XYZ offsets using the coarse and fine buttons if needed.
5. Click **Create .share**, then import the livery in CarX II.

The default output location is the game's Cars folder. The in-app introduction is available at **Settings → About**.

## Features

- Native `.share` export without requiring a mod for recipients.
- Automatic vehicle detection with manual selection and filename fallback.
- Uniform scaling, XYZ adjustments in 0.100 and 0.010 steps, and vehicle-specific fitment presets.
- Customizable decal material translation.
- Drag-and-drop import, conversion statistics and optional reports.
- Custom fonts, backgrounds, colors, transparency and interface styles.
- Portable theme files and game compatibility checking.
- GitHub release checker and official support links in Settings → About.

## Requirements and compatibility

- Windows x64.
- [.NET 10 Windows Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-10.0.16-windows-x64-installer) for conversion and JSON preparation. The interface opens without it.
- CarX II 0.22.0 (supported metadata build) and an exported KiNO livery.

This is a beta utility. Game updates can break compatibility. Check **Settings → General → Check game compatibility**. Some decals or vehicle IDs may not convert, and fitment may need adjustment. Check the result in-game.

## Known limitations

- Each `.share` can contain up to 3,000 converted layers. If the export exceeds the limit, reduce the layer count in KiNO and try again.
- CarX II supports grouping. Workshop cannot yet convert KiNO layer groups or baked groups. Grouped decals may be missing or incorrect after conversion.
- Where possible, ungroup layers or restore baked groups to individual decals in KiNO before exporting the `.knvis` file.
- Check converted decal positioning, scale and materials in-game.

## Security and downloads

Update checks contact GitHub for public release metadata only. Startup checks are optional and off by default; no automatic downloads or installation.

The executable is currently unsigned. Download only from this official repository. Each release includes a SHA-256 checksum of its ZIP. To verify it in PowerShell:

```powershell
Get-FileHash .\Illusion_CarX_II_Livery_Workshop_v0.5.5.zip -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` in the corresponding release. The checksum verifies file integrity, not publisher identity or safety. The conversion workers are embedded and temporarily extracted when needed. No separate Python or Go installation is required.

## Credits

| Developer | Contribution |
| --- | --- |
| UpwardDragon | Original concept & original conversion engine development |
| SkyeBuru | Adjustment, fine tuning development & interface design |

An unofficial community utility by Illusion. Not affiliated with CarX Technologies or KiNO. Third-party names and artwork belong to their respective rights holders.
