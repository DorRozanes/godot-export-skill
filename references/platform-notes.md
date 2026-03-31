# Platform Notes

## Repeatable setup on a new machine

### 1. Confirm the editor version

- Read the project-local editor binary version if present.
- Install export templates for the exact same version string.
- For Godot `4.6.1.stable`, the templates directory must be:
  - `%APPDATA%\Godot\export_templates\4.6.1.stable`

### 2. Install templates from official release assets

- Prefer GitHub release assets over SourceForge redirect pages.
- The release asset used successfully during investigation was the `Godot_v4.6.1-stable_export_templates.tpz` package from the official `4.6.1-stable` release.
- If PowerShell `Expand-Archive` fails on `.tpz`, use a ZIP-capable extractor that can read the file directly.

### 3. Windows export checklist

- Matching templates installed.
- `export_presets.cfg` contains a `Windows Desktop` preset.
- `binary_format/embed_pck=true`.
- Project imports completed.
- Export command returns a real `.exe` in `builds/windows/`.

### 4. Android export checklist

- Matching templates installed.
- Java available.
- Android SDK installed.
- Godot editor settings point at those paths.
- Debug keystore exists and the preset references it.
- App icon is configured in `project.godot`.
- Android launcher icons are explicit PNG files in the preset.
- ETC2/ASTC import support is enabled in the editor.
- The project has been reimported after enabling ETC2/ASTC.

### 5. iOS expectations

- iOS preset preparation can be done on Windows.
- Final export requires:
  - macOS
  - Xcode
  - Apple App Store Team ID

## Findings from the investigated Windows machine

### Confirmed working

- Windows export produced a release `.exe` with embedded PCK after template installation.

### Confirmed available

- Java JDK was installed.
- Android SDK was installed.
- A debug keystore existed.

### Resolved after manual editor action

- Android export was originally blocked by Godot's generic `configuration errors` validator.
- The decisive missing requirement was ETC2/ASTC texture import support for Android.
- A script changed project config and cleared import cache, but that alone was not enough; the reliable fix was enabling the ETC2/ASTC-related option in the editor UI and letting Godot reimport.
- After that, Android export completed successfully and produced a signed APK.

## Agent guidance

- Prefer CLI for repeatable exports, template installation checks, and APK verification.
- Prefer the matching console editor binary over the GUI binary when debugging exports.
- Do not assume every editor-only toggle can be changed reliably from scripts.
- When Godot shows generic Android configuration errors, ask the user to inspect the Android export preset in the editor and relay the exact warning text.
