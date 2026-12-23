# Security policy for Yap and Yap Lite

**[Report a vulnerability privately on GitHub](https://github.com/Eweyhen/Yap/security/advisories/new)**

Sign in to GitHub to send a confidential report to the maintainers. Please keep security details out of public issues, pull requests and Twitch chat.

## What this covers

Reports are welcome for both Chrome extensions, the Yap Windows installer and desktop companion, and the way either edition downloads or updates models. If you noticed a problem on an older version, include that version even if you cannot check the latest release.

This includes tab audio capture, Twitch page and draft access, local browser storage, communication with the Windows companion, translation suggestions and on-device learning. A report can also cover unexpected data sharing or incomplete deletion of local data.

## Identify your build

- [Full Yap 0.10.1](https://github.com/Eweyhen/Yap/releases/tag/v0.10.1) uses the [0.10.1 Windows companion](https://github.com/Eweyhen/Yap/releases/tag/v0.10.1). Include both versions when reporting a problem. Never attach learned files.
- [Yap Lite 0.6.13](https://github.com/Eweyhen/Yap/releases/tag/v0.6.13-lite) runs inside Chrome. It does not require a Windows installer.
- For GitHub downloads, compare the SHA-256 of each file with its release notes. If it differs, do not run or load that file. The Windows installer is unsigned. A matching checksum alone does not verify the publisher’s identity.

Please report unexpected capture before Start, background activity after Stop or unexpected network traffic privately. For GitHub previews, use the current matching extension and companion. [Release checksums](CHANGELOG.md) are listed by edition.

## Full Yap app updates

The Windows updater uses HTTPS and restricts redirects to GitHub release hosts. It verifies an RSA-SHA256 signature against the public key embedded in the companion, checks the release edition, runtime compatibility and version, then checks the package length and SHA-256 before applying managed files. The signed manifest covers the update archive. The standalone Windows installer remains unsigned. Save drafts and keep backups before upgrading.

Automatic app checks can run without Twitch open. Switch them off in **Settings → Updates** to check manually. Report unexpected file replacements, unexplained verification failures or changes to training data through private reporting. Include the installed version and the visible error. Omit local paths and private files.

## Cloud translation and credentials

Both editions default to on-device translation. Report unexpected requests, consent problems, or exposure of text or keys privately. Identify the provider and affected feature using invented text. Omit API keys, request URLs, headers, passphrases and browser storage. If a key may have leaked, revoke it at the provider, then use **Forget API key** in Yap.

Only grant access to translation endpoints you trust. A connection test sends a sample and any required key to that provider. MyMemory includes translated input in the HTTPS request URL, which may appear in logs. Active credentials are available to the extension during the session. Remembered connections use AES-GCM with a passphrase-derived key. Encryption cannot protect an unlocked session from software controlling your computer. See the [privacy policy](PRIVACY.md).

## Model integrity and local data

The 0.10.1 Windows companion protects stored learning with current-user Windows DPAPI. Software running under the same account may still access it. Model checks verify existing downloads. Older offline speech installations acquire verification records at the next successful online check.

Lite 0.6.13 verifies downloaded files against pinned SHA-256 values and rechecks each file on first use after seven days. Routine startup checks may miss same-size damage between full checks. Stop translation and use **Settings → Check for missing files** to verify immediately. If verification repeatedly fails, stop using the affected model and report the error privately.

## Preloading and Auto suggestions

Pre-caching is optional and local. It can read visible public text before translation is turned on. Release local resources before updating the companion. Only approve a language prompt you recognize. An enable prompt for a bundled language never requires a password, payment or external installer. See [data handling and controls](PRIVACY.md).

## What to include

- Which edition and version you used, where you installed it from, and your Chrome and operating system versions.
- What you were doing, what you expected, what happened and who could be affected.
- If helpful, a short example with invented data or a redacted screenshot.

Please leave out passwords, cookies, tokens, private messages, audio recordings, training examples, learned weights, hashed features and unedited logs. Learned files can reveal information about your examples. Do not upload your browser profile or model folders. Only share information you have permission to disclose.

## What happens next

Use the private GitHub report for follow-up questions and updates. Please coordinate public disclosure with the maintainer so affected users have time to update. Check [GitHub releases](https://github.com/Eweyhen/Yap/releases) for fixes.

For ordinary bugs or feature requests, use [GitHub Issues](https://github.com/Eweyhen/Yap/issues). If you are unsure whether a problem affects security, use the private form first.
