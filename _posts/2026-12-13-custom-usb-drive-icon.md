---
title: Give your USB drive a custom icon on Linux, Windows and Mac
layout: post
comments: true
published: true
description: Add a custom icon to a USB drive on Linux and Windows with autorun.inf, and on macOS with an ICNS volume icon.
keywords: usb, icon, linux, windows, macos, autorun.inf
---

Want your USB stick to stand out in the file manager? You can give it a custom icon that travels with the drive. The setup is simple and only takes a few minutes.

## Linux and Windows

1. Copy a square PNG icon to the root of the drive and name it `VolumeIcon.png`.
2. Create a plain text file named `autorun.inf` in the same location:

   ```ini
   [autorun]
   icon=VolumeIcon.png
   ```

3. Safely eject the drive and reconnect it.

The filenames must match exactly. Windows may not show the icon if AutoRun is disabled. For older Windows versions, an ICO icon may be more compatible; name it `VolumeIcon.ico` and set `icon=VolumeIcon.ico`

## macOS

Use an ICNS icon named `.VolumeIcon.icns` and copy it to the root of the drive. Eject and reconnect the drive to see the icon.

## Icons

Find free USB icons in PNG and ICNS formats at [macosicons.com](https://macosicons.com/icon/usb-c-9RueOWsLeb), or download the [complete example set](https://github.com/user-attachments/files/36282603/drive-icon.zip).
