# LankaDroid Explorer Specification

## Project Overview
A high-performance Android Device Explorer designed with a modern Material Expressive (Material 3) aesthetic. Target environments include professional settings like Sri Lankan financial institutions, requiring a clean, secure, and efficient interface.

## Tech Stack
- **Framework**: Electron + React + Vite
- **Language**: TypeScript
- **Styling**: Tailwind CSS + Framer Motion (for expressive animations)
- **Logic**: ADB (Android Debug Bridge) via `adb-kit`
- **Build Tool**: Vite

## Key Features
1. **Device Management**
   - Auto-detection of connected devices.
   - Device status (Battery, Storage, System Info).
2. **File Explorer**
   - High-speed file browsing and searching.
   - File operations: Copy, Move, Delete, Rename (between device and Mac).
3. **App Manager**
   - View installed user/system apps.
   - Install/Uninstall APKs.
   - Pull APKs from device.
4. **Media Gallery**
   - Thumbnail previews for images and videos.
   - High-speed preview generation.
5. **Screen Mirroring (MirrorStream)**
   - Low-latency screen streaming using `scrcpy` (if available) or frame-buffer capture.
6. **Security & Performance**
   - Optimized for large file systems.
   - Secure IPC communication between Electron and React.

## UI/UX Design (Material Expressive)
- **Dynamic Color**: Material You inspired color palettes.
- **Glassmorphism**: Subtle glass effects on sidebar and overlays.
- **Micro-animations**: Smooth transitions between folders and views.
- **Responsive Layout**: Designed for secondary monitors or main desktop use.

## ADB Environment
- Check if `adb` is installed.
- Provide guided setup or automatic installation if missing (via Homebrew or manual binary download).
