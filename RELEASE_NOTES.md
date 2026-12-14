# Release Notes

## v4.0.7 — NO MESSENGER

**Application:** AIO Sales System  
**Package type:** Compiled Windows desktop distribution  
**Status:** Awaiting security review before public binary publication

### Features listed in the supplied package metadata

- Messenger/webview functionality omitted.
- Stable inventory deduction.
- Permanent one-time licensing.
- Persistent per-item packaging costs.
- Persistent per-item labor costs.
- Persistent per-item other direct costs.

### Package inspection

The supplied `dist.zip` contains 75 entries, including the Windows executable, Electron/Chromium runtime resources, locale resources, and `resources/app.asar` with the packaged application.

### Publication notes

The compiled files are not attached to this repository yet. The ZIP is approximately 116.3 MiB, and the executable is approximately 193.3 MiB, so the distribution cannot be committed as ordinary Git files under GitHub's 100 MiB per-file limit. A GitHub Release asset or other large-file hosting approach is required.

The packaged build includes embedded licensing-signing material. The licensing implementation must be reviewed and remediated before the binary is made publicly downloadable.
