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

Each Windows channel manifest (`release-windows.json`, `release-windows-beta.json`) follows the exact JSON schema parsed by `Switchr.Core.Licensing.SwitchrRelease.FromJson`:

```json
{
  "version": "0.04",
  "url": "https://github.com/sansaks-jpg/switchr-update/releases/download/v0.04/Switchr-Setup-win-x64.exe",
  "size_mb": 226.8,
  "size_bytes": 237770322,
  "min_windows": "10.0.19041",
  "sha256": "<64-char-lowercase-hex-sha256>",
  "portable_url": "https://github.com/sansaks-jpg/switchr-update/releases/download/v0.04/Switchr-Portable-win-x64.zip",
  "portable_size_mb": 312.1,
  "portable_size_bytes": 327299916,
  "portable_sha256": "<64-char-lowercase-hex-sha256>",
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
| `version` | `string` | Yes | Dot-separated numeric version without leading `v` (e.g. `"0.03"`, `"0.04"`, or `"0.04-beta.1"`). Parsed by `SwitchrVersion.Parse`. |
| `url` | `string` | Yes | Direct HTTPS asset URL for the primary installer binary (e.g. `.../releases/download/v0.04/Switchr-Setup-win-x64.exe`). Used by the in-app native auto-updater and `switchr-web`. |
| `size_mb` | `number \| null` | No | Installer size in megabytes. Displayed in-app as `Installer <N> MB.` when numeric; omitted when `null`. |
| `size_bytes` | `integer \| null` | No | Exact installer file size in bytes (positive 64-bit integer), used by the in-app updater for download progress and size verification. |
| `min_windows` | `string` | No | Minimum required Windows build (`Major.Minor.Build`, e.g. `"10.0.19041"` for Windows 10 2004+). |
| `sha256` | `string` | No | Full 64-character lowercase hex SHA-256 checksum of the primary installer binary (required for in-app native auto-update verification). |
| `portable_url` | `string` | No | Direct HTTPS asset URL for the Windows Portable ZIP archive (`Switchr-Portable-win-x64.zip`). |
| `portable_size_mb` | `number \| null` | No | Portable ZIP archive size in megabytes. |
| `portable_size_bytes` | `integer \| null` | No | Exact Portable ZIP archive size in bytes (positive 64-bit integer). |
| `portable_sha256` | `string` | No | Full 64-character lowercase hex SHA-256 checksum of the Windows Portable ZIP archive (required alongside `portable_url` for portable in-app auto-updates). |
| `fallback_urls` | `string[]` | No | Optional direct HTTPS mirror/fallback URLs for the installer asset. |
| `notes` | `string[]` | No | Indonesian release notes displayed when app/web locale is Indonesian. |
| `notes_en` | `string[]` | No | English release notes displayed when app/web locale is English. |

`release.json` is consumed by `switchr-web` and includes a `platforms` object (`windows`, `linux`, and optional `macos`) with per-platform direct asset `url`, `min_os`, `installer`, `size_mb`, `size_bytes`, and `sha256` fields (plus `portable`, `portable_url`, `portable_size_mb`, `portable_size_bytes`, and `portable_sha256` under `platforms.windows`).

## Publishing Releases from `sansaks-jpg/switchr`

When cutting a new Switchr release from `sansaks-jpg/switchr`:

1. **Build release artifacts** via `.github/workflows/build.yml` in `sansaks-jpg/switchr`:
   - `Switchr-Setup-win-x64.exe` (Windows Inno Setup installer)
   - `Switchr-Portable-win-x64.zip` (Windows portable archive)
   - `Switchr-macos-arm64.dmg` (macOS Apple Silicon image, when enabled)
   - `Switchr-linux-x64.tar.gz` (Linux x64 archive)
2. **Create a GitHub Release** on `sansaks-jpg/switchr-update` tagged `v<version>` (e.g. `v0.04` or `v0.04-beta.1`) and attach the compiled artifacts.
3. **Update manifests** on `main`:
   - For **Stable** releases: update `release-windows.json`, `release-windows-beta.json` (if stable is newer than beta), and `release.json` with the new `version`, direct asset `url` / `portable_url`, computed `size_mb` / `size_bytes` / `portable_size_mb` / `portable_size_bytes`, full 64-character lowercase hex `sha256` / `portable_sha256`, and bilingual `notes` / `notes_en`.
   - For **Beta** pre-releases (`-beta.N`): update only `release-windows-beta.json` and mark the GitHub Release as a pre-release.
4. **Verify** that all raw manifest URLs return HTTP `200 OK` with valid JSON, that `sha256` and `portable_sha256` are exact 64-character lowercase hex digests, and that direct asset URLs resolve to HTTP `200 OK` (or `302` to GitHub's CDN).
