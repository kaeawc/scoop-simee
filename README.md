# scoop-simee

Scoop bucket for [simee](https://github.com/kaeawc/simee). On Windows, simee runs Android devices
only; iOS simulators need macOS.

## Install

```powershell
scoop bucket add simee https://github.com/kaeawc/scoop-simee
scoop install simee
```

`bucket/simee.json` follows simee's GitHub releases: `.github/workflows/update-simee.yml` checks for
a new release every hour and rewrites the manifest from the release's Windows zip and its `.sha256`.
Scoop's own `checkver`/`autoupdate` fields work too (`checkver.ps1 -Update`).

This is a manifest mirror only: please file issues against
[`kaeawc/simee`](https://github.com/kaeawc/simee/issues).
