# smartHouseIoT firmware releases

Official firmware images for smartHouseIoT devices, signed by the release build.
smartHouseIoT servers download them from here automatically; there's nothing to do by hand.

- Each release is a GitHub Release tagged `<device>-v<version>` (e.g. `smartGH-v2.2.0`),
  with the image attached.
- `index.json` lists every release with its size and SHA-256. Servers check both
  before offering an update, and devices accept only images signed with the official key.
