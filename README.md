# Resonance releases

> **EXPERIMENTAL:** Resonance is an early, experimental project. Expect bugs and breaking changes between versions, and use it at your own risk.

Public downloads for the Resonance Jellyfin plugin. The source lives in a
private repo; this one holds only the plugin zips (under Releases) and the
catalog manifest that Jellyfin reads.

## Install the plugin in Jellyfin

1. Go to **Dashboard › Plugins › Repositories** (on some versions:
   **Dashboard › Plugins › Catalog**, then the gear icon) and add:
   - Name: `Resonance`
   - URL: `https://raw.githubusercontent.com/Heff2010/resonance-releases/main/manifest.json`
2. Open the **Catalog**, find **Resonance**, click **Install**, and restart
   Jellyfin.

Updates appear in the catalog automatically. `manifest.json` is updated by
the release job; don't edit it by hand unless you're fixing a release.
