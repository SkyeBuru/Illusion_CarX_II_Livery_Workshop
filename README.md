<p align="center"><img src="assets/banner.png" alt="Illusion CarX II Livery Workshop" width="760"></p>

# Illusion CarX II Livery Workshop

Convert KiNO `.knvis` liveries from **CarX Drift Racing Online** into native `.share` files for **CarX Drift Racing Online 2**.

**[Download the latest release](https://github.com/SkyeBuru/Illusion_CarX_II_Livery_Workshop/releases/latest)** · [Report an issue](https://github.com/SkyeBuru/Illusion_CarX_II_Livery_Workshop/issues) · [Changelog](CHANGELOG.md)

## Getting started

1. Extract the entire player ZIP before starting the Workshop. Keep the included verified CarX II 0.22.0 `global-metadata.dat` beside the executable.
2. Open `Illusion CarX II Livery Workshop.exe`. Use **Settings → General → Check game compatibility** to confirm the metadata source.
3. Drop a livery onto **Converter**, confirm the car and output filename, then click **Create .share**. Import the result in CarX II.

The default destination is the game's Cars folder. New profiles start in dark mode. Existing users keep their saved themes and fitment presets.

## Convert a collection

Drop folders or several `.knvis` files onto the Workshop. **Batch Converter** builds one queue from multiple locations. Enable **Subfolders** before adding a folder to include nested files.

- Double-click a row to include or exclude it. Choose **Assign car** for missing or incorrect destinations.
- Use **Apply fitment** for a single livery. The Workshop uses a row override first, then the saved vehicle preset, then batch defaults, then original placement.
- Existing files are skipped by default. Choose automatic renaming or confirmed overwrite if needed.
- Pause or cancel after the current file. Batch settings can preserve subfolders, open the output folder and write one JSON report.

## Convert a baked group

Open a standalone `.knbgr` file in **Converter** and choose the destination car. Scale, position and yaw are optional. A saved group preset applies only to that design and car. The resulting `.share` contains individual editable decals. Group them in CarX II to make a reusable sticker.

## Finding compatible metadata

The Workshop checks these locations in order and uses the first verified CarX II 0.22.0 file.

1. `global-metadata.dat` beside the Workshop executable.
2. The selected game installation, including automatically detected Steam libraries on other drives.
3. The saved backup under `%LOCALAPPDATA%\Illusion CarX II Livery Workshop\Metadata`.

A verified file is saved locally for future launches. A game update cannot replace it with an incompatible copy. Open **Settings → General → Check game compatibility** to see which source is active. If none is available, use **Import metadata** to select your own 0.22.0 backup. Leave the game installation files untouched.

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
- A verified CarX II 0.22.0 metadata file and an exported KiNO livery. A 1,000-layer Toyota Chaser export using this metadata was successfully imported into **CarX II 0.22.2**.

This is a beta utility. Game updates can break compatibility. Check **Settings → General → Check game compatibility**. Some decals or vehicle IDs may not convert, and fitment may need adjustment. Check the result in-game.

## Known limitations

- Each `.share` can contain up to 3,000 converted layers. If the export exceeds the limit, reduce the layer count in KiNO and try again.
- Embedded group references in `.knvis` files and replacement PNG textures cannot be restored. Groups with unrecognized flags support JSON preparation only.
- Where possible, ungroup layers or restore baked groups to individual decals in KiNO before exporting the `.knvis` file.
- Check converted decal positioning, scale and materials in-game.

## Security and downloads

Update checks contact GitHub for public release metadata only. Startup checks are optional and off by default. Choose **Install** in **Settings → About** to download a compatible newer stable release. The Workshop verifies the ZIP against GitHub’s SHA-256 digest and asks before replacing the executable and restarting. Other files stay in place.

The executable is currently unsigned. Download only from this official repository. Each release includes a SHA-256 checksum of its ZIP. Run this command in PowerShell from the download folder.

```powershell
Get-FileHash .\Illusion_CarX_II_Livery_Workshop_v0.6.0.zip -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` in the corresponding release. The checksum verifies file integrity. The conversion workers are embedded and temporarily extracted when needed. No separate Python or Go installation is required.

## Credits

| Developer | Contribution |
| --- | --- |
| UpwardDragon | Original concept & original conversion engine development |
| SkyeBuru | Adjustment and fine-tuning development, interface design and in-game testing |

An unofficial community utility by Illusion. Not affiliated with CarX Technologies or KiNO. Third-party names and artwork belong to their respective rights holders.
