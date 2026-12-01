# Carillon — Hackintosh Boot Chime for macOS Sonoma & Sequoia

![Captura de pantalla 2025-04-05 a las 10 52 17](https://github.com/user-attachments/assets/f96706be-0192-4985-8920-08d1dda7a5e7

**Carillon** is an open-source utility for Hackintosh systems that restores the classic Mac startup chime using a native `launchd` daemon for early playback before the login screen. Compatible with macOS 14 Sonoma, 15 Sequoia, and earlier versions via USB audio, `AppleALC`, or `AppleHDA.kext`. *(Not for genuine Macs).*

## Quick Setup

1. **Copy Files:** 
   * Place `com.hackintosh.sound.plist` in `/Library/LaunchDaemons/`
   * Place `Chime.aiff` in `/Library/Sounds/` *(create the folder if missing)*
2. **Apply Permissions & Load Daemon via Terminal:**
   ```bash
   sudo chown root:wheel /Library/LaunchDaemons/com.hackintosh.sound.plist
   sudo chmod 644 /Library/LaunchDaemons/com.hackintosh.sound.plist
   sudo chown root:wheel /Library/Sounds/Chime.aiff
   sudo chmod 644 /Library/Sounds/Chime.aiff
   sudo launchctl bootstrap system /Library/LaunchDaemons/com.hackintosh.sound.plist
   ```
3. **Uninstall:** Run `sudo launchctl bootout system /Library/LaunchDaemons/com.hackintosh.sound.plist` followed by removing the plist and audio files.

*For custom audio files, replace `Chime.aiff` maintaining the same filename and permissions. Report issues on the [GitHub repository](https://github.com).*

