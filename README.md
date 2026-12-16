# Firefox Add-on Self-Hosted Updates

Self-hosted Firefox WebExtension update manifest (`updates.json`) for `page-sync-helper@local.addon`.

## Manifest `update_url`

Add the following under `browser_specific_settings.gecko` in `manifest.json`:

```json
"update_url": "https://raw.githubusercontent.com/tianheil3/firefox-addon-updates/main/updates.json"
```

## Publishing a Signed Release

1. Sign the `.xpi` locally using Mozilla AMO unlisted signing (`web-ext sign --channel=unlisted`).
2. Upload the signed `.xpi` to a GitHub Release tag (for example `v1.2.1`).
3. Append an entry to `updates.json` pointing `update_link` to the Release asset URL and commit to `main`:

```json
{
  "version": "1.2.1",
  "update_link": "https://github.com/tianheil3/firefox-addon-updates/releases/download/v1.2.1/page-sync-helper-1.2.1.xpi"
}
```
