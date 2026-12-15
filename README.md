# Living Landscapes for Mac

A new landscape each morning, lit by the sun where you live. **6.1 is the free Mac download.** [Try the 7.0 preview in your browser](https://nikolaitennant.com/projects/living-landscapes/) while the next version is in private testing.

**[Download for Mac](https://github.com/nikolaitennant/living-landscapes-releases/releases/latest/download/Living-Landscapes.zip)** · [Latest release and checksums](https://github.com/nikolaitennant/living-landscapes-releases/releases/latest) · [Support](https://nikolaitennant.com/contact/)

**Free** · macOS 13 or later · Apple silicon and Intel · No account required

This is the public download and documentation repository. The application source stays private. The [website](https://nikolaitennant.com/projects/living-landscapes/) links to the same Developer ID–signed, Apple-notarised Mac app.

[![Early morning light on a ridge of sand in the Namib Desert](https://nikolaitennant.com/projects/living-landscapes/dunes/0500.webp)](https://nikolaitennant.com/projects/living-landscapes/)

*The app renders the dunes for 05:00 on 21 June in London. [Sculpted dunes](https://unsplash.com/photos/0s9oD70F-l4) by Andrew Svk, cropped and relit under the [Unsplash License](https://unsplash.com/license).*

## Preview Living Landscapes 7.0

[Drag the clock across Lake Tahoe](https://nikolaitennant.com/projects/living-landscapes/) to see how a Mac can estimate depth from a single imported photograph. Switch to the Namib dunes at night, then watch [a sample logo cast a shadow across the grass](https://nikolaitennant.com/projects/living-landscapes/#motion) in Thursday’s clip.

In the private Mac build you can import a photo or film, edit a silent loop, add weather and choose a different scene for each display. Compare [three styles of the Claude Code and Codex widget](https://nikolaitennant.com/projects/living-landscapes/#usage) using example accounts.

[Try moving a setup to another Mac](https://nikolaitennant.com/projects/living-landscapes/#sync). The browser demo lets you take a photo, leave a logo behind or bring both. The private 7.0 pilot uses an optional personal library for favourites, sky, motion and the artwork you choose. Sync starts off. The free 6.1 download keeps your setup on the Mac.

## Available in 6.1

Choose from 117 scenes and keep one in place or let the landscape change each morning. Preview the week, watch shadows travel across the dunes and adjust how much the water and grass move. [See the light and motion demos](https://nikolaitennant.com/projects/living-landscapes/#motion).

If you use Claude Code or Codex, an optional card shows how much of each allowance is left and when it resets.

[Release history](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Free-use licence](LICENSE)

## Install

1. Choose **Download for Mac** above, or open [Releases](https://github.com/nikolaitennant/living-landscapes-releases/releases/latest) and select **Living-Landscapes.zip** under **Assets**. GitHub’s “Source code” archives contain only this repository’s documentation.
2. Open the ZIP, move **Living Landscapes** to Applications and launch it.
3. Select the mountains in the menu bar. Choose a scene, preview the week or adjust the motion. The **?** button opens the guide.

## Updates

Starting with 6.1, the app checks for updates at launch, after your Mac wakes and every 30 minutes while running. Open **?** in the control panel to change this setting or choose **Check for updates**. Sparkle verifies the signed feed and the download. You decide when to install.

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

New accounts keep their conversations and memory separate by default. To continue one task, open **Account usage → Hand off a chat…** and review an export or excerpt before pasting it into a new chat. The clipboard and receiving chat can retain that text.

To resume original conversations in the same tool, choose **Share history & memory** when adding a trusted account. Both accounts can read and change past and future conversations on that Mac. Codex also shares local data such as jobs and logs. Each account keeps its own sign-in.

Some scenes use footage downloaded from Apple. Image and software credits ship with the app.

Read the [privacy policy](https://nikolaitennant.com/projects/living-landscapes/privacy/) for details of local storage and optional sync. For help, [contact Nikolai](https://nikolaitennant.com/contact/) with the macOS version, app version and steps to reproduce the problem. Keep account details, sign-in files, tokens and sensitive screenshots out of public issues.

## Licence and credits

Nikolai Tennant develops Living Landscapes. The [licence](LICENSE) allows free personal and internal work use of the app. Share the download link so others get the signed release. Third-party software and artwork retain their own terms.
