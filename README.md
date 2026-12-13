# Carillon startup chime for Sonoma and Sequoia

> **Original work and credits**
>
> **Apple** provides the macOS `afplay` and `launchd` tools used here. The archived audio and launch configuration have no confirmed individual author in the release notes. The separate [Carillon executable](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound) is the work of **Nicoswd**.

[![guide · Sonoma & Sequoia](https://img.shields.io/badge/guide-Sonoma%20%26%20Sequoia-166b72?style=flat)](https://github.com/kaoskinkae/carillon-Sequoia-/releases) [![GitHub release downloads](https://img.shields.io/github/downloads/kaoskinkae/carillon-Sequoia-/total?label=downloads&color=385878)](https://github.com/kaoskinkae/carillon-Sequoia-/releases)

This version plays an AIFF sound when macOS loads a system daemon. Playback depends on the audio device being available at that point in startup.

## Check the downloaded files

Open [Carrilon.chime.zip (1.0)](https://github.com/kaoskinkae/carillon-Sequoia-/releases/tag/1.0) and extract `Chime.aiff` and `com.hackintosh.sound.plist`. For the Nicoswd executable, use the [other Carillon guide](https://github.com/kaoskinkae/Hackintosh-Chime-Boot-Sound).

From the extracted folder, inspect the daemon and preview the sound at a comfortable volume.

```bash
plutil -p com.hackintosh.sound.plist
/usr/bin/afplay ./Chime.aiff
```

The version 1.0 plist passes `/usr/local/bin/Chime.aiff` to `/usr/bin/afplay`. If you change the location, update the matching argument in your copy of the plist.

## Install

Review the files before installing a system daemon. Check both destinations first and preserve any existing files. Run these commands from the extracted folder for a new installation.

```bash
sudo mkdir -p /usr/local/bin
sudo install -o root -g wheel -m 644 Chime.aiff /usr/local/bin/Chime.aiff
sudo install -o root -g wheel -m 644 com.hackintosh.sound.plist /Library/LaunchDaemons/com.hackintosh.sound.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.hackintosh.sound.plist
```

## Verify and troubleshoot

Restart and listen for the chime. If it is silent, test the installed audio file and inspect the service.

```bash
/usr/bin/afplay /usr/local/bin/Chime.aiff
sudo launchctl print system/com.hackintosh.sound
```

If manual playback works, check when the output device becomes available. The plist uses `RunAtLoad` and retries unsuccessful exits. Its two-second throttle limits relaunch frequency.

## Uninstall

Run `sudo launchctl bootout system /Library/LaunchDaemons/com.hackintosh.sound.plist`. Remove only the two files installed above and restore any previous copies.

[Verify the ZIP checksum](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md#carillon-sequoia-) · [Creator directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md)

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
