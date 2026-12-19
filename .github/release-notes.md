Unofficial build of [Potlatch 3](https://www.systemed.net/potlatch/) by Richard Fairhurst, with extra features and fixes. Installs as **Potlatch Dev**, side by side with the official Potlatch.

## Install
1. Install the **AIR runtime** for Windows or macOS from [Wipro](https://airsdk.wxlift.com/runtime). Skip this if the official Potlatch 3.1 already runs on your computer.
2. Download `{AIR_FILE}` from **Assets** below and open it.

Unfortunately AIR limitations mean that Potlatch 3 is not available for Linux.

## Changes since Potlatch 3.1 (OAuth2)
### Features
- **OAuth2 login** to OpenStreetMap (official 3.1, June 2024)
- **Mapbox API key** - stored once under Options > Imagery, enables the Mapbox Satellite background (3.1.1)
- **Thunderforest API key** - stored once, enables its three backgrounds (3.1.1)
- **Custom backgrounds are remembered** - sources added under Background > Edit... are kept after Potlatch restarts (3.2.0)

### Fixes
- Help window displays correctly with Windows display scaling above 100% (3.1.2)
- Sign-in window displays correctly with Windows display scaling above 100% (3.2.0)
- Log out also logs you out of the OpenStreetMap website, so you can sign in as a different user (3.2.0)
- Sign-in is always remembered until you log out (3.2.0)

## New in this release
- Custom background imagery sources you add under Background > Edit... are kept after Potlatch restarts
- Sign-in window displays correctly with Windows display scaling above 100%
- Log out also logs you out of the OpenStreetMap website, so you can sign in as a different user
- Help window follows display scaling changes without restarting Potlatch
- Sign-in is always remembered until you log out, so the Remember authorisation box is gone

## Verify
SHA-256 of `{AIR_FILE}`:
```
{SHA256}
```
{VIRUSTOTAL}
