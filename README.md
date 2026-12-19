![Yap](yap.png)

# Yap for Twitch

> **AI disclosure** — Yap and Yap Lite were developed with assistance from GPT 6.3 Astra.

Follow live streams with translated captions, read Twitch chat in your language and translate your replies before sending. Both editions process speech and text on your device. Choose one edition at a time.

**[Privacy policy](PRIVACY.md)** · **[Report a security concern privately](https://github.com/Eweyhen/Yap/security/advisories/new)** · [Security policy for Yap and Yap Lite](https://github.com/Eweyhen/Yap/security/policy)

## New in Yap 0.7.1 and Yap Lite 0.6.4

**Choose your app language** on first use. Select a language and click **Apply**. To change it later, open **Settings → App language** at the top of the panel. The **English** button restores the original interface. Your primary language still controls captions and Twitch text independently.

Menus and status messages translate on your device. Chrome may download a language pack. Language choices depend on your browser and available local models. Some labels may stay in English. Both editions also have a larger, clearer purple toolbar icon.

**Already on full Yap 0.7.0?** Update only **Yap-Extension.zip**. The Windows companion is unchanged. New Windows users need both files linked below.

### Previous changes in full Yap 0.7.0

**Optional on-device model training.** Open **Settings → Training & maintenance** on a Twitch tab. Choose the languages, enter a message and your preferred translation, and select **Train on this device**. Training stops the current session. Restart translation when it finishes.

- Only your downloaded Hy-MT translation model is personalized. A small, separate layer learns which wording to favor in similar chat messages. It can help with slang and phrasing, but exact results vary. Speech recognition is unchanged.
- **All training data stays on your device.** Yap never uploads your examples or learned weights to the developer, a cloud service or anyone else. Your corrections never train another user’s model. The public trainer only uses examples you enter. Treat the learned weights as private.
- Enter up to 40 examples per run. Training replaces the selected model’s previous learning, so include every example you want it to learn. The trainer saves learned weights locally and keeps no example history. A model revision may require retraining.
- **Reset learning** erases all personalization while keeping downloads. **Remove models** clears downloaded speech and translation models and lets you choose whether to keep your learning. **Uninstall Yap completely** removes the Windows companion and its data, then the extension. All three actions ask first.

**Upgrading from a Windows version older than 0.7.0?** Update both files. Stop translation, verify both downloads and run **YapSetup.exe → Install or repair**. Replace the files in the existing unpacked folder with the contents of **Yap-Extension.zip**, click **Reload** at `chrome://extensions` and refresh Twitch. Compatible models are reused.

### Previous changes in Yap 0.5.0

The **Quality** profile now uses Hy-MT3 7B locally for translation. Incoming Twitch chat and outgoing drafts use conversational wording with extra guidance for gaming slang, including Japanese, Russian and English expressions. Each message is translated individually. Captions and page text keep a neutral tone. Check drafts before sending, especially jokes and community-specific slang. Yap never sends messages for you.

### Previous fixes in Yap 0.4.5

The full Windows edition now hides the subtitle overlay 10 seconds after the last audio clip with recognized speech. The next translation brings it back automatically. The player stays clear while Yap waits for speech. Common sound labels such as music and applause no longer restart the timer.



### Previous fixes in Yap 0.4.4 and Yap Lite 0.6.3

Both editions now translate the name after **Pinned by** and the original message author, even when they’re different people. Turn **Names** off to restore both original display names. **Chat messages** controls the message separately. Badges, links and timestamps stay in place.

### Previous fixes in Yap 0.4.3 and Yap Lite 0.6.2

- **Both editions** now translate the pinned message above Twitch chat. Links stay clickable. Turn chat translation off to restore the original text.
- **Yap for Windows** fixes garbled punctuation during model setup and downloads. The Windows companion is unchanged.

## Yap Lite 0.6.4 for Chrome

**[Download Yap Lite ZIP](https://github.com/Eweyhen/Yap/releases/download/v0.6.4-lite/Yap-Lite-0.6.4.zip) · [Installation guide and checksum](https://github.com/Eweyhen/Yap/releases/tag/v0.6.4-lite) · [Privacy policy](https://yap-privacy.pages.dev/)**

No desktop installer, dedicated GPU or API key required. The GitHub preview installs manually. The [Chrome Web Store listing](https://chromewebstore.google.com/detail/oglcojelbpihofljlmlanmipoaldikbn) is for Lite and may be unavailable during review.

1. Extract **Yap-Lite-0.6.4.zip** into a permanent folder. Use the ZIP linked above instead of GitHub’s automatic source archives.
2. In desktop Chrome 116 or newer, open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and select the folder containing `manifest.json`. Pin Yap Lite in the Extensions menu.
3. Choose your app language and click **Apply**. Open a Twitch stream and click Yap Lite. Choose **Whisper Small** for accuracy (about 892 MB total) or **Whisper Base** for lower resource use (about 720 MB total). Click **Download language pack**. Chrome may also download language packs for on-device translation.
4. Choose your primary language, enable the languages you want to detect and click **Start listening**. Use **Stop & release local resources** to end the session.

Tested in Windows Chrome. Live testing on macOS and Linux is still pending.

## Yap for Windows with desktop companion

**[Windows installer](https://github.com/Eweyhen/Yap/releases/download/v0.7.0-preview/YapSetup.exe) · [Chrome extension ZIP](https://github.com/Eweyhen/Yap/releases/download/v0.7.1-preview/Yap-Extension.zip) · [Release notes and checksums](https://github.com/Eweyhen/Yap/releases/tag/v0.7.1-preview) · [Privacy policy](https://yap-privacy.pages.dev/)**

> **Preview for Windows.** You need both the companion and the extension. The installer is unsigned, so Windows cannot verify its publisher. The GitHub extension uses Chrome’s Developer mode and updates manually. Only install files you trust. If you’re unsure, wait for a signed release.

### What you can do

- **Follow the conversation.** Choose a primary language and enable the stream languages you want. Select one manually or let Yap use speech, chat and page context to detect it.
- **Adjust captions.** Drag the overlay within the video and resize it to scale the text.
- **Read Twitch in your language.** Translate chat, display names, titles, chat rules, About text and text panels. Choose individual elements or translate them together. Turn translation off to restore the originals.
- **Reply in the stream’s language.** Type in the Twitch chat box, use Yap’s translation button below it, then review the draft. You decide whether to send it.
- **Balance speed and quality.** Pick a model profile or use **Auto configure** in Settings for a local hardware test.

Yap works on Twitch. Speech and text support vary by language. Names, slang and fast conversations can be mistranslated, so check important details and outgoing messages.

### Windows requirements

Use Chrome 116 or newer on Windows 10 or 11 x64 with .NET Framework 4.8 and at least 6 GB RAM. Allow 9 GB of free space during setup, plus room for models and updates. A compatible NVIDIA GPU can speed up translation. CPU mode may lag behind live speech. The companion does not support macOS or Linux.

### 1. Install the Windows companion

1. Download [YapSetup.exe](https://github.com/Eweyhen/Yap/releases/download/v0.7.0-preview/YapSetup.exe) (about 2.14 GB) and [Yap-Extension.zip](https://github.com/Eweyhen/Yap/releases/download/v0.7.1-preview/Yap-Extension.zip). Ignore GitHub’s automatically generated **Source code** archives.
2. Check both files against the [release checksums](https://github.com/Eweyhen/Yap/releases/tag/v0.7.1-preview). In the download folder, open PowerShell and run the commands below. Stop if either value differs. A match verifies the file contents, not the publisher’s identity.
3. Open `YapSetup.exe`, choose **Install or repair**, and wait for setup to finish. You do not need to start a separate server or batch file.

```powershell
Get-FileHash .\YapSetup.exe -Algorithm SHA256
Get-FileHash .\Yap-Extension.zip -Algorithm SHA256
```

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
4. Click **Start listening**. Wait for someone to speak. To test text translation, enable **Chat messages**. Turn it off to see the originals.
5. Click **Stop & release local resources** when you finish.

## Privacy for both editions

**Yap does not send your audio, chat, usernames, drafts or translations to the developer or a cloud translation service.** There is no developer analytics or automatic diagnostic upload. We don’t sell user data.
- **On your PC** — Yap captures audio from the selected Twitch tab while listening. It reads relevant page text and usernames for translation and language detection. It reads a draft when you request its translation. It does not use your microphone or webcam. Settings, models and rotating diagnostic logs stay local.
- **Full Yap training** — Your optional corrections train a local layer for the selected model. Learned weights stay in your Windows account until reset or removed. Chrome profiles using the same companion share this learning.
- **On Twitch** — Twitch can access text in its own chat editor. Yap does not send your messages for you.
- **On the network** — GitHub serves release files. Model downloads and update checks contact Hugging Face and its file hosts over HTTPS. These services receive normal request information, including your IP address. Yap for Windows lets you disable automatic model checks in Settings. Lite uses Chrome’s on-device translation when available and M2M100 as a local fallback.

Read the [full privacy policy on GitHub](PRIVACY.md) or [view the standalone copy](https://yap-privacy.pages.dev/). Review any exported log before sharing it. Keep private messages, account details and raw logs out of public issues.

## Updates, troubleshooting and removal

- **Update a GitHub installation** — Stop translation. Download the new extension ZIP from [Releases](https://github.com/Eweyhen/Yap/releases), verify it, and replace the contents of the original extension folder. Click **Reload** on Yap’s card at `chrome://extensions`, then refresh Twitch. Run the new Windows installer if the release calls for it. Model updates are separate.
- **Chrome says the manifest is missing** — Check that the folder you selected directly contains `manifest.json`. The GitHub source archives do not contain the extension.
- **Companion unavailable** — Check that the ID on Yap’s Chrome card is `oglcojelbpihofljlmlanmipoaldikbn`. Stop translation, run **Install or repair** under the same Windows account, then open Yap on Twitch and select **Check again**.
- **Remove Yap** — In full Yap, use **Settings → Training & maintenance → Uninstall Yap completely**. This affects every Chrome profile that uses the same Windows companion. If you remove the extension through Chrome first, uninstall the companion separately in **Windows Settings → Apps**. Remove unpacked folders, installers and exported logs separately.

Yap is independent of Twitch and is not affiliated with or endorsed by Twitch.
