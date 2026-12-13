---
title: Give your USB drive a custom icon on Linux, Windows and Mac
layout: post
comments: true
published: true
description: Add a custom icon to a USB drive in Linux Mint and Windows with autorun.inf, and learn how macOS handles volume icons.
keywords: usb, icon, linux, windows, macos, autorun.inf
---

Want your USB stick to stand out in the file manager? You can give it a custom icon that travels with the drive. On Linux Mint with Nemo and on Windows, this takes just two files in the drive's root directory.

## How it works

1. Prepare a square PNG icon, preferably with a transparent background. Give it a filename without spaces, such as `VolumeIcon.png`.
2. Copy the PNG file to the root of the USB drive.
3. Create a plain text file named `autorun.inf` in the same directory, with this content:

   ```ini
   [autorun]
   icon=VolumeIcon.png
   ```

4. Safely eject the drive, then reconnect it.

The filename in `autorun.inf` must match the image filename exactly. Both files need to be in the root of the drive, not inside a folder. After reconnecting, Linux Mint (Nemo) and Windows may show the custom icon, depending on their settings and version.

## Notes

- PNG works well on Linux. For compatibility with older Windows versions, an ICO file may work better; use its filename in the `icon=` line.
- Windows may disable AutoRun behavior for removable drives, so the icon might not appear on every Windows setup.
- This `autorun.inf` method does not set a custom icon in macOS. macOS uses an ICNS volume icon named `.VolumeIcon.icns`, or you can set an icon manually in Get Info.

## Where to find icons

For high-quality, Mac-style icons, see [macosicons.com's USB-C icon](https://macosicons.com/icon/usb-c-9RueOWsLeb). The site offers free USB and USB-C icons in PNG and ICNS formats.

You can also download a [complete example set](https://github.com/user-attachments/files/36282603/drive-icon.zip) with the files ready to copy to the root of your USB drive.

With these files in place, your USB drive gets a personal touch on systems that support and allow the `autorun.inf` icon method.
