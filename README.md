![Yap](yap.png)

# Yap for Windows

Follow a live Twitch stream in your preferred language. Yap translates speech into movable captions and can translate chat, channel text and your own drafts. You decide when to send a message.

**Preview status** — The Chrome Web Store extension is awaiting release. The Windows companion requires the matching Chrome extension. Installing it alone will not enable translation.

## Requirements

- Windows 10 or 11 on an x64 PC with .NET Framework 4.8 and Chrome 116 or later
- At least 6 GB of RAM and 9 GB free for setup, plus space for models and updates
- Optional compatible NVIDIA GPU for faster translation. CPU mode can lag behind a live stream.

## Setup when the extension is available

1. Install Yap from the Chrome Web Store and download the matching Windows companion from [Releases](https://github.com/Eweyhen/Yap/releases).
2. Check the release notes and compare the SHA-256 checksum before opening the installer. A matching checksum verifies the downloaded bytes. It does not establish the publisher’s identity.
3. Open YapSetup.exe and choose **Install or repair**.
4. On a Twitch stream, open Yap and select **Check again**. Choose a model profile and keep Chrome open while the models download.
5. Choose your primary language in Settings and select **Start listening**.

Use **Stop** before repairing or removing the companion. Uninstall it under Windows Settings → Apps → Installed apps. Remove the Chrome extension separately.

## Privacy

Translation runs on your PC. Model downloads and updates contact Hugging Face. Read the [privacy policy](https://yap-privacy.pages.dev/) for details. Avoid posting private chat, account details or diagnostic logs publicly.

Yap is independent of Twitch and is not endorsed by Twitch.

