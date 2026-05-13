# lo_telegram-version

Public mirror of the `version.txt` and `patchnote.txt` files for the
[lo_telegram](https://dvrscripts.tebex.io/) resource. The script polls this
repo at server boot (`config.versionCheck`) to tell operators when a newer
version is available and to print the patch notes from `patchnote.txt`.

This repo **does not contain the script source code**. The source ships
through Tebex / Cfx granted assets.

## Maintainer workflow

On every release:

1. Bump `version` in `lo_telegram/fxmanifest.lua` and `version.txt` (locally).
2. Update `patchnote.txt` with the new release notes (inside the
   `<patchnote>...</patchnote>` block).
3. Copy `version.txt` and `patchnote.txt` from the script to this repo and push.
