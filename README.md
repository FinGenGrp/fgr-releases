# FGR releases

Ready-built downloads of the **FGR Plugin** for SimHub, with the **FGR Tower** and **FGR Center Card** overlays and
**Michael**, the FGR strategy engineer (alpha).

FGR is a hobby project by Final Genesis Racing for iRacing streams and races: broadcast-style overlays (a timing
tower and a center card for driver, fastest-lap and battle cards) that run in SimHub and show in OBS, plus a voice
strategy engineer who calls pit windows, fuel and cautions.

> [!WARNING]
> **Work in progress, not a professional product.** FGR is a hobby project that is still changing. It is not made,
> tested or supported by SimHub, iRacing or any other company, and things may break between versions.
>
> **Built with AI.** Much of FGR's code, overlays and installer was written with Claude, Anthropic's AI assistant,
> and reviewed by a hobbyist, not a professional developer.
>
> **Use at your own risk.** By downloading or installing FGR you take full responsibility for its use. The installer
> changes files in your SimHub folder, so keep your own backups. Don't rely on Michael's strategy calls in a race
> that matters: listen to them, but make your own decisions. FGR is provided "as is", without warranty of any kind
> (see `LICENSE.txt`).

## Install

1. Download `FGR-<version>.zip` from the newest release under [Releases](../../releases).
2. Unzip it anywhere and run **Install FGR.bat**.

## Update

You only need to install by hand once (version 2.0.0 or later). After that, open SimHub, go to **FGR Plugin >
General > Updates** and press **Update now** when a new version is shown. SimHub closes, FGR updates, and SimHub
starts again. Your settings are kept.

Each release has a `.sha256` file. The plugin uses it to check that the download isn't damaged.

FGR is MIT-licensed; see `LICENSE.txt` and `THIRD-PARTY NOTICES.txt` inside the zip.
