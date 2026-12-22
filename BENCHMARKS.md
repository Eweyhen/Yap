# Performance and compatibility • Full Yap 0.9.0 and Yap Lite 0.6.11

> [!IMPORTANT]
> **AMD GPU support is experimental.** Testing was limited to the integrated Radeon graphics on a Ryzen 7 9800X3D. Vulkan text translation worked there. Speech recognition on this path runs on the CPU. Dedicated Radeon performance, stability and compatibility remain unverified. Comprehensive testing is pending and will be guided by community feedback.
>
> [Share compatibility feedback](https://github.com/Eweyhen/Yap/issues) with your GPU, driver, Windows version, model choices and symptoms. Omit personal details, API keys, chat transcripts and training data. [Report security issues privately](https://github.com/Eweyhen/Yap/security/advisories/new).

[Release history](CHANGELOG.md) · [Setup and troubleshooting](README.md)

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
