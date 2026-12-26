# Privacy policy

Applies to Yap Lite and Yap for Windows. Optional cloud translation is available from Lite 0.6.10 and full Yap 0.8.4 onward. The previously published Lite 0.6.6 and full Yap 0.8.1 process translations locally.

Yap runs on your device by default. You do not need a Yap account. Lite runs inside Chrome. Full Yap uses a Windows companion on the same computer. The developer does not receive your translation requests, API keys, audio or training records.

## Optional cloud translation

Open **Settings → Cloud API Link** to choose [Microsoft Translator](https://privacy.microsoft.com/en-us/privacystatement), [Google Translate](https://cloud.google.com/terms/cloud-privacy-notice) ([translation data use](https://cloud.google.com/translate/data-usage)), [DeepL](https://www.deepl.com/en/privacy), [MyMemory](https://translated.com/confidentiality) or a compatible custom HTTPS service. Review the selected provider’s policy before enabling it. A custom provider controls its own use and retention of data. Only use an endpoint you trust.

Testing a connection sends “Hello” and, if required, your API key to that provider. Enabling the connection separately lets you choose subtitle transcripts, incoming messages, drafts you explicitly translate, and page text including names, titles, rules and panels. These can contain personal information or private communications. Selected text, language codes and any required credentials go directly to the chosen provider over HTTPS for translation. The provider can see your IP address and request metadata. MyMemory receives the text in the request URL, which can appear in logs. Avoid sharing sensitive information. Providers may charge for usage. Audio and training records remain local.

**Disconnect cloud** stops new cloud requests and clears the active connection. Stopping a stream ends capture but leaves the connection available for the browser session. The key is kept in Chrome session memory by default. **Remember API key** saves one passphrase-encrypted connection locally in the browser profile. Yap does not save the passphrase. After restarting Chrome, unlock and confirm before using the connection again. **Forget API key** removes the stored connection and disconnects it. It cannot revoke a provider key, cancel billing or delete data the provider already received. Manage provider access separately in Chrome.

MyMemory needs no key. Yap stores a local count and reset time to estimate its 5,000-character daily allowance. This count includes connection tests and may include failed requests. Yap falls back to local translation when the allowance is exhausted or the provider reports a limit. Other apps can use the same provider allowance.

## What Yap reads

**Automatic translation starting with Full 0.11.0 and Lite 0.7.0.** Auto start/stop is off by default. Enabling it lets Yap inspect the active Twitch channel, language tags, title and recent visible public chat to determine the language locally. For supported languages you enable, Yap applies your saved translation choices. It skips your primary language.

Include audio defaults to on within this optional feature unless you saved a different choice. When enabled, Yap can begin processing the visible Twitch player's audio without an additional click, even when muted. It stops automatic player listening when you leave the channel or switch tabs. Stop pauses it for that channel. The ON badge indicates automatic listening. Turn off Include audio for text only. Audio stays local. If you chose a cloud provider, enabled text categories can include speech transcripts and public chat, which may be sent automatically under your provider settings.

**Optional sound captions.** Auto configure checks device capacity and processing time locally. If eligible, you can request a separate YAMNet download from Google Cloud Storage over HTTPS. Google receives ordinary connection information such as your IP address. Yap verifies the download against a pinned SHA-256 checksum and caches the model locally. Sound classification uses stream audio on your device. You can remove the download in Subtitles.

**Translation pre-cache in these versions.** Off by default. When On, it can process eligible page text and recent public chat locally before visible translation begins. Categories assigned to cloud translation and the draft editor are excluded from pre-caching. Cached translations are temporary. Changing channels, disabling the cache or releasing resources clears them. Speech preloading is independent.

**Earlier versions only.** Optional model preloading and translation pre-cache in Full 0.9.1 through 0.10.1 and Lite 0.6.12 through 0.6.13 are off by default. Model preloading uses Twitch tab presence to prepare files or models. Selecting Light or Full translation pre-cache also enables full model preloading. Before you turn on visible translation, Light can read and translate visible channel titles, rules, About text and panels. Full also processes up to 50 eligible recent public chat messages, which may contain personal information. Both use local translation, skip categories assigned to a cloud provider, and exclude the draft editor. The temporary pre-cache is held in memory. Changing channel, disabling pre-cache or releasing resources clears it. Neither mode starts audio capture.

Auto can use Twitch language tags, visible text, and locally classified public chat when enabled. While listening, it can identify speech outside your enabled languages. A suggestion can show the language and how it was detected. Approving saves that language to your local settings. Dismissing it leaves your selections unchanged.

Stop ends listening. If preloading is enabled, the selected models or file cache can stay ready and optional text preparation can resume. Choose **Release local resources** or close all Twitch tabs to unload models. Downloaded files and system caches can remain for reuse.

During translation, Yap can read Twitch display names and handles to show readable names. Local rules check selected terms and formatting. Both editions may use Chrome’s on-device translator. A rejected cloud result can be retried locally. The provider has already received the text for that request.

Yap checks the tab address to enable its controls on Twitch and stop translation when you leave. When you manually select Start listening, it captures that tab’s audio, including other sounds played by the tab. It does not request your microphone or webcam.

Depending on your settings, Yap reads visible chat messages, names, channel titles, rules, About text and panels. It may use page text and speech to detect a language. Twitch usernames and display names can identify people. Yap reads them to translate names when that feature is enabled. Messages and speech can also contain personal information. The developer does not receive a list of viewers or speakers. Translations appear in your local view. When you request draft translation, Yap reads your draft and tries to place the result in the Twitch editor. If Twitch rejects the edit, Yap can show the translation for manual pasting. Review it before sending. Twitch can access text in its own editor. Yap does not send chat messages for you.

## Your controls

In the extension, choose which parts of Twitch to translate. You can turn off name translation while keeping subtitles on. Names may still appear in spoken audio or message text.

## Local storage and deletion

Lite versions from 0.6.6 onward store local verification timestamps for cached model files. It verifies their contents on download, during manual checks and on first use after seven days. Windows 0.8.1 and later record file sizes, modification times and verification information for speech model files. Checking local files does not send their contents to the developer. Updates and repairs can contact the download hosts below.

Chrome stores preferences, update dates and local session state. Lite stores downloaded models in Chrome. Auto configure checks available resources locally. The Windows companion keeps installed models and hardware configuration on your PC. Optional game dictionaries are stored on your device. Downloading one contacts GitHub. Importing a local TSV does not require a download.

**Public Full 0.12.0 and 0.12.5 and Lite 0.8.0 and 0.8.9** do not collect or upload diagnostic logs. The extension clears old caption counters and Lite event logs on startup. Older versions may keep diagnostic events locally. Existing Windows log files and previously exported files can remain on disk after an upgrade. Keep them private.

Yap processes audio in short segments and uses temporary text and translation data during a session. It does not maintain an audio archive or a conversation history. Use Stop to end audio capture and Release local resources to unload models. To clear local data, remove the extension in Chrome and, for the Windows edition, uninstall the companion in Windows Settings. Delete exported diagnostics and downloaded installers separately.

## Optional on-device model training

Full Yap for Windows 0.7.0 and later lets you personalize your downloaded translation model. Training only runs when you choose Train on this device in Settings → Training & maintenance. The public trainer uses only the language pairs, source messages and preferred translations you enter there. It does not automatically collect your chats, keystrokes, drafts or audio for training. Yap Lite has no training feature.

From Windows 0.8.0 onward, **Suggest translations** uses your local model to generate up to three alternatives and translate them back into the source language. Chrome stores your style preferences separately for each translation direction. Requesting suggestions, reviewing them or editing the form does not train the model.

**All training data stays on your device.** Yap never sends your examples or learned weights to the developer, to a cloud service or to other users. Training only affects your local installation. The trainer saves a separate layer of learned weights and hashed text features for your selected translation model. It does not save a history of the original examples. Close the training tab to clear its form. Treat the learned files as private because they can reflect your examples. Chrome profiles that use the same Windows companion share its personalization.

From Windows 0.8.0 onward, training adds to existing learning for the selected model. The trainer uses a hash of your source text to recognize repeated examples. A new correction for the same source and language direction updates that preference while keeping unrelated corrections. Earlier versions replaced the learned layer on each run. Model updates can make saved learning incompatible without deleting it.

**Windows 0.8.1 and later** encrypt saved learning (weights and hashed features) using Windows Data Protection API (DPAPI) for the current Windows account. The installer migrates existing learning during upgrade. Older versions cannot read this encrypted data. Encryption does not prevent access by software running under the same account. This protection covers saved learning only. Settings, model downloads and any older diagnostic logs are separate.

**Deletion controls.** Reset learning erases all learned layers. Remove models keeps them unless you also select reset. Uninstall Yap completely removes the companion, downloaded models, learning and logs, then removes the extension. Removing the extension through Chrome alone leaves the Windows files in place.

## Internet connections

**Optional external links.** Starting with Full Yap 0.10.1 and Lite 0.6.13, selecting Feedback opens GitHub Issues and selecting Support YAP opens PayPal in a new tab. These sites receive standard connection details when opened. Yap does not attach chat, logs, training data or payment details to these links. GitHub issues are public. Please omit private information and [report security issues privately](https://github.com/Eweyhen/Yap/security/advisories/new). Donations are optional and handled by [PayPal](https://www.paypal.com/us/legalhub/paypal/privacy-full).

**Full Yap 0.10.0 and later.** Automatic app updates are on by default. While Chrome is open, the Windows updater can check GitHub daily even without a Twitch tab. Pending updates may retry sooner. GitHub and its release hosts receive the requested file path, IP address and standard connection information. App checks do not send Twitch content, translations, API keys or training examples. Chrome saves the update mode, check times and result locally. Windows stores the selected unpacked extension folder path locally. Turn off **Automatic app updates** under **Settings → Updates** to check manually. Automatic model checks have a separate switch. See [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Model downloads and model update checks contact Hugging Face and its file hosts over HTTPS. Network requests expose your IP address, requested model files and normal request metadata to the host. Yap Lite can also ask Chrome to download and manage language packs for on-device translation. Chrome handles those requests. In Yap for Windows, turn off automatic checks in Settings to use manual updates. When you download either extension or the Windows companion from GitHub, GitHub and its file hosts receive your IP address, the requested file name and standard request information. See [Hugging Face’s privacy policy](https://huggingface.co/privacy). Chrome and Twitch operate their own services independently.

## Use and sharing

Yap uses the data described here to provide and maintain translation. The developer does not sell user data, use it for advertising or credit decisions, or receive your diagnostics automatically. When requesting support, leave out private information and logs from older versions.

Yap complies with the [Chrome Web Store User Data Policy, including its Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/limited-use), when handling information obtained through Google APIs. The developer does not receive or use translation content to train models. Only the optional on-device training described above uses examples you explicitly provide.

## Contact

Use the developer contact on the Chrome Web Store listing for your edition or visit [Yap’s Chrome Web Store listing](https://chromewebstore.google.com/detail/oglcojelbpihofljlmlanmipoaldikbn). For security concerns, [report privately on GitHub](https://github.com/Eweyhen/Yap/security/advisories/new). GitHub and the repository maintainers receive what you submit. Do not include private messages, learned files or account credentials.

Yap is an independent extension. It is not affiliated with or endorsed by Twitch.
