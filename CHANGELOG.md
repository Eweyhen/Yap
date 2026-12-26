# Release history

[Benchmarks and test methods](BENCHMARKS.md) · [Setup](README.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md)

## Full YAP 0.12.5 and YAP Lite 0.8.9

- Full limits the prompt cache to 1,024 MiB and improves caption recovery. The public Windows updater checks signed manifests, rejects unexpected files and supports rollback.
- Lite skips unused speech outputs, shares repeated text requests and prioritizes captions during page translation. It rechecks delivery when Twitch replaces the player.
- Public builds exclude diagnostic histories. Lite removes older troubleshooting records on upgrade. No new model weights are included.

**Upgrading Full YAP from 0.12.0 or earlier?** The updater runtime changed. Install both 0.12.5 files once. Save drafts, stop listening, release local resources and close the popup. Verify the unsigned installer and select **Install or repair** under the same Windows account. Replace the unpacked extension files in the same folder and reload in the same Chrome profile. Avoid uninstalling or resetting learning.

[Full release](https://github.com/Eweyhen/Yap/releases/tag/v0.12.5) · [Lite release](https://github.com/Eweyhen/Yap/releases/tag/v0.8.9-lite) · [Test details](BENCHMARKS.md)

[Windows SHA-256 checksums](https://github.com/Eweyhen/Yap/releases/download/v0.12.5/SHA256SUMS.txt) · Lite ZIP SHA-256 `c6866a5e2d2588790bb3256d7700553f7613511283d542ca6f026d3237ce25be`

## Full YAP 0.12.0 and YAP Lite 0.8.0

- Auto start/stop can reuse loaded models for up to 10 seconds between Twitch channels. Each channel gets fresh translation context. Text-only sessions keep audio off.
- Translate sidebar names, channel previews, pinned authors and custom rewards. Game and reward context help distinguish short labels from ordinary chat.
- Improved handling of Japanese stream slang, Monster Hunter terminology and quantities. Added dictionary import and lookup in Settings.
- Fixed an issue where the translation controls blocked Twitch’s emote picker. Fixed a speech startup issue in Chrome.
- Removed automatic diagnostic collection from the public builds. Older local Windows logs may remain on disk.
- Added optional Whisper Large V3 Turbo with a separate 1.62 GB model download. Existing model defaults stay in place.

[Full downloads and checksums](https://github.com/Eweyhen/Yap/releases/tag/v0.12.0) · [Lite download and checksum](https://github.com/Eweyhen/Yap/releases/tag/v0.8.0-lite)

### Testing

On a Ryzen 7 9800X3D and RTX 5080 with Hy-MT3 7B, speech was ready in 1.48 and 1.27 seconds on two warm channel switches. The first new transcription responses took 5.30 and 5.96 seconds. These were development measurements before rendering. Cold starts and other hardware will vary.

On a Ryzen 7 9800X3D and RTX 5080, the first page replacement took 1.98 and 3.18 seconds on two warm channel switches. The first visible captions took 10.81 and 10.44 seconds. Results depend on speech timing and hardware.

Clean installs and upgrades from Full 0.11.0 and Lite 0.7.0 were tested in isolated Chrome profiles. Settings, the test credential vault and cache marker survived reload and restart. Windows tests covered CPU and NVIDIA hardware. AMD performance remains unverified for this release.

## Full Yap 0.11.0 and Yap Lite 0.7.0

**YAP — Translating language barriers into communities.**

### Follow the conversation as you switch streams

Turn on **Auto start/stop** to translate supported Twitch channels in your enabled languages and skip your primary language. Yap checks the channel’s language tags, title and recent visible chat on your device. If Twitch loads that information late, Yap checks again for a limited time.

- **Include audio** is on by default within Auto start/stop. A saved off choice stays off. Auto start/stop itself starts off.
- Supported players can start subtitles without a separate click, even with the player muted. The **ON** badge indicates automatic listening. Switching away ends automatic player listening. **Stop** pauses automation on the current channel until you leave or restart.
- **Start listening** remains available for manual tab audio when the player cannot provide audio automatically.
- Audio stays on your device. If you selected a cloud translator, your enabled text categories can include speech transcripts. Review the [privacy policy](PRIVACY.md).

### Captions, chat and page text

- Set **Hide subtitles after** to 1–30 seconds or **Does not disappear**. New speech replaces the caption immediately. The timer applies to the last caption.
- Improved translation of mixed-language stream titles and tags. Added checks for untranslated source text in subtitles and improved handling of common Twitch phrases.
- **Translation pre-cache** now has Off and On. On prepares eligible page text and recent chat locally. Speech preloading remains separate. **Release local resources** clears the active cache and unloads models.
- **Optional sound captions** can label laughter, applause, music and other sounds. Run Auto configure while idle. On eligible systems, Settings → Subtitles offers a separate 15 MB YAMNet download. Chrome requests access to Google Storage. The model runs locally and can misclassify overlapping sounds.

### Full Yap for Windows

- Faster speech preparation during short channel switches when sufficient resources are available. On the test PC, a warm switch took **16 ms**, down from about **2.15 seconds**. Cold startup and speech inference did not show the same gain. Temporary retention used about 3.1 GiB of GPU memory.
- The Windows installer retries brief file locks during setup. The installer remains unsigned. Verify its SHA-256 checksum before running it.
- Existing compatible installations can use the signed updater. Keep your Chrome profile and Windows account, and avoid uninstalling if you want to retain personalization.

### Yap Lite for Chrome

- Improved the order of simultaneous translation jobs. In the local comparison, drafts finished **77% sooner** and incoming chat **51% sooner**.
- Whisper Small recognition averaged **2.33 seconds**, down from **2.55 seconds**, across 24 audible recordings. Both builds produced the same outputs on all 25 paired recordings.
- Improved audio recovery during navigation, startup when the popup closes, and retention of individual page settings, including audio-only use.
- Lite still runs entirely in Chrome. The GitHub ZIP requires manual installation. Chrome Web Store updates use Chrome’s own distribution process.

See [benchmarks and limitations](BENCHMARKS.md) and the [installation guide](README.md).

## [Full Yap 0.10.1](https://github.com/Eweyhen/Yap/releases/tag/v0.10.1) and [Lite 0.6.13](https://github.com/Eweyhen/Yap/releases/tag/v0.6.13-lite)

**YAP — Translating language barriers into communities.**

- The main popup now features YAP’s slogan.
- **Settings → Feedback** opens [GitHub Issues](https://github.com/Eweyhen/Yap/issues) for bug reports and suggestions. Posts are public. Please omit personal details and [report security concerns privately](https://github.com/Eweyhen/Yap/security/advisories/new).
- **Settings → Support YAP** opens PayPal in a new tab. Donations are optional. YAP will always be free.
- Both links open only when selected. No new extension permissions, reminders or tracking.

Tested locally in Chrome for layout, navigation, link destinations and error handling.

### Full Yap for Windows

**Already using 0.10.0?** Automatic updates check daily while Chrome is open. Stop translation and release local resources to let Yap install while idle. For a manual check, open **Settings → Updates → Check for app updates**. Select your unpacked folder if prompted. Save any drafts before the extension reloads.

**New installation or 0.9.1 and earlier?** Use [YapSetup.exe](https://github.com/Eweyhen/Yap/releases/download/v0.10.1/YapSetup.exe) and [Yap-Extension.zip](https://github.com/Eweyhen/Yap/releases/download/v0.10.1/Yap-Extension.zip). [Installation instructions](https://github.com/Eweyhen/Yap#readme). Keep your Windows account, Chrome profile and original extension folder when upgrading.

The Windows installer is unsigned and contains readable Python. Only run it if you trust the source. The built-in updater verifies the signed manifest and update archive. Leave the two Yap-update files to the updater.

### SHA-256

```text
5fca9b800ea013ab07374020b859e921157d6c335495cfcd172c06411a519700  YapSetup.exe
c2090e30ab6e42de2be89e784ad15a673a72cadc01ccd7f0872835dd3f454658  Yap-Extension.zip
0ecfd3e3ed18c75d12af4ac7fdc7b44c2e45d783fad2e711a459829590cd10ad  Yap-update.signed
8d9bb1541e8c5763f2b052aede5f6372ef4ebdb273e1183ad988d74022d35f83  Yap-update.zip
f477307b4bae468c581d4e987f464dac4b340f2d82571ebcefd7e43b40917732  YapSetup.sha256
```

### Yap Lite for Chrome

[Download Yap-Lite-0.6.13.zip](https://github.com/Eweyhen/Yap/releases/download/v0.6.13-lite/Yap-Lite-0.6.13.zip). Extract it into a permanent folder. In `chrome://extensions`, enable Developer mode and choose **Load unpacked**. If upgrading, replace the files in your existing Lite folder and click **Reload**. Refresh Twitch.

This GitHub preview runs in Chrome without a desktop installer. The Chrome Web Store release is unchanged.

**SHA-256** for Yap-Lite-0.6.13.zip

```text
a61c04ea70d659a729975c4949a801231f4e7fccc91f8fa812eb9c0572d943f4
```

## [Full Yap 0.10.0](https://github.com/Eweyhen/Yap/releases/tag/v0.10.0) · Windows

**Coming from 0.9.1 or earlier?** Install both [YapSetup.exe](https://github.com/Eweyhen/Yap/releases/download/v0.10.0/YapSetup.exe) and [Yap-Extension.zip](https://github.com/Eweyhen/Yap/releases/download/v0.10.0/Yap-Extension.zip) once to get the new updater. Save drafts, stop translation and release local resources. Choose **Install or repair** using the same Windows account. Extract the extension into your existing unpacked folder, reload Yap at `chrome://extensions` and refresh Twitch. Keep the same Chrome profile and folder to retain your settings and training.

**Windows preview.** The installer is unsigned and includes readable Python. Windows cannot verify its publisher. Only run it if you trust the source. Compare the SHA-256 values below before installing.

### What changed

- **Settings → Updates** brings app and model controls together. Each has its own automatic switch and manual check. The panel also shows the installed version, last verified app check, model dates and six-month model alerts.
- **App updates** default to automatic. Yap checks GitHub daily while Chrome is open, even without a Twitch tab. Compatible updates install when idle and reload the extension. Stop translation and release preloaded resources if an update is waiting. Choose the unpacked extension folder when prompted.
- **Model updates** stay independent. Automatic checks run at Chrome startup when configured and idle. Existing choices are preserved.
- **Update protection** includes HTTPS, a signed release manifest, package size and SHA-256 verification, version checks and rollback on installation errors. Updates replace managed program files and leave local training and settings in place.
- **Progress and recovery** show the current stage and distinguish missing signed releases from other failures. Major runtime changes can still require a new installer.

### Which files do I need?

Use the installer and extension ZIP above. Yap reads `Yap-update.signed` and `Yap-update.zip` automatically. Leave those files packaged. `YapSetup.sha256` is the installer checksum. Yap Lite and the Chrome Web Store release are unchanged.

### Local validation

Both builds passed isolated Chrome settings tests, signed update installation, tamper rejection, rollback and training preservation checks. The upgrade simulation used the new updater with a 0.9.1 fixture. Existing 0.9.1 installations require the manual upgrade above.

### SHA-256

```text
cfb5f09419ac6080dd4ad71c13208985e31377d9f6009ea13bf3decfda745992  YapSetup.exe
d869c606a3309b323cf5d59ed5e26d6392c893bcc02d16d9900c29a62dc46754  Yap-Extension.zip
bbdedc637192206b84d1a065eb043975272ee5089d16954e197a48cbfcec355d  Yap-update.signed
6a41013f40f8b0cbebd1062365761de941d503c85d8de2ea95519e90e1b0116a  Yap-update.zip
8d667a3c11c9bfa9a1e1c95af9fb2f86ad438c3b61c19b3d67fc5d06ce77f6b4  YapSetup.sha256
```

[Setup and hardware](https://github.com/Eweyhen/Yap#readme) · [Privacy](https://github.com/Eweyhen/Yap/blob/main/PRIVACY.md) · [Security](https://github.com/Eweyhen/Yap/blob/main/SECURITY.md)

## [Full Yap 0.9.1](https://github.com/Eweyhen/Yap/releases/tag/v0.9.1) and [Lite 0.6.12](https://github.com/Eweyhen/Yap/releases/tag/v0.6.12-lite)

- **Auto language suggestions.** When listening in Auto, Yap can offer to enable a supported language from a Twitch tag, public chat evidence or two agreeing speech clips. One clip must score at least 85%, both at least 55%, and the average at least 75% within 20 seconds. Weak evidence alone cannot enable a language. Choose **Enable** or **Not now**. Bundled languages need no separate download.
- **Optional translation pre-cache.** Off by default. Light prepares visible titles, rules, About text and panels. Full also prepares up to 50 eligible recent public chat messages. These options turn on full model preload and use extra resources. They skip drafts and cloud-enabled categories. Check readiness in Settings.
- **Controls and settings.** Settings are grouped by task. Start and Stop share a position. Stop ends listening and keeps the selected preload level. Release local resources unloads models and pauses preloading. Text-only mode no longer shows a redundant Stop button.
- **Page and chat fixes.** Prepared text is reused on the matching channel. Links, mentions and emotes keep their place. Improved handling of duplicate draft buttons and mixed-language text.

Update both the Windows installer and Chrome extension for Full. Lite needs only the browser ZIP. [Setup and hardware](README.md#recommended-hardware-for-full-yap) · [Live and controlled results](BENCHMARKS.md)

### Language detection results

| Test | Full Yap | Yap Lite |
|---|---|---|
| Five language tags in Chrome fixtures | 5/5 | 5/5 |
| Speech-only prompts on 15 synthetic clips | 5/5 languages | 3/5 languages |
| English catalog labels matched | 101/101 | 97/97 |

Speech-only tests used three short clips per language. Full used Whisper Large v3 on CPU. Lite used Whisper Small in WebAssembly and missed French and Portuguese. No incorrect prompt appeared in these trials. These small tests do not establish general accuracy.

On five live Twitch streams in a Windows development build, we observed tag prompts for Spanish, French, Italian and Portuguese. German captions were already translating when checked, so we could not verify that prompt.

### SHA-256 for these builds

```text
db33736c90049130ca885005a61358304333eb069b443e7cdf90eb29d9a226b9  YapSetup.exe
19197445994010e33ddc75d86d2c6ce89bd8ff26c27d65a7086e3f08589f96cc  Yap-Extension.zip
21089cdb05fa02d0943d94d0d806b67d2cbd93f7dec3726bfc8afdd268dad645  Yap-Lite-0.6.12.zip
```

## [Full Yap 0.9.0](https://github.com/Eweyhen/Yap/releases/tag/v0.9.0)

**Windows x64 preview. Download both YapSetup.exe and Yap-Extension.zip.** The installer is unsigned and contains readable Python components. Windows cannot verify its publisher. Check both files below and install only if you trust the source.

## Full Yap and Windows companion 0.9.0

- CUDA remains available on supported NVIDIA GPUs. A dedicated cache reduces repeated first-clip work. A fresh cache can still take longer.
- Added Vulkan text translation for compatible AMD hardware, hardware-aware recommendations and CPU fallback.
- Choose reclaimable Windows file caching or preload both speech and text models.
- Quality chat, personalized drafts and speech prioritize the desktop model locally. Chrome’s installed translator can assist with page text, other chat profiles and fallback during capture. Training remains on this Windows account.

> [!IMPORTANT]
> **AMD GPU support is experimental.** Testing was limited to the integrated Radeon graphics on a Ryzen 7 9800X3D. Vulkan text translation worked there. Speech recognition on this path runs on the CPU. Dedicated Radeon performance, stability and compatibility remain unverified. Comprehensive testing is pending and will be guided by community feedback.
>
> [Share compatibility feedback](https://github.com/Eweyhen/Yap/issues) with your GPU, driver, Windows version, model choices and symptoms. Omit personal details, API keys, chat transcripts and training data. [Report security issues privately](https://github.com/Eweyhen/Yap/security/advisories/new).

## Both editions

- **Preload on Twitch** is optional and off by default. Choose it during setup or in Settings. Memory estimates change with your model choices. Preloading prepares installed models without starting audio capture or translating chat. Stop or close the last Twitch tab to unload.
- Settings show progress, confirmation, pending changes and errors.
- Channel headings can use the Twitch handle. Supported kana and Russian names can be romanized. Ambiguous names may keep their original spelling. Chat avoids repeating a login that Twitch already shows.
- A local glossary recognizes selected games, acronyms, emotes and Japanese and Russian slang. Checks flag damaged characters, repetition, changed digit groups, missing protected terms and some language mismatches.
- Invalid results can fall back to another local translator or retain the original text. These checks cannot guarantee meaning. Optional cloud translation still requires explicit setup for each enabled feature.

## Upgrade

Save drafts, stop Yap and close its popup. Run **Install or repair** under the same Windows account. Replace the contents of your existing unpacked extension folder, click **Reload** at `chrome://extensions` and refresh Twitch. Keep your profile and existing learning files. Do not uninstall or reset learning to upgrade.

## Performance

On a Ryzen 7 9800X3D and RTX 5080, median incoming chat translation fell from 60.49 to 49.34 ms in controlled tests. First clip processing after model load took 14.38 s with an empty CUDA cache and 0.78 and 0.65 s on subsequent launches. Live Stop freed about 9.25 GiB of GPU memory system-wide. These figures exclude end-to-end caption latency.

## SHA-256

```text
7ebb0b70c2c9457032b51da66953e6c8e4f6939595c520b208f7b0987161c418  YapSetup.exe
80ca774fd75900e984a50f112ccccbcf181c2ac53694809f1da930501c6292e1  Yap-Extension.zip
```

## [Yap Lite 0.6.11](https://github.com/Eweyhen/Yap/releases/tag/v0.6.11-lite)

**Browser-only GitHub preview. Download Yap-Lite-0.6.11.zip.** No desktop installer or dedicated GPU is required. This manual release is independent of the Chrome Web Store.

## Yap Lite 0.6.11

- Preload Whisper alone or include the M2M100 fallback. Small with fallback estimates 1.5–3.6 GB of RAM. Base and Tiny remain available for slower systems.
- Speech stays on CPU. Lite uses Chrome’s translator when available and checks the result before falling back to M2M100. NVIDIA CUDA and AMD Vulkan acceleration are exclusive to full Yap.
- A live Japanese stream test showed the channel handle, correct game title, English captions and translated chat. Ten marked messages were visible at one checkpoint. Names embedded in prose can still be translated incorrectly.

## Both editions

- **Preload on Twitch** is optional and off by default. Choose it during setup or in Settings. Memory estimates change with your model choices. Preloading prepares installed models without starting audio capture or translating chat. Stop or close the last Twitch tab to unload.
- Settings show progress, confirmation, pending changes and errors.
- Channel headings can use the Twitch handle. Supported kana and Russian names can be romanized. Ambiguous names may keep their original spelling. Chat avoids repeating a login that Twitch already shows.
- A local glossary recognizes selected games, acronyms, emotes and Japanese and Russian slang. Checks flag damaged characters, repetition, changed digit groups, missing protected terms and some language mismatches.
- Invalid results can fall back to another local translator or retain the original text. These checks cannot guarantee meaning. Optional cloud translation still requires explicit setup for each enabled feature.

## Installation

Extract the ZIP into a permanent folder. Open `chrome://extensions`, enable Developer mode and choose **Load unpacked**. Select the folder containing manifest.json. For upgrades, save drafts, stop Lite, replace the contents of the existing folder and select **Reload**. Refresh Twitch. Use one edition at a time.

## SHA-256

```text
10a930010eb43ac124777610c585c1418147429e88430bcc118a3961bea3b098  Yap-Lite-0.6.11.zip
```

## Earlier releases

[Full 0.8.4](https://github.com/Eweyhen/Yap/releases/tag/v0.8.4) and [Lite 0.6.10](https://github.com/Eweyhen/Yap/releases/tag/v0.6.10-lite) introduced optional cloud translation. Lite also added Whisper Tiny. See [all earlier release notes and downloads](https://github.com/Eweyhen/Yap/releases).
