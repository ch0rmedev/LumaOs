# LumaOS

A lightweight, macOS-inspired Linux desktop distribution based on Debian 13 (Trixie).

## Features

- Debian 13 Trixie, 64-bit Intel/AMD target
- XFCE desktop with Arc Dark theme, Papirus icons and Inter fonts
- Plank dock and original LumaOS wallpaper
- Firefox ESR
- Flatpak with the Flathub system remote configured
- Calamares installer launcher in the live desktop
- Hybrid ISO intended for USB boot and VirtualBox testing

## Build

1. Open the **Actions** tab in this repository.
2. Select **Build LumaOS**.
3. Select **Run workflow** and confirm.
4. Open the completed run.
5. Download **LumaOS-Live-Installer-amd64** from Artifacts.

The artifact includes the ISO, SHA-256 checksum and build log.

## USB

Write the ISO to a USB drive with Balena Etcher or Rufus (DD mode). This erases the selected USB drive. Back up its contents first.

## Important installer status

The build includes Calamares and a desktop launcher, but a production-ready installer also needs a tested Calamares configuration and partitioning modules. Treat this initial ISO as an integration build and test it in VirtualBox before installing to real hardware. Do not proceed with disk changes until you have verified the installer screens and backed up important data.

## Scope

LumaOS is an independent Linux distribution with a macOS-inspired interface. It is not macOS and does not contain Apple's proprietary software or assets.
