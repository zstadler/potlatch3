Unofficial build of [Potlatch 3](https://www.systemed.net/potlatch/) by Richard Fairhurst, with extra features and fixes. Installs as **Potlatch Dev**, side by side with the official Potlatch.

## Install
1. Install the **AIR runtime** for Windows or macOS from [Wipro](https://airsdk.wxlift.com/runtime). Skip this if the official Potlatch 3.1 already runs on your computer.
2. Download and install the [Cross-platform AIR file](https://github.com/zstadler/potlatch3/releases/download/{TAG}/{AIR_FILE}).

Unfortunately AIR limitations mean that Potlatch 3 is not available for Linux.

## Changes from the official Potlatch 3.1
### Features
- **Mapbox API key** - stored once under Options > Imagery, enables the Mapbox Satellite background (3.1.1)
- **Thunderforest API key** - stored once, enables its three backgrounds (3.1.1)
- **Custom backgrounds are remembered** - sources added under Background > Edit... are kept after Potlatch restarts (3.2.0)

### Fixes
- Help window displays correctly with Windows display scaling above 100% (3.1.2)
- Help and sign-in windows follow Windows display scaling, including changes while Potlatch runs (3.2.0)
- Log out does not work: Potlatch signs you back in without asking, even after a restart (3.2.0)

## Verify
SHA-256 of `{AIR_FILE}`:
```
{SHA256}
```
{VIRUSTOTAL}
