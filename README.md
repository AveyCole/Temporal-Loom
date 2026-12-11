# Temporal Loom

[Support on Ko-fi](https://ko-fi.com/aveycole) | [Buy Me a Coffee](https://buymeacoffee.com/aveycole)

Temporal Loom is a live visual instrument for Windows, macOS, and Android. Search for photos and video clips, build a deck from local media or custom type, and drive morphs with a microphone, an audio file, or a video's soundtrack.

[Download page](https://aveycole.github.io/Temporal-Loom/) · [Release 1.26](https://github.com/AveyCole/Temporal-Loom/releases/tag/v1.26) · [User manual](https://github.com/AveyCole/Temporal-Loom/releases/download/v1.26/Temporal-Loom-1.26-User-Manual.pdf)

## Install

- **Windows 10 or 11, 64-bit**. Extract the release ZIP and open `Temporal Loom.exe`. Keep the companion files alongside the executable. Install Microsoft's WebView2 Evergreen Runtime if Windows prompts for it.
- **Android 8 or later**. Open the release APK and follow the installation prompt.

## macOS

Apple Silicon Mac builds and platform notes are linked from the [download page](https://aveycole.github.io/Temporal-Loom/#downloads). Build with `bash macos/build.sh` using Node.js 22 or later with Xcode Command Line Tools and `pkg-config`. See [macos/README.md](macos/README.md) for the feature comparison and verification details.

## Use

- In Studio, choose Photos, Videos, or Both under **Media to find**. Turn on **Abstract search** to try related phrases when the first search runs short.
- Use **Internet Archive videos · any date** for clips outside the archive date window, or try Wikimedia Commons, PeerTube, and NASA.
- In Viewfinder, pair a Radio Aporee field recording with media from its tagged area.
- Use **Type** to make fragments from your own words. **Use audio** on a video card selects its soundtrack, and **Restore previous audio** switches back.
- On Windows, **Detach display** sends the visuals to another window. Use **Fullscreen display** for a clean second-monitor output.
- Click a video card to play it on the canvas and set **Video start** to Resume, Beginning, or Random point. Open **Tempo sync** below the canvas to time fragment swaps to a beat division.
- Choose **Camera** under **Gather from** to add a still, live video, or a short recording directly to the deck.

## Build from source

Use PowerShell 7 and Node.js on Windows. Run `node port.mjs` from the repo root to regenerate the shared WebView page.

- **Windows**. Install the .NET Framework 4.7.2 Developer Pack, then run `pwsh -File windows/build.ps1`. The script fetches the WebView2 SDK, HtmlAgilityPack, and the FFmpeg distribution. The ZIP lands in `windows/dist/`.
- **Android**. Install a JDK, Android SDK Platform 35, and Android SDK Build Tools 35.0.0. Set `JAVA_HOME` and `ANDROID_HOME`, then run `pwsh -File build.ps1`. This produces `Temporal-Loom.apk` signed with a local key. An update to an existing Android install must use the same signing key as that install.

The built-in English thesaurus ships with the apps. To regenerate it, run `python tools/build-thesaurus.py <path-to-WordNet-3.0.tar.gz>` with the original Princeton distribution.

## Third-party components

The Windows ZIP includes component notices in its `Legal` folder and an FFmpeg build and source reference. The Android package includes the jsoup, WordNet, and font notices in its assets. Media search results retain links to their original providers and file pages.

- [Princeton WordNet 3.0](https://wordnet.princeton.edu/) supplies the vocabulary for Abstract search.
- [Gyan FFmpeg Windows builds](https://www.gyan.dev/ffmpeg/builds/) are used for Windows MP4 export. [FFmpeg source for the bundled build](https://github.com/FFmpeg/FFmpeg/commit/946fcce07b).

## Support
<p align="center">
  <img src="assets/cheddar-butt.jpg" width="260" alt="Gray and white cat yawning among dry oak leaves"><br>
  <em>Cheddar Butt</em>
</p>
<p align="center">
  <a href="https://ko-fi.com/aveycole">Support on Ko-fi</a> | <a href="https://buymeacoffee.com/aveycole">Buy Me a Coffee</a>
</p>
