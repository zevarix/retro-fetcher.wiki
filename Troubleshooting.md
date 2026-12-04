## A DAT row is still unresolved

Check that the provider is enabled in **Sources** and that its scope matches the DAT system. In **Plan**, open the row and read its source status. A listing can be missing, a candidate can require a choice, or a check can be incomplete. Review the candidate and its evidence before starting a transfer.

## A torrent is waiting for metadata or peers

For MiNERVA, enable **BitTorrent magnet links** and use **Find and check torrents** for a batch, or **Check torrent** on an individual result. A catalog match only tells you the file is listed. Retro Fetcher needs reachable BitTorrent v1 DHT peers to retrieve metadata and transfer pieces. If a target needs approved companion files for a shared piece, review those files in **Plan** before starting. [MiNERVA guide](https://github.com/zevarix/retro-fetcher#search-minerva)

## A download stopped or failed verification

Keep the workspace. Use **Open workspace** in **Plan** to reload the approved selection and results. Check **Activity** for the error and retry eligible rows. When the app asks to restart a partial or choose a replacement source, review that change before resuming. Import only from the `verified/` folder for a DAT run. [Recovery guide](https://github.com/zevarix/retro-fetcher#recover-a-batch)

## A Linux file dialog does not open

Check that your graphical session has XDG Desktop Portal and a file chooser backend. A minimal Ubuntu desktop can use `xdg-desktop-portal-gtk`. [Desktop setup](https://github.com/zevarix/retro-fetcher#desktop)

If you still need help, share your OS, app version, the step that failed, and a short redacted error in [Q&A](https://github.com/zevarix/retro-fetcher/discussions/categories/q-a). For a reproducible bug, [file an issue](https://github.com/zevarix/retro-fetcher/issues/new/choose).