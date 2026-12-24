![Yap](yap.png)

> **AI disclosure** — Yap and Yap Lite were developed with assistance from GPT 6.3 Astra.

Follow live streams with translated captions, read Twitch chat in your language and translate your replies before sending. Speech stays on your device. Text translation runs locally by default, with optional cloud providers. Choose one edition at a time.

[![Support YAP](https://img.shields.io/badge/Support%20YAP-772CE8?style=for-the-badge)](https://paypal.me/Kyle9019)　[Read the mission statement](#our-mission)

YAP is free and always will be. If you enjoy using it and would like to support continued development, you can make an optional contribution through PayPal. Every contribution is appreciated, and none is expected.

## [Install Yap Lite from the Chrome Web Store](https://chromewebstore.google.com/detail/oglcojelbpihofljlmlanmipoaldikbn)

Select **Add to Chrome**, then **Add extension**. Open Yap Lite on Twitch to download your language pack. No desktop installer or Developer mode is required.

**[Privacy policy](PRIVACY.md)** · **[Report a security concern privately](https://github.com/Eweyhen/Yap/security/advisories/new)** · [Security policy for Yap and Yap Lite](https://github.com/Eweyhen/Yap/security/policy)

**[Monster Hunter dictionary · Japanese ↔ English](Dictionaries/Monster-Hunter)** — Browse or download 1,036 terms. In-app import requires a build with **Game dictionaries** in Settings. Full 0.12.0 and Lite 0.8.0 support in-app download and TSV import.

## Get the latest GitHub previews

These are manual downloads. The GitHub preview may be newer than the version available in the Chrome Web Store.

| Edition | Downloads | Setup and checksums |
| --- | --- | --- |
| **Yap Lite 0.8.0** · Chrome only | [Yap-Lite-0.8.0.zip](https://github.com/Eweyhen/Yap/releases/download/v0.8.0-lite/Yap-Lite-0.8.0.zip) | [Lite release notes](https://github.com/Eweyhen/Yap/releases/tag/v0.8.0-lite) |
| **Full Yap 0.12.0** · Windows | [YapSetup.exe](https://github.com/Eweyhen/Yap/releases/download/v0.12.0/YapSetup.exe) and [Yap-Extension.zip](https://github.com/Eweyhen/Yap/releases/download/v0.12.0/Yap-Extension.zip) | [Windows release notes](https://github.com/Eweyhen/Yap/releases/tag/v0.12.0) |

**Already running 0.10.0?** Open **Settings → Updates** or wait for the daily check. Save drafts and release local resources if Yap is busy. Keep your unpacked extension in its existing folder.

**Upgrading full Yap?** For 0.9.1 and earlier, install both 0.12.0 files once to enable future signed updates. Save drafts and stop Yap. Verify the unsigned installer, then use **Install or repair** under the same Windows account. Replace the files in your existing unpacked extension folder. Keep the same Chrome profile and avoid uninstalling or resetting learning.

**Upgrading Lite?** Replace the contents of your unpacked Lite folder with the extracted ZIP. No Windows installer is needed.

Save unsent drafts before updating. For either unpacked edition, click **Reload** at `chrome://extensions` and refresh Twitch. Chrome Web Store installations update through Chrome.

## Our Mission

YAP exists to bring people together through the games they love, regardless of the language they speak.

We believe that everyone should have the opportunity to discover new streamers, experience different cultures, and participate in communities around the world. Speaking a different language shouldn't prevent someone from sharing a laugh, celebrating a victory, offering encouragement, or making a new friend.

YAP aims to make those interactions feel natural, effortless, and respectful of the communities we visit.

## Why I Created YAP

As someone who enjoys playing and watching games like *Monster Hunter*, I've always appreciated how gaming brings together people from all over the world.

I found myself watching incredibly entertaining streamers from different countries. While I could enjoy their gameplay, I often felt disconnected from their communities. I wanted to understand their reactions, follow conversations in chat, and participate myself.

Traditional translation tools helped, but constantly switching tabs, translating messages, copying and pasting, and manually translating responses made participating cumbersome. Other solutions existed, but none offered the experience I was looking for.

So I decided to create something myself.

## Respecting the Communities We Visit

I believe that when we enter someone else's community, we're guests in their home.

Just as we would respect the rules of someone's house, we should respect the language and culture of the communities we visit.

YAP is designed to help viewers communicate in the language of the community they're joining, while allowing them to understand conversations in their own.

The goal is to make it easier to participate without expecting an entire community to accommodate us.

## My Commitments

**Free, always.**  
YAP will always be free. Optional donations may help support its continued development, but access to YAP will never depend on your ability to pay. Optional third-party cloud translation services may have their own costs.

**Privacy by design.**  
I have no interest in collecting your personal information, tracking your activity, or monetizing your data. YAP prioritizes on-device processing and gives you control over how your translations are handled.

**Community-driven improvement.**  
YAP is a hobby project built around a genuine passion for gaming and connecting with others. If you have suggestions, encounter problems, or have ideas that could improve YAP, I encourage you to share them on GitHub.

## Built With AI, Inspired by People

I have no formal programming experience.

I'm simply someone who had an idea, a vision for what I wanted to accomplish, and access to artificial intelligence that helped me bring that vision to life.

YAP was developed entirely with the assistance of AI. I hope it demonstrates how this technology can empower ordinary people to create something meaningful and make the world feel a little smaller.

If YAP helps someone discover a new favorite streamer, participate in a conversation they otherwise couldn't, or make a friend on the other side of the world, then it has accomplished what I set out to do.

---

**We may speak different languages, but we love the same games.**

*Kyle - Creator of YAP*

---

## What’s new in Full 0.12.0 and Lite 0.8.0

- Auto start/stop can reuse loaded models for up to 10 seconds between Twitch channels. Each channel gets fresh translation context. Text-only sessions keep audio off.
- Translate sidebar names, channel previews, pinned authors and custom rewards. Game and reward context help distinguish short labels from ordinary chat.
- Improved handling of Japanese stream slang, Monster Hunter terminology and quantities. Added dictionary import and lookup in Settings.
- Fixed an issue where the translation controls blocked Twitch’s emote picker. Fixed a speech startup issue in Chrome.
- Removed automatic diagnostic collection from the public builds. Older local Windows logs may remain on disk.
- Added optional Whisper Large V3 Turbo with a separate 1.62 GB model download. Existing model defaults stay in place.

## Translation and setup

[Complete patch notes and checksums](CHANGELOG.md) · [Live tests, benchmarks and Steam hardware estimates](BENCHMARKS.md)
**Auto start/stop** is off by default. Enable it to translate supported channels in your selected languages and skip your primary language. **Include audio** starts checked unless you previously turned it off. With both on, Yap can listen to the current Twitch player even while muted. Look for the **ON** badge. Stop pauses automatic translation for that channel until you leave or deliberately restart. If the player cannot provide audio, try **Start listening** for manual tab audio.

**Translation pre-cache** now has two choices, Off and On. On prepares eligible page text and recent chat locally. Speech preloading is separate. Release local resources stops processing and clears the active cache.

**Subtitles** can stay visible indefinitely or disappear after 1–30 seconds of silence. New speech replaces earlier captions immediately. Mixed-language titles, channel tags and common Twitch expressions have improved handling.

**Optional sound captions** can label sounds such as laughter, applause and music. Run Auto configure while idle. If the check passes, Settings → Subtitles offers a separate YAMNet download. Sound classification runs locally and can mislabel overlapping sounds. Changing models can require another check.

**Performance** on a Ryzen 7 9800X3D, 32 GB RAM and RTX 5080 running Windows. Full's warm speech preparation after a short switch fell from about 2.15 seconds to 16 ms while retaining about 3.1 GiB of GPU memory temporarily. Cold startup was essentially unchanged. In Lite, mean CPU speech recognition decreased from 2.55 to 2.33 seconds on 24 audible clips. The paired recordings produced identical outputs. Live tests verified caption delivery, without scoring translation quality. Results vary by hardware.
- **Available since Full Yap 0.10.0** — [Manage app and model updates](#manage-updates-in-full-yap) in one Settings panel. Check manually or let Yap check for updates while Chrome is open. Your settings and training stay on this device.

### Earlier improvements

- **Auto language suggestions.** When listening in Auto, Yap can offer to enable a supported language from a Twitch tag, public chat evidence or two agreeing speech clips. One clip must score at least 85%, both at least 55%, and the average at least 75% within 20 seconds. Weak evidence alone cannot enable a language. Choose **Enable** or **Not now**. Bundled languages need no separate download.

- **Controls and settings.** Settings are grouped by task. Start and Stop share a position. Stop ends listening and keeps the selected preload level. Release local resources unloads models and pauses preloading. Text-only mode no longer shows a redundant Stop button.
- **Page and chat fixes.** Prepared text is reused on the matching channel. Links, mentions and emotes keep their place. Improved handling of duplicate draft buttons and mixed-language text.

**Historical pre-cache benchmark from an earlier build.** On one warm RTX 5080 system, the wait after enabling translation for 50 chat messages fell from 6.76 to 1.56 seconds with Full pre-cache. Background preparation averaged 11.27 seconds before the toggle. [Read the methods and language tests](BENCHMARKS.md) · [Choose your hardware profile](#recommended-hardware-for-full-yap)

**Full Yap 0.12.0** retains AMD Vulkan text acceleration, hardware-aware recommendations and a dedicated NVIDIA CUDA cache. In the earlier 0.9.0 comparison on the tested RTX 5080, median short chat translation improved from 60.49 to 49.34 ms. This measures the engine only. See the benchmarks for first-run timings and limitations.

> [!IMPORTANT]
> **AMD GPU support is experimental.** Testing was limited to the integrated Radeon graphics on a Ryzen 7 9800X3D. Vulkan text translation worked there. Speech recognition on this path runs on the CPU. Dedicated Radeon performance, stability and compatibility remain unverified. Comprehensive testing is pending and will be guided by community feedback.
>
> [Share compatibility feedback](https://github.com/Eweyhen/Yap/issues) with your GPU, driver, Windows version, model choices and symptoms. Omit personal details, API keys, chat transcripts and training data. [Report security issues privately](https://github.com/Eweyhen/Yap/security/advisories/new).

**Lite 0.8.0** runs in Chrome. Whisper Small remains the default, with Base and Tiny available. Choose speech-only preload to limit memory use, or include the fallback translator. CUDA and Vulkan are exclusive to full Yap.

### Faster startup

Choose **Preload on Twitch** in setup or Settings. Review the memory estimate. Full Yap can warm the Windows file cache or load both models. Lite can load speech alone or both models. Translation pre-cache is a separate opt-in under the preload controls. Selecting Off there leaves model preload enabled. Automatic audio runs when Auto start/stop and Include audio are both enabled on an eligible channel. Manual Start listening also works independently.

### Optional cloud translation

Speech recognition stays on your device. Translation is local by default. Open **Settings → Cloud API Link** to connect Microsoft Translator, [Google Translate](https://cloud.google.com/translate), DeepL, MyMemory or a compatible custom HTTPS JSON service.

- Review the provider’s privacy policy, test the connection and choose which text it may receive. Subtitle transcripts, incoming chat, outgoing drafts and page text have separate controls.
- MyMemory needs no key. The usage meter estimates its 5,000-character daily allowance. Yap falls back to local translation at the limit. Other providers may charge for usage.
- API keys last for the browser session by default. **Remember API key** encrypts one connection locally with your passphrase. Unlock and confirm after restarting Chrome. **Forget API key** deletes the saved connection.
- Local models are still required. Audio stays local. Review the [privacy policy](https://github.com/Eweyhen/Yap/blob/main/PRIVACY.md) before sharing text.

### Connect a provider

1. Select a provider. For MyMemory, no account or payment card is required. For other services, use your own API key and the region or endpoint specified by your plan. Custom APIs must accept JSON over HTTPS and return translated text at a configurable path.
2. Click **Test connection**. Chrome may request access to the selected site. Testing sends “Hello” and any required key to the provider. For encrypted storage, select **Remember API key** and use a unique passphrase of at least 12 characters.
3. Select the types of text to share, confirm consent and click **Enable cloud translation**. Use **Disconnect cloud** to return to local translation. Forgetting a key does not cancel billing or revoke the key with the provider.
4. If MyMemory reaches its limit, reconnect after the allowance resets. The local meter covers 24 hours and includes tests. Other apps may share the provider allowance. MyMemory receives text in the request URL, so avoid sensitive text. Inputs above 500 UTF-8 bytes stay local.

[Windows release notes](https://github.com/Eweyhen/Yap/releases/tag/v0.12.0) · [Lite release notes](https://github.com/Eweyhen/Yap/releases/tag/v0.8.0-lite)

### Other features

**Both editions** request Twitch audio later in startup to help prevent expired capture requests. Busy chats give older messages regular turns while keeping pinned messages a priority. Translated replies now update Twitch’s editor more reliably when you press Enter or click Chat. Review the draft before sending. Yap never sends it for you.

**Yap Lite** handles incomplete chat translation batches more reliably. Press **Shift + Esc** in Chrome to find Lite’s named workers.

**Full Yap** can start speech recognition and translation in parallel when GPU memory allows. Captions stay in recording order, and stale clips are dropped under heavy load to reduce lag. The Windows companion limits simultaneous requests and keeps raw requests out of HTTP logs. Look for the purple Yap icon and named processes in Windows Task Manager.

### Teach full Yap your preferred wording

Open **Settings → Training & maintenance** on Twitch with a supported Hy-MT translator.

1. Choose the source and target languages. Enter your message and write your preferred translation, or click **Suggest translations** to compare up to three options. Each shows a style note and a translation back into your source language.
2. In **Suggestion settings**, choose **Always show**, **Allow** or **Never suggest** for Literal, Balanced, Twitch / Gaming, Friendly and Formal. Preferences are saved separately for each language direction.
3. Edit your choices and click **Train on this device**. Training pauses translation and adds up to 40 examples per session to existing learning. Correcting the same message in the same direction updates that preference. Restart translation when training finishes.

**Training stays on your device.** Suggestions alone never train anything. Training personalizes only your selected translation model. Speech recognition stays unchanged. The public trainer saves learned weights and hashed features locally without a readable example history. Chrome profiles sharing the Windows companion share this learning. A model revision may require a reset.

Use **Reset learning** to erase personalization while keeping downloads, **Remove models** to clear downloads and choose whether to keep learning, or **Uninstall Yap completely** to remove the companion, its data and the extension. Each action asks for confirmation.

### Language and display controls

Choose your app language on first use or change it under **Settings → App language**. Your primary language controls translation independently. Chrome may download language packs. Some labels may remain in English.

Both editions translate pinned chat messages and names separately. In full Yap, the Quality profile uses Hy-MT3 7B for conversational chat and drafts. The default silence timer is 10 seconds. Change it in Settings → Subtitles.

## Yap Lite 0.8.0 for Chrome

**[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/oglcojelbpihofljlmlanmipoaldikbn)**

### Manual installation from GitHub

**[Download Yap Lite ZIP](https://github.com/Eweyhen/Yap/releases/download/v0.8.0-lite/Yap-Lite-0.8.0.zip) · [Installation guide and checksum](https://github.com/Eweyhen/Yap/releases/tag/v0.8.0-lite) · [Privacy policy](PRIVACY.md)**

No desktop installer, dedicated GPU or API key required. The GitHub preview installs manually.

1. Extract **Yap-Lite-0.8.0.zip** into a permanent folder. Use the ZIP linked above instead of GitHub’s automatic source archives.
2. In desktop Chrome 116 or newer, open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and select the folder containing `manifest.json`. Pin Yap Lite in the Extensions menu.
3. Choose your app language and click **Apply**. On Twitch, open Yap Lite. Choose **Whisper Small** for accuracy (about 892 MB total), **Base** for balance (720 MB) or **Tiny** for the lowest CPU use (684 MB). Click **Download language pack**. Totals include the local text translator. Verified files are reused. Chrome may also download language packs for on-device translation.
4. Choose your primary language, enable the languages you want to detect and enable **Auto start/stop** or click **Start listening**. Use **Release local resources** to end the session.

Tested in Windows Chrome. Live testing on macOS and Linux is still pending.

## Yap 0.12.0 for Windows with desktop companion

**[Windows installer](https://github.com/Eweyhen/Yap/releases/download/v0.12.0/YapSetup.exe) · [Chrome extension ZIP](https://github.com/Eweyhen/Yap/releases/download/v0.12.0/Yap-Extension.zip) · [Release notes and checksums](https://github.com/Eweyhen/Yap/releases/tag/v0.12.0) · [Privacy policy](PRIVACY.md)**

> **Windows preview.** The first installation requires both the companion and an unpacked extension in Chrome’s Developer mode. The Windows installer is unsigned. Windows cannot verify its publisher. Only install files you trust. The built-in updater verifies signed update manifests for subsequent compatible updates.

### What you can do

- **Follow the conversation.** Choose a primary language and enable the stream languages you want. Select one manually or let Yap use speech, chat and page context to detect it.
- **Adjust captions.** Drag the overlay within the video and resize it to scale the text.
- **Read Twitch in your language.** Translate chat, display names, titles, chat rules, About text and text panels. Choose individual elements or translate them together. Turn translation off to restore the originals.
- **Reply in the stream’s language.** Type in the Twitch chat box, use Yap’s translation button below it, then review the draft. You decide whether to send it.
- **Balance speed and quality.** Pick a model profile or use **Auto configure** in Settings for a local hardware test.

Yap works on Twitch. Speech and text support vary by language. Names, slang and fast conversations can be mistranslated, so check important details and outgoing messages.

### Windows requirements

Use Chrome 116 or newer on Windows 10 or 11 x64 with .NET Framework 4.8 and at least 6 GB RAM. Allow 9 GB of free space during setup, plus room for models and updates. Supported NVIDIA GPUs can accelerate speech and text. The experimental AMD path uses Vulkan for text and the CPU for speech. CPU mode may lag behind live speech. The companion does not support macOS or Linux.

### Recommended hardware for Full Yap

For live Twitch use, start with **Balanced** on a modern six-core CPU, 16 GB of RAM and an NVIDIA GPU with 8 GB of VRAM. Use **Auto configure** to check your system. These are planning recommendations based on model memory estimates and the tested PC. We have not benchmarked every configuration.

| Profile | Models | CPU cores | System RAM | NVIDIA VRAM | Estimated model VRAM |
|---|---|---:|---:|---:|---:|
| Light | Whisper Tiny + 1.8B Q4 | 4+ | 16 GB | 6 GB | 2.0–2.9 GB |
| Balanced | Whisper Small + 1.8B Q8 | 6+ | 16 GB | 8 GB | 3.3–4.7 GB |
| Quality | Whisper Large v3 + Hy-MT3 7B | 8+ | 32 GB | 16 GB | 8.1–11.4 GB |

Use Windows 11 x64, a current Chrome build and an SSD with at least 25 GB free for one profile, installation and update space. Allow more for multiple models. Leave memory available for Chrome, video playback and games. If games stutter, lower the profile or turn preloading off.

The reference PC used a Ryzen 7 9800X3D, RTX 5080 16 GB, 32 GB DDR5 and NVMe storage. AMD Vulkan text acceleration is experimental. Testing was limited to the integrated Radeon graphics on that CPU. AMD uses CPU speech recognition. Dedicated Radeon testing is pending community feedback. CPU-only users should start with Light and expect higher latency.

**Upgrading from 0.9.0?** Update both the installer and extension for the new speech detection behavior. Release resources first and use Install or repair under your usual Windows account.

### 1. Install the Windows companion

1. Download [YapSetup.exe](https://github.com/Eweyhen/Yap/releases/download/v0.12.0/YapSetup.exe) (about 2.14 GB) and [Yap-Extension.zip](https://github.com/Eweyhen/Yap/releases/download/v0.12.0/Yap-Extension.zip). Ignore GitHub’s automatically generated **Source code** archives.
2. Check both files against the [release checksums](https://github.com/Eweyhen/Yap/releases/tag/v0.12.0). In the download folder, open PowerShell and run the commands below. Stop if either value differs. A match verifies the file contents, not the publisher’s identity.
3. Open `YapSetup.exe`, choose **Install or repair**, and wait for setup to finish. You do not need to start a separate server or batch file.

```powershell
Get-FileHash .\YapSetup.exe -Algorithm SHA256
Get-FileHash .\Yap-Extension.zip -Algorithm SHA256
```

Run **YapSetup.exe** and select **Install or repair** under your usual Windows account. The companion contains readable Python modules. Keep it installed when updating the extension.

### 2. Install the Windows companion’s Chrome extension

1. In File Explorer, right-click **Yap-Extension.zip** and choose **Extract All**. Pick a permanent folder such as **Documents → Yap → Extension**. Keep this folder in place while you use Yap.
2. In Chrome, type `chrome://extensions` in the address bar and press **Enter**.
3. Turn on **Developer mode** in the upper-right corner. Select **Load unpacked**.
4. Select the extracted folder that directly contains `manifest.json`. Choose the folder itself, not the ZIP or the JSON file.
5. Choose your app language and click **Apply**. Confirm that **Yap** is enabled. Open Chrome’s **Extensions** puzzle-piece menu and click the pin next to **Yap**.

If your organization disables Developer mode, contact your administrator. See [Chrome’s unpacked extension instructions](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked).

### 3. Translate your first stream

1. Open or refresh a playing stream at [twitch.tv](https://www.twitch.tv/). Click **Yap** on the toolbar. If it still asks for the companion, choose **Check again**.
2. Choose a profile and click **Download selected models**. Keep Chrome open. The initial download is about 1.2–8.3 GB. Start with **Light** for the smallest download.
3. In **Settings**, choose your **Primary language** and enable the languages you want to recognize. Turn on **Auto translate** or select a stream language manually.
4. Enable **Auto start/stop** or click **Start listening**. Wait for someone to speak. To test text translation, enable **Chat messages**. Turn it off to see the originals.
5. Click **Release local resources** when you finish.

## Privacy for both editions

**The developer does not receive your audio, chat, usernames, drafts, translations or API keys through Yap.** Cloud translation is off by default. If enabled, the selected provider receives the text types you approve. There is no developer analytics or automatic diagnostic upload. We don’t sell user data.
- **On your PC** — Yap captures audio from the selected Twitch tab while listening. It reads relevant page text and usernames for translation and language detection. It reads a draft when you request its translation. It does not use your microphone or webcam. Settings and models stay local. Full 0.12.0 and Lite 0.8.0 do not collect diagnostic logs.
- **Full Yap training** — Your optional corrections train a local layer for the selected model. In this version, learned weights and hashed features are encrypted with Windows DPAPI and stay in your Windows account until reset or removed. Chrome profiles using the same companion share this learning.
- **On Twitch** — Twitch can access text in its own chat editor. Yap does not send your messages for you.
- **On the network** — GitHub serves release files and automatic app checks. Model downloads and model checks contact Hugging Face and its file hosts over HTTPS. These services receive normal request information, including your IP address. Yap for Windows lets you disable automatic app and model checks separately in Settings. Lite uses Chrome’s on-device translation when available and M2M100 as a local fallback.

Read the [privacy policy for both editions](PRIVACY.md). Keep credentials, request URLs, private messages and raw logs out of public issues.

## Updates, troubleshooting and removal
### Manage updates in Full Yap

Open **Settings → Updates** on Twitch. Away from Twitch, open **Extension options** from Yap’s Chrome extension details to manage app updates.

- **Yap app** checks GitHub daily by default while Chrome is open. Choose your unpacked Yap folder when prompted. A verified update installs when Yap is idle and reloads the extension. Save drafts first. If the update is waiting, click **Stop** and **Release local resources**. To review an update before installing, switch automatic app updates off before clicking **Check for app updates**.
- **Language models** checks the selected speech and translation models at Chrome startup when configured and idle. You can disable this separately, check manually and manage six-month alerts. Model dates show successful installations.
- **No signed release found** means the latest release has no signed manifest available. If verification fails, leave the existing files in place and try again later. For a required runtime change, follow the manual upgrade instructions above. The two `Yap-update` assets are for the updater only.

### Troubleshooting

- **No captions** — Check that the Twitch player is playing and unmuted. Wait for active speech. A new CUDA cache can make the first clip slower.
- **High memory use or game stutter** — Release local resources, reduce the model size and turn off text pre-caching or speech-only preload. Disable preloading if you need more headroom.
- **GPU compatibility** — Use a current vendor driver. If acceleration is unavailable, try a smaller model and CPU fallback. See [tested systems](BENCHMARKS.md).
- **Unexpected wording** — Review drafts before sending. Disable name translation for original spellings. Glossary coverage varies and a failed check can leave text unchanged.


- **Update a GitHub installation manually** — Stop translation. Download the new extension ZIP from the [downloads table](#get-the-latest-github-previews), verify it, and replace the contents of the original extension folder. Click **Reload** on Yap’s card at `chrome://extensions`, then refresh Twitch. Run the new Windows installer if the release calls for it. Model updates are separate.
- **Chrome says the manifest is missing** — Check that the folder you selected directly contains `manifest.json`. The GitHub source archives do not contain the extension.
- **Companion unavailable** — Check that the ID on Yap’s Chrome card is `oglcojelbpihofljlmlanmipoaldikbn`. Stop translation, run **Install or repair** under the same Windows account, then open Yap on Twitch and select **Check again**.
- **Remove Yap** — In full Yap, use **Settings → Training & maintenance → Uninstall Yap completely**. This affects every Chrome profile that uses the same Windows companion. If you remove the extension through Chrome first, uninstall the companion separately in **Windows Settings → Apps**. Remove unpacked folders, installers and exported logs separately.

Yap is independent of Twitch and is not affiliated with or endorsed by Twitch.
