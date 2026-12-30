# X Battery Gauge changelog

## 1.0.0.0 — December 29, 2026

Initial Microsoft Store release for Windows 11 (x64).

### Added
- Color-coded notification-area battery gauge for the selected supported Xbox-compatible wireless controller.
- Resizable dashboard with a separate battery dial for each connected wireless controller and custom controller nicknames.
- Automatic device refresh from 2 to 60 seconds, plus manual refresh.
- Automatic dashboard layout for connected controllers, saved preferences, and built-in pairing and troubleshooting instructions.

### Compatibility and battery reporting
- Tested with Microsoft Xbox Nano and standard Xbox wireless controllers connected through Bluetooth on Windows 11.
- Reports battery data supplied by Windows or the controller; unsupported readings show **Unavailable** rather than a guessed percentage.
- USB-only connections are not listed. A controller that remains connected wirelessly while charging can continue to report its battery status.

[Microsoft Store listing](https://apps.microsoft.com/detail/9NZW71TMSX4M?cid=github_xbg_showcase)
