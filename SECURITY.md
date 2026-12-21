# Security policy for Yap and Yap Lite

**[Report a vulnerability privately on GitHub](https://github.com/Eweyhen/Yap/security/advisories/new)**

Sign in to GitHub to send a confidential report to the maintainers. Please keep security details out of public issues, pull requests and Twitch chat.

## What this covers

Reports are welcome for both Chrome extensions, the Yap Windows installer and desktop companion, and the way either edition downloads or updates models. If you noticed a problem on an older version, include that version even if you cannot check the latest release.

This includes tab audio capture, Twitch page and draft access, local browser storage, communication with the Windows companion, translation suggestions and on-device learning. A report can also cover unexpected data sharing or incomplete deletion of local data.

## Identify your build

- [Full Yap 0.8.1](https://github.com/Eweyhen/Yap/releases/tag/v0.8.1) updates both the Chrome extension and Windows companion. Install both under the same Windows account. Report migration or decryption failures without attaching your learning files. Include the release tag and whether you updated both files.
- [Yap Lite 0.6.6](https://github.com/Eweyhen/Yap/releases/tag/v0.6.6-lite) runs inside Chrome. It does not require a Windows installer.
- For GitHub downloads, compare the SHA-256 of each file with its release notes. If it differs, do not run or load that file. The Windows installer is unsigned. A matching checksum alone does not verify the publisher’s identity.

## Model integrity and local data

Full Yap 0.8.1 protects stored learning with current-user Windows DPAPI. Software running under the same account may still access it. Model checks verify existing downloads. Older offline speech installations acquire verification records at the next successful online check.

Lite 0.6.6 verifies downloaded files against pinned SHA-256 values and rechecks each file on first use after seven days. Routine startup checks may miss same-size damage between full checks. Stop translation and use **Settings → Check for missing files** to verify immediately. If verification repeatedly fails, stop using the affected model and report the error privately.

## What to include

- Which edition and version you used, where you installed it from, and your Chrome and operating system versions.
- What you were doing, what you expected, what happened and who could be affected.
- If helpful, a short example with invented data or a redacted screenshot.

Please leave out passwords, cookies, tokens, private messages, audio recordings, training examples, learned weights, hashed features and unedited logs. Learned files can reveal information about your examples. Do not upload your browser profile or model folders. Only share information you have permission to disclose.

## What happens next

Use the private GitHub report for follow-up questions and updates. Please coordinate public disclosure with the maintainer so affected users have time to update. Check [GitHub releases](https://github.com/Eweyhen/Yap/releases) for fixes.

For ordinary bugs or feature requests, use [GitHub Issues](https://github.com/Eweyhen/Yap/issues). If you are unsure whether a problem affects security, use the private form first.
