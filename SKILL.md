---
name: godot-export-packaging
description: Export Godot 4 projects to Windows, Android, and iOS with reproducible machine setup guidance, export preset structure, and troubleshooting. Use when Codex needs to prepare export presets, install templates, verify SDK/signing prerequisites, run CLI exports, or diagnose platform-specific export blockers.
---

# Godot Export Packaging

Use this skill when a Godot project needs repeatable packaging on a new machine.

## Workflow

1. Inspect `project.godot` and check whether `export_presets.cfg` already exists.
2. Verify the exact Godot editor version in use and install the matching export templates before attempting exports.
3. Verify machine prerequisites by platform.
4. Add or fix project icons and export presets.
5. Run imports first, then export from the CLI.
6. If mobile export fails, switch from the GUI editor binary to the matching console binary so Godot prints real errors.

## Prerequisites

### All platforms

- Match export templates to the editor version exactly. For example, Godot `4.6.1.stable` requires templates in `%APPDATA%\\Godot\\export_templates\\4.6.1.stable`.
- Use the official release assets from GitHub Releases when possible; SourceForge links may return HTML wrappers.
- Run `--import` once before exporting so newly added icons and resources are imported.

### Windows

- Windows desktop export works from Windows once the matching templates are installed.
- To embed the `.pck` into the `.exe`, set `binary_format/embed_pck=true` in the Windows preset.
- A working export command is:

```powershell
& '.\Godot_vX.Y.Z-stable_win64.exe' --headless --path . --export-release 'Windows Desktop' 'builds/windows/Game.exe'
```

### Android

- Verify Java and Android SDK paths in Godot editor settings:
  - `export/android/java_sdk_path`
  - `export/android/android_sdk_path`
- Typical Windows paths that worked during investigation:
  - JDK: `C:\Program Files\BellSoft\LibericaJDK-17\`
  - SDK: `C:\Users\<USER>\AppData\Local\Android\Sdk`
- Ensure a debug keystore exists. Common path and credentials:
  - Path: `C:/Users/<USER>/.android/debug.keystore`
  - User: `androiddebugkey`
  - Password: `android`
- Enable Android texture import support in the editor. If Godot shows `Target platform requires 'ETC2/ASTC' texture compression. Enable 'Import ETC2 ASTC' to fix`, the agent may not be able to clear it reliably from CLI alone; ask the user to enable the ETC2/ASTC import toggle in the editor and let Godot reimport.
- Prefer explicit PNG launcher icons in the Android preset over relying only on `application/config/icon`.
- If export still fails with the generic message `Cannot export project with preset "Android" due to configuration errors`, use the matching console editor binary from the official Windows zip (`Godot_vX.Y.Z-stable_win64_console.exe`) to get more output. The GUI binary often hides useful diagnostics.
- Expect CLI limits. Godot may still hide the exact missing Android field, so the agent may need the user to open `Project -> Export -> Android` and report the visible warnings from the UI.

### iOS

- iOS export is not practically finishable from Windows.
- Godot validates `application/app_store_team_id`; if blank, export fails immediately.
- Full iOS packaging requires macOS plus Xcode. Treat Windows-side work as preset preparation only.

## What Worked

### Windows

- Installing the matching `4.6.1.stable` templates unblocked export.
- A Windows preset with `binary_format/embed_pck=true` produced a working single-file executable.

### Project-level setup that was useful

- Set `config/icon` in `project.godot`.
- Add explicit Android launcher PNGs and reference them in the Android preset.
- Keep output paths inside a project-local `builds/` directory.
- Use the matching console editor binary to get export progress, APK signing output, and more specific Android diagnostics than the GUI binary provides.

### Android

- Android export worked after:
  - matching templates were installed,
  - SDK/JDK/keystore settings were present,
  - launcher icons were set explicitly, and
  - ETC2/ASTC texture import support was enabled in the editor and the project was reimported.
- The successful export path produced a signed APK via the legacy build system and `apksigner`.

## What Was Only Partially Successful

- Installing templates alone was not enough.
- Supplying JDK, SDK, keystore path, alias, and password in both preset/editor settings still left a generic Android configuration error until the texture import setting was fixed in the editor.
- Scripted attempts to toggle ETC2/ASTC support were only partially successful; the reliable fix came from the user enabling the setting manually in the Godot editor.
- Probe-style editor introspection was useful for investigation, but it was not the thing that solved Android export.
- Godot CLI output for Android can remain too generic, so UI-driven inspection of the Export dialog is sometimes necessary.

## Recommended Android Debug Sequence

1. Install matching export templates.
2. Verify JDK and Android SDK paths in `%APPDATA%\Godot\editor_settings-<major.minor>.tres`.
3. Verify `debug.keystore` exists and the preset includes:
   - `keystore/debug`
   - `keystore/debug_user`
   - `keystore/debug_password`
4. Ensure the project has `config/icon` set.
5. Ensure Android launcher icon paths point to imported PNG files.
6. Open the editor and clear any Android export warnings shown in `Project -> Export -> Android`. In particular, enable `Import ETC2 ASTC` when Godot asks for ETC2/ASTC texture compression.
7. Reimport assets.
8. Run:

```powershell
& '.\Godot_vX.Y.Z-stable_win64_console.exe' --headless --verbose --path . --export-debug 'Android' 'builds/android/Game.apk'
```

9. If Godot still reports only generic configuration errors, ask the user to inspect the editor UI and report the exact warnings; the Export dialog may show the missing field more clearly than CLI output.

## Files To Inspect

- `project.godot`
- `export_presets.cfg`
- `%APPDATA%\Godot\editor_settings-<major.minor>.tres`
- `%APPDATA%\Godot\export_templates\<version>\`
- `%APPDATA%\Godot\keystores\`

## References

- Read [references/platform-notes.md](references/platform-notes.md) for a fuller checklist and machine-to-machine replication notes.
- Copy from [assets/export_presets.sample.cfg](assets/export_presets.sample.cfg) when you need a baseline preset file for Windows, Android, and iOS.
