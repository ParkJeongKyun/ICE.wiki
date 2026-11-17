## 🚀 Upcoming Features

Here are the features currently in preparation to provide a better analysis environment.

We will update them as quickly and stably as possible :)

- **Analysis Session Management**
  - Save/Export/Import analysis results
- **Custom User Settings**
  - Detailed workspace configuration for individual users
- **Advanced Search Capabilities**
  - Improved search logic for faster and more precise data exploration
- **Expanded Analysis Formats**
  - Support for more file types such as ELF and APK, following images and executables (PE)
- **Data Editor**
  - Direct editing and modification of Hex data and metadata
- **Authentication & Extension Tools**
  - Implementation of a user authentication system and additional tools for in-depth analysis

## 📢 Release Notes

Here is the update history of how we got to where we are today.

## 🌟 2026

### ✨ v2026.11.18
- **Connect an AI Agent (Experimental)**
    - AI agents such as Claude Code can now analyze the files you opened in ICE. ([WebMCP](https://developer.chrome.com/docs/ai/webmcp))
    - Supports listing files, hex view, search, EXIF/PNG/PE results, string extraction, hashes and moving the hex viewer.
    - Everything except moving the view is read-only, and only the results the agent asks for are shared.
    - See the [How to Use](en_howToUse#12-connect-an-ai-agent-experimental) guide to connect.
- Fixed memory piling up after repeated searches in large files. (About 1.3 GB → 0.4 GB for a 1 GB file)
- The logo now freezes when you hover over it and shatters when you click it :)
- Redesigned the developer profile page.
- Removed the gray box that appeared when tapping the logo on mobile.
- Added the data shared when you connect an AI agent to the Privacy Policy.
- Added a security policy explaining how to report vulnerabilities.

[issues19](https://github.com/ParkJeongKyun/ICE/issues/19)
[issues20](https://github.com/ParkJeongKyun/ICE/issues/20)

### ✨ v2026.11.16
- Updated libraries to their latest versions.
- Cleaned up site addresses and the sitemap so the site shows up better in search engines.

### ✨ v2026.11.04
- **Added Windows executable (PE) analysis**
    - View the headers, sections, imports/exports, digital signatures, version info and more of Windows executables (EXE, DLL, SYS).
    - Turn on PE analysis in Settings to use it.
- Split the analysis engine by feature.
    - Only the engines you need are downloaded and kept in your browser.
    - In Settings, you can turn each engine on or off, or delete a saved engine and download it again.
- Renamed the repository from ICE-frontend to [ICE](https://github.com/ParkJeongKyun/ICE).

[issues18](https://github.com/ParkJeongKyun/ICE/issues/18)

### ✨ v2026.06.01
- Significantly improved the hex viewer's core logic to ensure seamless and smooth scrolling, even for large files.
- Added user-customizable UI settings.
    - You can now configure the bytes per row, offset base, and date format to your preference.
- Added options to toggle notifications and analysis features on or off.
    - This allows you to use the application in a lightweight, "pure hex viewer" mode.
    - Added an option to disable location data transmission.
- Added settings to hide or disable unnecessary panels from the screen.
- Improved the system to detect and flag instances where location metadata (GPS) has been intentionally deleted or wiped.
- All your configured settings are securely saved and will persist even after restarting your browser!
- Redesigned the Privacy Policy layout for better visibility and a more user-friendly reading experience.
    - Added clear instructions on how to disable location data transmission.
- The application now automatically adapts to your device's system theme settings (supporting both Light and Dark modes), replacing the previous dark-mode-only default.

[issues13](https://github.com/ParkJeongKyun/ICE/issues/13)
[issues14](https://github.com/ParkJeongKyun/ICE/issues/14)
[issues15](https://github.com/ParkJeongKyun/ICE/issues/15)
[issues16](https://github.com/ParkJeongKyun/ICE/issues/16)
[issues17](https://github.com/ParkJeongKyun/ICE/issues/17)

### ✨ v2026.03.29

- **Improved selection area functionality**
- Updated Markdown documentation content
- UI/UX improvements

### ✨ v2026.03.18

- **Published interview with Forensic Focus**
  - I was deeply honored to have this wonderful interview opportunity :)
- **Added Data Converter (Beta)**: Supports Base64, Hex

### ✨ v2026.03.03

- **Added GitHub Sponsors**
  - Your support will be greatly appreciated and used for coffee and site operations!
- Updated Privacy Policy

### ✨ v2026.03.01

- **Go WASM improvements** and UI/UX updates
- Updated Privacy Policy

### ✨ v2026.02.15

- **Added PNG IHDR and Text chunk parsing** functionality
- Increased thumbnail resolution
- Updated Privacy Policy

### ✨ v2026.02.13

- **Added drag-and-drop file** support
- **Added Hash calculation** feature
- Speed and UI/UX improvements (Refactored Go and frontend code)
- Bug fixes

### ✨ v2026.02.01

- **Migrated to Next.js**
- UI/UX improvements and bug fixes

### ✨ v2026.01.23

- **Changed Go EXIF library** and improved analysis features
- Added English language support
- UI/UX improvements

### ✨ v2026.01.12

- **Changed Map API** (KakaoMap → Leaflet/OpenStreetMap)
  - Supported worldwide location info
- Improved search and offset jump functionality
- UI/UX improvements

### ✨ v2026.01.04

- **Added Data Inspector** feature
- UI/UX improvements
- **Added Notification** feature

## 🌟 2025

### ✨ v2025.12.30

- Improved search speed
- UI/UX improvements
- Bug fixes

### ✨ v2025.11.20

- **Optimized Hex Viewer for large files** (Removed file size limits)
- Improved file loading speed and added encoding options
- Internal library updates and optimizations
- **Added LinkNote** page
- UI/UX improvements

### ✨ v2025.06.30

- Changed design theme

### ✨ v2025.06.22

- Switched from virtualized list to **Canvas-based rendering** (Massive improvement in rendering speed)
- Optimized UI/UX for mobile environments

### ✨ v2025.06.15

- Fixed Hex Viewer selection area bug
- Optimized WebAssembly performance
- Applied 1GB read limit for files exceeding 1GB
- Added copy functionality and text encoding options to Hex Viewer

## 🌟 2024

### ✨ v2024.06.19

- Replaced virtualized list library

### ✨ v2024.06.14

- Applied additional mobile UI and improved scrollbar design
- Changed and optimized list virtualization library

### ✨ v2024.06.05

- **Added Home (Main) screen**
- Updated Markdown documentation content

### ✨ v2024.06.02

- Added Hex Viewer search types (ASCII/Hex)
- Displayed selected cell information at the bottom left
- **Added About page**

### ✨ v2024.05.29

- Improved Hex Viewer design
- Added offset search and cell selection functionality

### ✨ v2024.05.27

- Added layout adjustment functionality and improved Markdown viewer

### ✨ v2024.05.24

- 3rd Site Design Renewal (Changed entire design to Web App style)
- **First release of the Hex Viewer feature**

## 🌟 2023

### ✨ v2023.07.10

- Integrated Google Analytics
- 2nd Site Design Renewal
- **Changed WebAssembly Language (C++ → Go)**
- Removed EXIF modification feature to prevent bugs

### ✨ v2023.02.27

- **Introduced TypeScript** and completely upgraded frontend resources

### ✨ v2023.01.30

- 1st Site Design Renewal

## 🌟 2022

### ✨ v2022.12.24

- Replaced Backend API server with WebAssembly (C++ based), transitioning to a **Serverless architecture**

### ✨ v2022.11.15

- Shut down Backend API servers (Python, Nginx, GCP)

### ✨ v2022.08.01

- Changed backend framework (Flask → FastAPI)

### ✨ v2022.07.07

- Added EXIF modification feature
- Integrated KakaoMap API

### 🌱 v2022.06.23 - Site First Release

- **First deployment of ice-forensic.com**

> This is my 3rd personal web project, which I conceptualized and released right after being discharged from the military.
> Check out the detailed story [here](https://www.forensicfocus.com/interviews/jeongkyun-park-information-security-student-and-independent-developer-korea-cyber-university/) :)
