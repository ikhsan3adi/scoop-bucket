# scoop-bucket

Scoop bucket for Ikhsan's projects. Manifests install prebuilt binaries
from each project's GitHub releases.

## Install

    scoop bucket add ikhsan3adi https://github.com/ikhsan3adi/scoop-bucket
    scoop install <app>

Currently available:

| App | Description |
| --- | ----------- |
| lyrachi | Synchronized lyrics with animated visual stages in your terminal |

Manifests pick up new releases automatically through their autoupdate
blocks, so new versions appear on `scoop update` without changes here.
