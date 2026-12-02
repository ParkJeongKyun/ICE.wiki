> 📢 **Docs moved to https://docs.ice-forensic.com/** ([한국어](https://docs.ice-forensic.com/ko/) · [English](https://docs.ice-forensic.com/en/)). This wiki is no longer updated.

# 📚 ICE-Forensic Documentation

**ICE-Forensic** is a free, web-based hex viewer and digital forensic tool. No installation, no setup: open a file in your browser and start analyzing.

- 🌐 Website: https://www.ice-forensic.com
- 📘 Guides: [English](en_howToUse) · [한국어](ko_howToUse)
- 📜 Release Notes: [GitHub Releases](https://github.com/ParkJeongKyun/ICE/releases) (earlier history: [English](en_release) · [한국어](ko_release))

![ICE-Forensic](https://raw.githubusercontent.com/wiki/ParkJeongKyun/ICE/images/en/photo.png)

---

### 🔍 Core Features

* **Hex Viewer**
  Smoothly browse files of any size, select bytes, jump to offsets, search hex or text, and inspect values as integers, floats, times and more.

* **True File Type Detection**
  ICE checks the file signature (magic bytes), not the extension, to show the real format and catch faked extensions.

* **Image Metadata**
  EXIF tags with their exact offsets, GPS location on a map, thumbnails and PNG text chunks (including AI image prompts).

* **Windows Executables (PE)**
  Headers, sections, imports/exports, digital signatures, version info, entropy and import hash.

* **Disk Image Explorer**
  Browse partitions, folders and deleted files inside dd/E01 disk images (FAT, NTFS) and open any file in them for analysis, like FTK Imager.

* **Hashes & Converters**
  MD5, SHA-1, SHA-256, SHA-512, plus Base64/Hex conversion.

* **AI Agent Tools (Experimental)**
  Let AI agents such as Claude Code analyze the files you opened in ICE via WebMCP.

* **⚡ 100% Client-Side Processing**
  All analysis runs locally in your browser. **Your files are never uploaded** to any server.

---

### 🚀 Quick Start

1. **Open**: Drag and drop a file onto https://www.ice-forensic.com, or click **Open**.
2. **Analyze**: ICE detects the file type and shows the analysis results right away.
3. **Investigate**: Use search, the data inspector and offset jumps to dig into the bytes.

For details, see the [How to Use](en_howToUse) guide.
