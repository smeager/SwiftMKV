# SwiftMKV

A modern, native macOS SwiftUI frontend for [MakeMKV](https://www.makemkv.com/) (`makemkvcon`) with automatic movie/TV identification, smart Plex/Jellyfin naming, in-place MKV metadata editing, and an optional decoupled Apple Silicon transcoding queue — built with Swift 6 and first-party Apple frameworks only (zero third-party dependencies).

![SwiftMKV Image](swiftmkv.jpg)

## Requirements

- macOS 14.0+ (Apple Silicon or Intel)
- **[MakeMKV](https://www.makemkv.com/)** *(required)* — installed in `/Applications/MakeMKV.app` (or configured in **Settings → Engines**)
- **[MKVToolNix](https://mkvtoolnix.download/)** *(optional)* — enables instant in-place MKV metadata/flag editing, cover art embedding, and metadata carry-over across transcodes (`MKVToolNix*.app` or `brew install mkvtoolnix`)
- **[HandBrakeCLI](https://handbrake.fr/)** *(optional)* — enables the decoupled background transcoding queue with Apple VideoToolbox hardware presets (`brew install handbrake`)

## Features

- **Modern Native macOS Workspace:** In-app sidebar navigation (`⌘1`–`⌘8`) for Rip Workspace, Batch Queue, Transcode Queue, Rip History, MKV Editor, Language Rules, Settings (`⌘,`), and Activity Log (`⌘L`) with zero modal popups, an auto-hiding Track Inspector, and built-in **Interface Scaling** (`90%`–`145%`, `⌘+` / `⌘-` / `⌘0`).
- **Automatic Movie & TV Identification:** Cleans raw disc names and fetches titles, years, runtimes, and poster art using **Apple iTunes Search** (zero-config default) or an optional **TMDB API key** (adding IMDb IDs, high-res posters, and full TV season episode lists).
- **Smart File Naming & Per-Title Overrides:** Formats rips with Descriptive, Plex/Jellyfin (`{tmdb-ID}`, `Extras/`, `Season XX/S01E01`), Clean Minimal, or Custom templates using format-aware tokens (`DVD`, `Blu-ray`, `4K Blu-ray`, resolution, codec, audio, Edition tags).
- **Non-Destructive Language & Track Rules:** Generates temporary `.mmcp.xml` profiles without touching `~/.MakeMKV/settings.conf`, with presets, multi-language pickers, lossless-preferred core dropping (keeps DTS-HD MA / TrueHD while skipping redundant cores), 3D MVC exclusion, FLAC conversion, and live Keep/Skip Track Inspector previews.
- **In-Place MKV Metadata Editor (`⌘5`) & Auto-Tagging:** Powered by `mkvpropedit`/`mkvmerge`, edits MKV segment titles, track names, ISO languages, flags (`Default`, `Forced`, `Commentary`, `SDH / HI`, `Enabled`), and embedded `cover.jpg` artwork in milliseconds — including **Fetch Poster…** right from Apple iTunes or TMDB. Automatically tags newly ripped MKVs after completion.
- **Decoupled Background Transcode Queue (`⌘3`):** Powered by `HandBrakeCLI` so your optical drive auto-ejects and resets for the next disc immediately while your Mac encodes in the background:
  - Curated presets: **Off (Direct Remux)** *(default)*, **Apple 4K HDR HEVC 10-bit (Hardware)**, **Apple 1080p HEVC 10-bit (Hardware)**, **Apple 1080p H.264 (Hardware)**, and **Archival Compact (`x265_10bit`)**.
  - Simple **Low / Medium / High** quality picker with an interactive widescreen compression preview (plus an **Advanced Quality Sliders** toggle for exact VT `Q` / `x265` `RF` tuning).
  - Audio modes: **Passthrough All**, **AAC 7.1 Surround**, **AC3 5.1 Surround** (cleanly downmixes 7.1 → 5.1 while leaving stereo tracks stereo), and **AAC Stereo**.
  - Automatic **Dolby Vision Auto-Skip Guard**, DVD-only deinterlacing, auto-crop, safe **Move Original Remux to Trash** cleanup after verified output, and full MKV metadata + `cover.jpg` preservation across transcodes.
- **Drives, Local Sources, Batch Queue & Full Backups:** Auto-detects optical drives with LibreDrive & AACS/BD+ diagnostics, supports drag-and-drop `.iso`, `.mkv`, `BDMV`, and `VIDEO_TS` folders, reliable back-to-back auto-eject (`diskutil` + `drutil` fallback), unattended Multi-Disc **Batch Queue** (`⌘2`), and decrypted/encrypted full-disc backups.
- **Telemetry, History, Webhooks & Engine Updates:** Real-time rip throughput (`MB/s`), transcode `fps` & ETA in the unified bottom status dock, free disk space guard, searchable **Rip History** (`⌘4`), post-rip Plex/Jellyfin refresh webhooks, in-app MakeMKV key registration, and live update checks for **MakeMKV**, **MKVToolNix**, and **HandBrakeCLI** in **Settings → Engines**.

---

For building from source, running unit tests, and packaging a styled `.dmg`, see [BUILD.md](BUILD.md).
