# Release history

[Benchmarks and test methods](BENCHMARKS.md) · [Setup](README.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md)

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
