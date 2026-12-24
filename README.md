# Snowdesk for Mac

<img src="images/snowdesk-icon.png" alt="Snowdesk app icon" width="96">

Snowdesk makes snow fall between your windows and pile up on their title bars.

[Download Snowdesk Beta 3](https://github.com/minorbug/Snowdesk-downloads/releases/tag/v0.1.0-beta.3)

Snowdesk lives in the menu bar. Open the snowflake menu to set the wind, snowfall, and pile height.

<img src="images/preferences-light.png" alt="Snowdesk controls in light mode" width="320"> <img src="images/preferences-dark.png" alt="Snowdesk controls in dark mode" width="320">

Requires a Metal-capable Mac running macOS 15 or later. The download supports
Apple silicon and Intel Macs.

1. Open the disk image and drag Snowdesk to Applications.
2. Open Snowdesk from Applications. Look for the snowflake in the menu bar.
3. Use the snowflake menu to change the weather, pause snowfall or quit.

This beta is ad hoc signed. If macOS says it cannot verify the developer,
confirm you downloaded the disk image from this release and verify its
checksum. Then follow [Apple’s first-open instructions](https://support.apple.com/en-us/102445).
Stop if macOS reports damage or malware.

To verify the download, save the DMG and its matching `.sha256` file to the
same folder. Open Terminal in that folder and run:

```sh
shasum -a 256 -c Snowdesk-0.1.0-beta.3-universal.dmg.sha256
```
