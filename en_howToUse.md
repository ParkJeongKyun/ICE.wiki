# 📘 How to Use

ICE is a hex viewer and file analysis tool that runs right in your browser with nothing to install.
Your files are **never uploaded. They are analyzed only inside your browser.**

- Website: https://www.ice-forensic.com
- Screenshots in this guide are from v2026.11.18.

## Contents

1. [Open Files](#1-open-files)
2. [Screen Layout](#2-screen-layout)
3. [Hex Viewer](#3-hex-viewer)
4. [Image Analysis (EXIF, Map)](#4-image-analysis-exif-map)
5. [PNG Text Chunks](#5-png-text-chunks)
6. [Executable Analysis (PE)](#6-executable-analysis-pe)
7. [Search](#7-search)
8. [Data Inspector](#8-data-inspector)
9. [Hash and Data Converter](#9-hash-and-data-converter)
10. [Settings](#10-settings)
11. [Mobile](#11-mobile)
12. [Connect an AI Agent (Experimental)](#12-connect-an-ai-agent-experimental)
13. [Other Tools](#13-other-tools)

---

## 1. Open Files

![Start screen](https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/home.png)

- Click **Open** in the top menu, or drag a file onto the page. Analysis starts right away.
- Open several files to view them side by side in tabs.
- Any file can be opened. Images and Windows executables (PE) also get extra analysis results.

## 2. Screen Layout

![A photo opened in ICE](https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/photo.png)

| Area | Contents |
| --- | --- |
| Left **Info** | File info, thumbnail, map, EXIF, PE and other analysis results |
| Center **Hex Viewer** | File contents (offset, hex bytes, decoded text) |
| Right **Tools** | Search, Calculate Hash, Data Converter, Data Inspector |
| Bottom **Status Bar** | Selection length, offset, range, encoding |

What to check in **File Info**

- **MIME Type**: the real format detected from the **file content (signature)**, not from the extension.
- **Appropriate Extension**: the extension that matches the content. If it differs from the file name, the extension may have been faked.
- **Used Analysis Engines**: which analysis engines were used for this file.

## 3. Hex Viewer

- **Click** a byte to select it, or **drag** to select a range.
- **Right-click** to copy the offset, a hex string or ASCII text.
- Type a position in the **offset box** at the top right and press Enter to jump there. Click the `0x` on its left to switch between hexadecimal, decimal, octal and binary.
- Even multi-GB files scroll smoothly because only the visible rows are drawn.

## 4. Image Analysis (EXIF, Map)

When you open a photo, you see its thumbnail, a map of where it was taken and its EXIF data (see [Screen Layout](#2-screen-layout)).

- **Map**: if the photo has GPS coordinates, ICE shows the location and address.
  - **Only the coordinates** are sent to OpenStreetMap to draw the map and look up the address. You can turn this off in [Settings](#10-settings).
  - ICE also tells you when the location was deliberately wiped (0, 0).
- **Exif Info / IFD Info**: byte order, EXIF start and end offsets, and the IFD structure.

<img src="https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/exif-tags.png" alt="EXIF tags" width="500">

- **Exif Tags**: every tag, such as make, model, date taken, exposure and GPS.
  - `>` next to a tag name: jumps the hex viewer to **where that tag entry is in the file**.
  - `>` or `»` to the right of a value: jumps to where the value is actually stored (`»` means the value is stored separately elsewhere).
- Items with `>` next to the name (such as Exif Start Offset) also jump to that position.

## 5. PNG Text Chunks

<img src="https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/png.png" alt="PNG text chunks" width="500">

- When you open a PNG, ICE shows the IHDR info (size, color type and so on) and the list of **text chunks**.
- AI image generators often store the prompt and settings in a text chunk such as `parameters`.
- Click `>` next to a chunk to jump to it in the hex viewer.

## 6. Executable Analysis (PE)

<img src="https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/pe.png" alt="PE analysis" width="500">

ICE analyzes the structure of Windows executables (EXE, DLL, SYS).

1. Turn on [Settings](#10-settings) → Analysis Engines (WASM) → **PE Analysis (EXE/DLL)**. (Off by default)
2. Open an executable.

- Basics: architecture, entropy, compile time, entry point, import hash (ImpHash), Authentihash
- Headers (DOS, file, optional), sections, imports/exports, digital signatures, version info, TLS and more
- High entropy may mean the file is packed or encrypted.

## 7. Search

![Search results](https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/search.png)

1. Choose a type under **Search** on the right.
   - **Hex**: search hex bytes such as `FF D8 FF`
   - **ASCII**: search text such as `Exif` (click `Aa` for case-sensitive search)
2. Type the search term and press Enter. ICE jumps to and selects the first match.
3. Use `<` `>` to move between matches and `X` to reset.

- Searching runs in the background so the browser does not freeze, even on large files.
- Up to 1,000 matches are shown.

## 8. Data Inspector

<img src="https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/inspector.png" alt="Data Inspector" width="500">

Shows the bytes at the selected position interpreted in many formats.

- Integers (UInt8 to Int64), floats (Float32/64), binary, Base64, text (ASCII, UTF-8, UTF-16)
- Time (FILETIME, OLETIME, DOS date/time, time_t) and GUID
- Switch between **Little Endian / Big Endian**.
- You can treat a value as an offset and jump to it (useful for following pointers or lengths).
  - `»`: move forward from the current position by that value (relative offset)
  - `>`: go to that value counted from the start of the file (absolute offset)

## 9. Hash and Data Converter

<img src="https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/tools.png" alt="Calculate Hash and Data Converter" width="500">

- **Calculate Hash**: click SHA256, SHA512, MD5 or SHA1 to hash the whole file. Use the button next to the result to copy it.
- **Data Converter**: encode or decode Base64 and hex. **Swap** exchanges the input and output.

## 10. Settings

![Settings](https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/settings.png)

Click the gear icon in the top menu. Settings are saved in your browser and kept the next time you visit.

| Item | Description |
| --- | --- |
| Language, Theme | 한국어/English; Light, Dark or System |
| Notifications | Turn off messages such as "analysis complete" (errors are always shown) |
| Analysis Engines (WASM) | Turn all analysis, image analysis (EXIF, text chunks, location data transmission) and PE analysis on or off. The trash icon deletes an engine's cache and downloads it again |
| UI | Bytes per line, number base for offsets, encoding, date format |
| Panels | Hide the left/right panels or individual sections |

With all analysis turned off, ICE works as a lightweight hex viewer.

## 11. Mobile

<img src="https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/mobile.png" alt="Mobile screen" width="360">

- On mobile, the **Info / Tools** tabs are below the hex viewer.
- All features work the same as on desktop.

## 12. Connect an AI Agent (Experimental)

AI agents such as Claude Code can analyze the files you opened in ICE. ([WebMCP](https://developer.chrome.com/docs/ai/webmcp))

**You need**: Chrome 149 or later and [Claude Code](https://claude.com/claude-code)

1. Connect once from a terminal.

   ```bash
   claude mcp add -s user chrome-devtools -- npx chrome-devtools-mcp@latest --categoryExperimentalWebmcp
   ```

2. Start Claude Code in the folder that has your file, then ask something like:

   ```text
   Open https://www.ice-forensic.com, upload photo.jpg and tell me which camera took it and where
   ```

| Tool | What it does |
| --- | --- |
| `ice_list_files` | Open files and their real formats |
| `ice_read_hex` | Hex dump (up to 4096 bytes) |
| `ice_search` | Text/hex search |
| `ice_get_metadata` | EXIF, GPS, PNG text, PE summary |
| `ice_get_pe` | PE headers, sections, imports, signatures and more |
| `ice_strings` | ASCII / UTF-16LE strings |
| `ice_hash` | MD5, SHA-1, SHA-256, SHA-512 |
| `ice_show_offset` | Moves the hex viewer to a position |

- Everything except moving the view is **read-only**, and your files are never modified.
- Only the analysis results the agent asks for are sent to the agent (and its AI service). See the [Privacy Policy](https://www.ice-forensic.com/en/privacy) for details.
- Files the agent uploads must be inside the folder where you started Claude Code.
- This is an experimental Chrome feature, so it may change or stop working.

## 13. Other Tools

Found under **Tools** in the top menu.

- **Show My IP**: shows your public IP and its location (looked up with ipinfo.io only when you click).
- **LinkNote**: share a short note as a single link. The content lives inside the link (URL), so nothing is stored on a server. Don't write sensitive information.

---

If something doesn't work or you need a feature, please let me know in the [issues](https://github.com/ParkJeongKyun/ICE/issues) :)
