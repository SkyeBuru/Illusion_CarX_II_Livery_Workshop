# Changelog

## v0.6.0 — Batch conversion and baked groups

- Queue folders or multiple `.knvis` files and review detected cars before conversion.
- Override individual fitment, use saved vehicle presets or set batch defaults.
- Skip, rename or replace existing files. Pause or cancel between files and optionally write one JSON report.
- Export standalone `.knbgr` files as editable decals with optional XYZ adjustments, scale, yaw and design-specific presets.
- Download compatible stable updates in About, verify the package and confirm installation before restarting.
- Start new profiles in dark mode, highlight drag and drop and simplify the in-app release history.


## v0.5.7 — Portable metadata and Steam library detection

- Check for verified CarX II 0.22.0 metadata beside the executable before checking the game directory and local backup.
- Allow conversion with a verified portable file or backup even if the game folder is unavailable.
- Detect Steam libraries on additional drives and retain saved paths.
- Show the selected source in Settings → General → Check game compatibility.

## v0.5.6 — Local metadata backup (development build)

- Save a verified copy of compatible metadata locally and check it again before use.
- Protect the backup against incompatible replacements and allow manual import.
- Confirmed a 1,000-layer Chaser export using 0.22.0 metadata imported into 0.22.2.

## v0.5.5 — CarX II 0.22.0 compatibility

- Restored livery conversion for CarX II 0.22.0.
- Added Toyota Mark II JZX90 (Kyoto TM90), Toyota Chaser X80 (Kyoto TC18) and Nissan Skyline ER32 Sedan (Nishimo 32S).
- Improved vehicle detection and compatibility messages.
- Added a 3,000-layer limit per `.share`. The Workshop counts converted layers and stops oversized exports before saving. Existing files stay intact.

## v0.5.4 — Converter usability

- Coarse and fine controls for scale and XYZ, with centered values.
- Simplified labels and keyboard confirmation for unique destination car matches.
- Specific input validation messages and removal of the unrelated default car.
- KiNO disclaimer and documentation of unsupported groups.
- Existing engine, settings and GitHub update checker preserved.

## v0.5.3 — GitHub integration

- Manual update checks and optional startup checks (off by default).
- Nonblocking GitHub requests with stable numeric version comparison and clear error states.
- Official repository, releases and issue links.
- No automatic downloads or installation. Conversion engine unchanged.


## v0.5.2 — Initial public beta
- Illusion branding, embedded Windows icon, single-executable packaging and concise README.
- Runtime download button moved to the footer; direct Microsoft installer link.
- First-launch walkthrough, version-specific What's New and replay in About.
- General, Materials, Interface, Theme, About: reordered settings navigation.
- Hologram defaults to Caramel; Candy defaults to Metallic. Untouched old
  material tables migrate; customized tables and disabled translation persist.
- Credits: UpwardDragon, original concept and conversion engine; SkyeBuru,
  Workshop development/interface direction and in-game testing.

## v0.5.1 — Material translation
- Eight configurable source finishes mapped to five supported target finishes.
- Material-change counts; diagnostic JSON retains source material IDs.

## v0.5.0 — Interface overhaul
- Rounded controls, themed dropdowns, switches, optional icons and hover effects.
- Classic, Modern, Minimal and Soft interface styles; portable theme integration.

## v0.4.9 — Detection and layout
- Expanded model-code and legacy-name matching; filename fallback.
- Fitment presets moved above scale and position; game directory spacing.

## v0.4.8 — Conversion quality of life
- General settings, fitment presets, embedded car detection and drag-and-drop.
- Optional overwrite/reports, conversion statistics, compatibility check.
- Portable theme import/export.

## v0.4.7 — Simplified themes
- Shared main and subcategory colors, separate transparency, base color picker.
- Removed mouse-click dotted focus rectangles.

## v0.4.6 — Export and preferences
- Stale report no longer blocks filename reuse; real-time overwrite checks.
- Theme/General subcategories, button colors, red close hover, exit prompt.

## v0.4.5 — Vehicle names and status
- Real-world vehicle display names, filename-only input display, prominent export.
- Color-coded status feedback instead of notification pop-ups.

## v0.4.4 — Converter cleanup
- Main game directory selection, automatic metadata discovery, runtime check.
- Filename-only output and removal of original converter launcher.

## v0.4.3 — CarX II Livery Workshop
- Custom caption, font selection, background color controls and source restoration.

## v0.4.2 — Themes
- Fine/coarse scale buttons, custom theme and images, independent output directory.

## v0.4.1 — Path memory
- Persistent import, export, metadata and diagnostic directories.

## v0.4 XYZ Experimental — Initial Workshop extension
- Global XYZ offsets and frontend around the original conversion engine.

Original CarX Livery Bridge v0.4 — UpwardDragon
- Original concept and native livery conversion engine, catalog and decal mapping.

Unofficial community utility. Historical summaries describe the Workshop's
release changes, not a guarantee of compatibility with all game builds.
