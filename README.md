# KaiCam

KaiCam turns an iPhone into a handheld camera for Blender: move the phone and
Blender's scene camera moves with it, while the phone shows the camera's live view.

This repository holds the releases of the KaiCam add-on for Blender.

## Install

You need Blender 5.1 or newer on a Mac with Apple silicon (macOS 14 or newer), and the
KaiCam app on an iPhone on the same network.

1. In Blender, open Edit > Preferences. Under System > Network, tick Allow Online
   Access if it is off.
2. In Get Extensions, open Repositories, click +, and choose Add Remote Repository.
3. Enter this address, and tick Check for Updates on Startup:

   ```
   https://github.com/kaitoi-labs/kaicam/releases/latest/download/index.json
   ```

4. Find KaiCam in Get Extensions and install it.

Blender then offers each new release as an update.

## Licences

The add-on is under the GNU General Public License, version 3 or later. It is written
in Python, so its source code is the package itself. It bundles PyAV and the libraries
PyAV carries; `THIRD_PARTY_NOTICES.md` in the package lists each one with its licence.
Every release carries the exact source code of every bundled component, with a
`SHA256SUMS` file. This repository holds releases only: GitHub's "Source code"
downloads on each release hold this README, not the add-on.

KaiCam is made by [Kaitoi Labs](https://kaitoi.io).
