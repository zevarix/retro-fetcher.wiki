For a first run, use the [dmg-acid2 walkthrough](https://github.com/zevarix/retro-fetcher#try-a-verified-download). It uses a 32 KiB homebrew test program and gives you the exact DAT, source, and commands for both the desktop and CLI.

## Desktop workflow

1. In **Sources**, enable a provider and save its scope and priority. See the [source catalog](https://github.com/zevarix/retro-fetcher/blob/main/docs/source-catalog.md) for provider-specific setup.
2. In **Plan**, open a Logiqx DAT or FixDAT and choose **Find candidates**. For MiNERVA with BitTorrent enabled, **Find and check torrents** also checks torrent metadata for unique matches.
3. Review the selected files, unresolved rows, and estimated transfer size. Pick a workspace and choose **Start download** or **Start downloads**. **Export plan…** saves a portable copy when you want one.
4. Watch the current transfer and verification in **Activity**. Keep the same workspace if you stop and want to resume later.
5. Use the workspace's `verified/` folder to review the [Retro Distro import](https://github.com/zevarix/retro-fetcher/blob/main/docs/retro-distro-handoff.md) for the collection that produced the FixDAT.

For an approved torrent download, review which files can be shared. Choose **Download only** to opt out for that run. **Activity** has sharing controls, and **Settings → Torrent sharing** has optional upload and ratio limits. [Sharing guide](https://github.com/zevarix/retro-fetcher#share-verified-files-from-the-desktop)

If a step stalls, see [Troubleshooting](https://github.com/zevarix/retro-fetcher/wiki/Troubleshooting).