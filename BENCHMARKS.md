# Yap performance and compatibility

> [!IMPORTANT]
> **AMD GPU support is experimental.** Testing was limited to the integrated Radeon graphics on a Ryzen 7 9800X3D. Vulkan text translation worked there. Speech recognition on this path runs on the CPU. Dedicated Radeon performance, stability and compatibility remain unverified. Comprehensive testing is pending and will be guided by community feedback.
>
> [Share compatibility feedback](https://github.com/Eweyhen/Yap/issues) with your GPU, driver, Windows version, model choices and symptoms. Omit personal details, API keys, chat transcripts and training data. [Report security issues privately](https://github.com/Eweyhen/Yap/security/advisories/new).

[Release history](CHANGELOG.md) · [Setup and troubleshooting](README.md)

## Lite 0.8.9 · local Edge replay

Whisper Small and M2M100 took a median **2.92 seconds** for speech recognition and translation after collecting a clip. Median direct text translation took **397 ms**. The replay used 12 clips from two spoken phrases and 48 text requests from 12 distinct prompts. Repeated outputs matched the prior test build, including existing errors. This test measures processing time on one system. It does not establish accuracy across languages or end-to-end live latency.

## Full 0.11.0 and Lite 0.7.0

Windows, Ryzen 7 9800X3D, 32 GB RAM and GeForce RTX 5080. Lite used CPU/WebAssembly. Local builds were compared on this computer. Results vary with hardware, language, model and competing workloads.

### Full speech preparation

Two runs per build using a German recording translated into English. After a 1.1-second switch, preparation took 2,157 and 2,135 ms before tuning and 16 ms in both tuned runs. First preparation averaged 2,448 and 2,447 ms respectively. All 24 outputs matched. Warm inference did not improve. The switch figures exclude recording, recognition and translation. Temporary retention used about 3.1 GiB of GPU memory and expired by 31 seconds in this test.

### Lite translation under load

Seven simultaneous English-to-Spanish requests with local M2M100. Each value is the average time until the last request of that type finished across four measured rounds per build. All outputs matched. These are controlled comparisons against the original local build before queue tuning.

| Category | Before | Tuned |
|---|---:|---:|
| Outgoing draft | 2.526 s | 0.575 s |
| Incoming chat | 5.673 s | 2.783 s |
| Caption text after recognition | 1.709 s | 1.145 s |
| Chat rules | 4.093 s | 3.852 s |
| Page text | 3.358 s | 3.344 s |

### Lite speech and live delivery

Whisper Small used four CPU threads before tuning and six on this eligible test system after tuning. Five recordings per language from [Google FLEURS](https://huggingface.co/datasets/google/fleurs) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) were trimmed to five seconds. One quiet input was skipped. Language identification matched 23 of 24 audible clips. The 22 captioned pairs averaged 3.44 seconds before and 3.23 seconds after for recognition plus translation. Recognition alone averaged 2.55 and 2.33 seconds. Identical outputs across versions can still contain translation errors.

A separate live Lite run covered Spanish, French, Italian, Portuguese and German, followed by English as the primary language. The French channel opened in a new tab. All five started automatically. English stopped translation. Of 17 completed recognitions, 16 matched the channel tag and 14 produced visible captions. Mean time from clip end to display was 4.35 seconds, excluding five seconds of audio collection. Channel tags and visible captions do not measure translation accuracy.

## Full 0.9.1 and Lite 0.6.12

### Language detection results

| Test | Full Yap | Yap Lite |
|---|---|---|
| Five language tags in Chrome fixtures | 5/5 | 5/5 |
| Speech-only prompts on 15 synthetic clips | 5/5 languages | 3/5 languages |
| English catalog labels matched | 101/101 | 97/97 |

Speech-only tests used three short clips per language. Full used Whisper Large v3 on CPU. Lite used Whisper Small in WebAssembly and missed French and Portuguese. No incorrect prompt appeared in these trials. These small tests do not establish general accuracy.

On five live Twitch streams in a Windows development build, we observed tag prompts for Spanish, French, Italian and Portuguese. German captions were already translating when checked, so we could not verify that prompt.

| Language | Large v3 correct top choices | Earlier Full prompt | New Full prompt | Lite Small prompt | New tag prompt |
|---|---:|---|---|---|---|
| German | 3/3 | Yes | Yes | Yes | Yes |
| Spanish | 3/3 | Yes | Yes | Yes | Yes |
| French | 2/3 | No | Yes | No | Yes |
| Italian | 3/3 | Yes | Yes | Yes | Yes |
| Brazilian Portuguese | 2/3 | Yes | Yes | No | Yes |

We used the same 15 eSpeak NG samples, up to 2.5 seconds each, and replayed the model outputs through isolated worker sessions. The Windows test used CPU INT8. Lite used its own quantized Small model in Node with WebAssembly. The earlier Lite simulation reused Full's detections, so it gives no independent Small baseline. Large v3 still made 13/15 correct first choices. French now triggers because the two matching scores of 99% and 56.41% average above 75%. Tags improved from 0/5 to 5/5 in separate tests. Browser fixtures verified five tags in the content scripts. English label checks cover catalog mapping only. Live Portuguese used a Brazilian channel with the general Portuguese tag.

## Full pre-caching reduced the wait for 50 chat messages by 77%

On a live Twitch stream, the latest test build displayed translations for 50 messages in **1.56 seconds with Full pre-caching** versus **6.76 seconds with pre-caching off**. Both Full runs served all 50 measured messages from the local cache.

These times start when you turn on translation. Full does work ahead of time, so the benefit is greatest when you spend a few seconds watching before switching translation on.

### Latest live comparison

| Time after turning on translation | Off | Full | Less time |
|---|---:|---:|---:|
| First chat message | 812 ms | 510 ms | 37% |
| 10 chat messages | 1.74 s | 0.69 s | 60% |
| 50 chat messages | 6.76 s | 1.56 s | 77% |
| 70 page text fragments | 110 ms | 41 ms | 63% |

### What changed

- Yap now looks for up to 50 eligible messages. Emote-only rows no longer take up translation slots.
- Yap translates the text around mentions, links and emotes while preserving those elements. A message counts as ready only when all selected phrases pass validation.
- Shorter pauses between background requests reduce preparation time while audio is off. Listening retains the previous pacing.

| Development stage | Average background preparation | Chat coverage |
|---|---:|---:|
| Original | 25.55 s | 39 prepared entries |
| Shorter pauses | 9.39 s | 36 prepared entries |
| Eligible-message selection | 11.27 s | 50 complete messages |

The latest build took **56% less preparation time** than the original. The earlier counters measured entries. Only the latest benchmark verified cache hits against individual displayed messages. The preparation window includes about three seconds to confirm stable counts.

### How we tested

Full Yap for Windows on a Ryzen 7 9800X3D, GeForce RTX 5080 16 GB, 32 GB DDR5 and NVMe storage. Chrome on Windows 11 Pro. Local models were already loaded for both settings, audio capture was off, and chat and page translation started together. Each stage used four runs on the same channel in the order Off, Full, Full, Off. Each table value averages two runs per setting.

We timed translation markers and page text changes in the browser. In the latest comparison, 50 of 50 measured chat rows and 70 of 71 candidate page fragments changed in every run. Background preparation uses local processing and can increase CPU and GPU usage.

Live messages changed between runs. These measurements cover a warm repeat visit on one computer. Cold startup, new incoming messages, subtitles and Yap Lite may perform differently. The model and quality checks stayed the same. Translation accuracy was not independently graded.

### Other checks

Lite prepared 50 eligible chat rows with 52 fragments in a browser fixture. Tests covered local cache reuse, mixed batches, row isolation, resource release, no pre-cache audio capture, language approval and dismissal, and translation quality guards. Windows installer verification ran in isolation. These checks do not predict performance on every device.

### Recommended hardware for Full Yap

For live Twitch use, start with **Balanced** on a modern six-core CPU, 16 GB of RAM and an NVIDIA GPU with 8 GB of VRAM. Use **Auto configure** to check your system. These are planning recommendations based on model memory estimates and the tested PC. We have not benchmarked every configuration.

| Profile | Models | CPU cores | System RAM | NVIDIA VRAM | Estimated model VRAM |
|---|---|---:|---:|---:|---:|
| Light | Whisper Tiny + 1.8B Q4 | 4+ | 16 GB | 6 GB | 2.0–2.9 GB |
| Balanced | Whisper Small + 1.8B Q8 | 6+ | 16 GB | 8 GB | 3.3–4.7 GB |
| Quality | Whisper Large v3 + Hy-MT3 7B | 8+ | 32 GB | 16 GB | 8.1–11.4 GB |

Use Windows 11 x64, a current Chrome build and an SSD with at least 25 GB free for one profile, installation and update space. Allow more for multiple models. Leave memory available for Chrome, video playback and games. If games stutter, lower the profile or turn preloading off.

The reference PC used a Ryzen 7 9800X3D, RTX 5080 16 GB, 32 GB DDR5 and NVMe storage. AMD Vulkan text acceleration is experimental. Testing was limited to the integrated Radeon graphics on that CPU. AMD uses CPU speech recognition. Dedicated Radeon testing is pending community feedback. CPU-only users should start with Light and expect higher latency.

## Historical results for Full 0.9.0 and Lite 0.6.11

The following Stop behavior predates the separate Release local resources control.

## Changes

- Optional **Preload on Twitch** appears during setup and in Settings. It starts off. The estimated memory cost changes with the chosen models.
- Full Yap can warm the Windows speech file cache (up to 512 MB, reclaimable) or load both models. Lite can prepare Whisper alone or include its fallback translator.
- Start listening controls audio capture. Stop releases the models. Closing the last Twitch tab also ends preloading. Installed files remain available for reuse.
- Settings show progress, success, pending changes and errors.
- Full Yap adds Vulkan acceleration for compatible AMD graphics with CPU speech recognition, retains NVIDIA CUDA and provides CPU fallback. A dedicated CUDA cache reduces repeated startup work.

## Live Twitch checks • December 22, 2026

We ran the unpacked public builds one at a time in a separate signed-out Chrome profile. Both used combined preloading, automatic language detection and local Japanese-to-English translation. No messages were sent. These were short functional checks on changing live content. They do not measure accuracy or establish a speed comparison.

| Check | Full Yap 0.9.0 | Lite preview tested before the 0.6.11 version bump |
|---|---|---|
| Reopen Twitch after Stop and closing the last stream | Both models ready, audio off | Both models ready, audio off |
| Start on live video | Fresh captions, including after changing channels and an ad break | Four captions from four audio clips at one checkpoint |
| Page and chat | Translated title and at least one marked chat message | Translated title and three marked chat messages at one checkpoint |
| Stop | Sharing ended, translation badges cleared, companion exited and both listeners closed | Sharing ended and translation badges cleared |
| Close last tab while preloaded | Companion shut down and GPU memory returned | Chrome’s extra extension view disappeared |

Full used Whisper large-v3 and Hy-MT3 7B Q4_K_M on CUDA. Lite used Whisper Small on CPU and M2M100. Chrome reported unsupported language options and a graphics preference warning. Fallback translation continued. Some names and game titles were translated incorrectly. Twitch muted playback after refresh and full captions appeared once the player was unmuted.

Full reported 6.12 seconds until the translator was ready during setup and 5.44 seconds on reopening. Free GPU memory was 4,222 MiB while preloaded and 13,692 MiB after Stop, a system-wide difference of 9.25 GiB. The estimate shown was 8.1–11.4 GB. Other programs were running. We did not measure Lite’s exact memory reclamation or time from speech to displayed caption.

## Translation quality follow-up

- Use a Twitch login for the channel header and About heading where available. Romanize supported kana and Russian names for Latin-script destinations. Preserve uncertain spellings and avoid duplicating the login shown next to a chat name.
- Recognize selected game titles, common Twitch emotes, acronyms and standalone Japanese and Russian slang. Dictionary coverage is limited. Names embedded in prose may still be mistranslated.
- Check for damaged text, repeated phrases, changed digit groups, missing protected terms and common script mismatches. These checks can reject good translations and cannot verify meaning.
- Explicitly enabled cloud providers retain priority for selected features. Lite uses Chrome and then M2M100 locally. Full can use installed Chrome translation packs for page text and non-Quality chat during capture. Quality chat, personalized drafts and speech keep the desktop model first locally, with Chrome as a fallback where possible.
- A second live Japanese test showed the correct channel handle, About heading, Monster Hunter Wilds title and fresh captions in both editions. At separate checkpoints Lite showed 10 marked messages and full showed 12. These counts represent different points in a moving chat. Both restored the original text on Stop. Simulated provider tests covered consent, disabled features and invalid results. No live cloud or outgoing message tests were run.

## Test system

AMD Ryzen 7 9800X3D (8 cores, 16 threads), 32 GB DDR5-4800 (2 × 16 GB), NVMe storage, RTX 5080 16 GB with driver 621.47, integrated AMD Radeon Graphics enabled, Windows 11 Pro build 26300 and Chrome 159.0.8154.113.

## Controlled full Yap engine measurements

Earlier trials on this PC used the same model files without personalization. Four launches ran in order A, B, B, A. A used 0.8.4 with companion 0.8.1. B used the 0.9.0 preview before the dedicated cache. Startup and first clip are two-run means. Warm timings are medians of 12 calls per category per version. The test used a repeated 4.605-second English recording and short Japanese and Russian texts translated to and from English. Browser buffering and display time are excluded.

| Operation | A | B |
|---|---:|---:|
| Model startup | 5.78 s | 5.49 s |
| First speech clip after model load | 14.42 s | 14.02 s |
| Warm speech clip | 220 ms | 221 ms |
| Incoming chat | 60.5 ms | 49.3 ms |
| Subtitle text | 51.6 ms | 47.2 ms |
| Outgoing draft | 100.0 ms | 95.4 ms |

In a separate CUDA cache test, the first clip after model loading took 14.38 seconds with an empty cache and 0.78 and 0.65 seconds on subsequent launches. A fresh installation can still incur the initial delay. Preloading and CUDA caching are separate features.

In a separate text-only Vulkan trial on the integrated Radeon, seven short lines yielded a warm median of about 3.25 seconds with the 7B model. This integrated GPU shares system memory. We have not tested a discrete Radeon.

## What to expect on common PCs

The [Valve Steam Hardware & Software Survey](https://store.steampowered.com/hwsurvey/) for November 2026 is a voluntary sample. The leading entries below are independent categories. Valve updates the linked page monthly.

| Category | Leading result | Practical implication |
|---|---|---|
| OS | Windows 11 64-bit, 73.17% | Same OS family as the test system |
| CPU | 8 physical CPUs as reported by Steam, 29.00% | Try Lite Small and step down to Base if clips queue. Core count alone cannot predict speed. |
| RAM | 16 GB, 41.39% | Lite Small with fallback estimates 1.5–3.6 GB, about 9–23% of RAM. Speech only estimates 0.6–1.6 GB. |
| GPU | RTX 5070, 3.68% | See illustrative timing below. Check available memory before using Quality. |
| VRAM | 8 GB, 35.01% | Full Small + 1.8B Q8 estimates 3.3–4.7 GB on CUDA. Quality can exceed capacity. |
| Primary resolution | 1920 × 1080, 49.92% | Decode and rendering compete for resources. Yap translates audio and text independently of video resolution. |
| Free storage | 100–249 GB, 24.01% | Room for the roughly 8.3 GB Quality download. Keep extra space for setup and updates. |

**Illustrative estimates only.** For the desktop RTX 5070 12 GB, scaling short warm 5080 times by the [NVIDIA memory bandwidth ratio](https://www.nvidia.com/en-us/geforce/graphics-cards/compare/?section=compare-16) of 960 / 672 gives about 70 ms for chat, 67 ms for subtitle text and 136 ms for a draft. This assumes the same model fits entirely on the GPU, equal utilization and a bandwidth bottleneck. It excludes speech, loading, other GPU workloads and live buffering. The 5070 was not benchmarked.

For the leading discrete AMD entry, RX 9070 XT (1.57%), budget roughly 2.3–3.2 GB graphics memory for 1.8B Q8 plus 1.9–2.6 GB system memory for Small and overhead on the Vulkan path. For integrated AMD or Intel graphics, start with Lite Base speech only (0.3–1 GB RAM). On a busy 8 GB NVIDIA system, Tiny + 1.8B Q4 estimates 2.0–2.9 GB VRAM. These are model budgets from the setup estimator. Browser, game and operating system memory are additional. Test whether processing keeps up with successive audio clips before increasing model size.

## Hardware validation

| Hardware | Evidence |
|---|---|
| RTX 5080 | Live and controlled tests |
| Ryzen 7 9800X3D integrated Radeon | Limited Vulkan text testing |
| Dedicated Radeon | Experimental, feedback requested |
| Other NVIDIA cards | Estimates only |
| Intel integrated graphics | Untested |
