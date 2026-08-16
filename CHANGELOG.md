# Changelog

## 1.0.1

### Fixed

- Device-derived Home Assistant sensors now update only once for each Level Sense Pro transmission instead of being updated again when the Level Sense Pro servers respond.

### Added

- Added a Last Server Response sensor.
- Server response latency, result, and firmware update availability are documented and exposed as Level Sense Pro server-response information.
- Firmware update availability is informational only; firmware updates must be performed through the regular Level Sense Company channels, not through Home Assistant.

## 1.0.0

### Added

- First stable release.
- Transparent local observation while preserving Level Sense cloud functionality.
- Native Home Assistant sensors and binary sensors.
- Automatic upstream DNS resolution that avoids local rewrite loops.
- Optional raw telemetry entities.
- Diagnostics and runtime state persistence.
- Specific definitions/details regarding every sensor to README.

### Fixed

- Corrected GitHub documentation, issue tracker, and code owner links.

## 0.4.0

Initial public preview candidate.

### Added

-   Transparent Level Sense Pro HTTP observer proxy.
-   Home Assistant config flow.
-   Home Assistant options flow.
-   Native Home Assistant device registration.
-   Native sensor entities.
-   Native binary sensor entities.
-   Optional raw telemetry sensors.
-   Downloadable diagnostics.
-   Runtime state persistence.
-   Automatic upstream cloud DNS resolution.
-   Fallback DNS handling to avoid local DNS rewrite loops.
-   Cloud response parsing.
-   Chunked HTTP response support.
-   Integration branding support through the `brand` directory.

### Notes

-   The integration preserves vendor cloud functionality.
-   The Level Sense website and cloud alerts should continue to work.
-   This release targets HTTP traffic to `cloud.level-sense.com` on port
    80.

### Changed

-   Automatic upstream DNS resolution now avoids local DNS rewrite
    loops.
-   Improved HTTP response handling for chunked responses.
-   Added integration branding assets.
