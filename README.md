# Switchr Update Channel (`sansaks-jpg/switchr-update`)

Public release distribution and automatic update feed for **Switchr** — live broadcast production switcher.

Because the main Switchr source repository (`sansaks-jpg/switchr`) is private, this public repository hosts:
- Raw JSON update manifests consumed by `Switchr.Core.Licensing.UpdateCheck` and the Switchr website (`switchr-web`).
- Public GitHub Releases and downloadable binaries for Windows, macOS, and Linux.

## Raw Manifest Feeds

| Channel / Purpose | Raw URL |
| :--- | :--- |
| **Windows Stable** | `https://raw.githubusercontent.com/sansaks-jpg/switchr-update/main/release-windows.json` |
| **Windows Beta** | `https://raw.githubusercontent.com/sansaks-jpg/switchr-update/main/release-windows-beta.json` |
| **Cross-Platform (`switchr-web`)** | `https://raw.githubusercontent.com/sansaks-jpg/switchr-update/main/release.json` |

## Manifest Schema

Each manifest follows the exact JSON schema parsed by `Switchr.Core.Licensing.SwitchrRelease.FromJson`:

```json
{
  "version": "0.01",
  "url": "https://github.com/sansaks-jpg/switchr-update/releases/tag/v0.01",
  "size_mb": 62.1,
  "min_windows": "10.0.19041",
  "sha256": "<lowercase-hex-sha256>",
  "notes": [
    "Catatan rilis dalam Bahasa Indonesia..."
  ],
  "notes_en": [
    "Release notes in English..."
  ]
}
```

### Field Reference

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `version` | `string` | Yes | Dot-separated numeric version without leading `v` (e.g. `"0.01"`, `"0.02"`, or `"0.02-beta.1"`). Parsed by `SwitchrVersion.Parse`. |
| `url` | `string` | Yes | Absolute HTTPS URL opened by Switchr when the user clicks **Download** (direct installer asset URL or GitHub Release page). |
| `size_mb` | `number \| null` | No | Installer size in megabytes. Displayed in-app as `Installer <N> MB.` when numeric; omitted when `null`. |
| `min_windows` | `string` | No | Minimum required Windows build (`Major.Minor.Build`, e.g. `"10.0.19041"` for Windows 10 2004+). |
| `sha256` | `string` | No | Lowercase hex SHA-256 checksum of the primary installer binary. |
| `notes` | `string[]` | No | Indonesian release notes displayed when app/web locale is Indonesian. |
| `notes_en` | `string[]` | No | English release notes displayed when app/web locale is English. |

`release.json` additionally includes `min_macos` and a `platforms` object (`windows`, `macos`, `linux`) for the `switchr-web` download cards.

## Publishing Releases from `sansaks-jpg/switchr`

When cutting a new Switchr release from `sansaks-jpg/switchr`:

1. **Build release artifacts** via `.github/workflows/build.yml` in `sansaks-jpg/switchr`:
   - `Switchr-Setup-win-x64.exe` (Windows Inno Setup installer)
   - `Switchr-Portable-win-x64.zip` (Windows portable archive)
   - `Switchr-macos-arm64.dmg` (macOS Apple Silicon image)
   - `Switchr-linux-x64.tar.gz` (Linux x64 archive)
2. **Create a GitHub Release** on `sansaks-jpg/switchr-update` tagged `v<version>` (e.g. `v0.01`, `v0.02`, or `v0.02-beta.1`) and attach the compiled artifacts.
3. **Update manifests** on `main`:
   - For **Stable** releases: update `release-windows.json`, `release-windows-beta.json` (if stable is newer than beta), and `release.json` with the new `version`, direct asset `url`, computed `size_mb`, `sha256`, and bilingual `notes` / `notes_en`.
   - For **Beta** pre-releases (`-beta.N`): update only `release-windows-beta.json` and mark the GitHub Release as a pre-release.
4. **Verify** that all raw manifest URLs return HTTP `200 OK` with valid JSON and that `url` resolves to HTTP `200 OK` (or `302` to GitHub's CDN).
