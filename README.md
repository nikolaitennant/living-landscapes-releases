# Living Landscapes for Mac

A new landscape each morning. The light follows the sun where you are, from the first light on a dune to the last shadows of the evening.

**[Download for Mac](https://github.com/nikolaitennant/living-landscapes-releases/releases/latest/download/Living-Landscapes.zip)** · [Try the daylight preview](https://nikolaitennant.com/projects/living-landscapes/) · [Release notes](https://github.com/nikolaitennant/living-landscapes-releases/releases) · [Support](https://nikolaitennant.com/contact/)

[![Early morning light on a ridge of sand in the Namib Desert](https://nikolaitennant.com/projects/living-landscapes/dunes/0500.webp)](https://nikolaitennant.com/projects/living-landscapes/)

*The app renders the dunes for 05:00 on 21 June in London. [Sculpted dunes](https://unsplash.com/photos/0s9oD70F-l4) by Andrew Svk, cropped and relit under the [Unsplash License](https://unsplash.com/license).*

## Install

Requires **macOS 13 or later** on Apple silicon or Intel. The Mac app is signed with Developer ID and notarised by Apple.

1. Download **Living-Landscapes.zip** from the link above. GitHub’s automatically generated “Source code” archives contain this repository’s documentation.
2. Open the ZIP, move **Living Landscapes** to Applications and launch it.
3. Select the mountains in the menu bar. Choose a scene, preview the week or adjust the motion. The **?** button opens the guide.

## Updates

The app checks for updates every six hours by default. Use **Check for updates** in the guide to check immediately or change the automatic check setting. Sparkle verifies the signed feed and the download before installation. Your preferences stay on your Mac.

If you still use version 1.0, quit it and install the latest ZIP once to enable in-app updates.

<details>
<summary>Verify a download</summary>

Download **SHA256SUMS** from the same release as **Living-Landscapes.zip**. In Terminal, change to the folder with both files and run the following command.

```sh
shasum -a 256 -c SHA256SUMS
```

The expected result is `Living-Landscapes.zip: OK`. If it fails, discard the download and get a fresh copy from the release page.

</details>

## Privacy and support

The wallpaper works independently of the optional account usage card. The card starts off. If you turn it on, it uses your local Claude Code and Codex sign-ins to request usage from the providers and caches readings on your Mac. It normally refreshes each account every five minutes. It needs Python 3, available with Apple’s Command Line Tools.

Some scenes use footage downloaded from Apple. Image and software credits ship with the app.

For help, [contact Nikolai](https://nikolaitennant.com/contact/) with the macOS version, app version and steps to reproduce the problem. Keep account details, sign-in files, tokens and sensitive screenshots out of public issues.
