# Security policy for Yap and Yap Lite

**[Report a vulnerability privately on GitHub](https://github.com/Eweyhen/Yap/security/advisories/new)**

Sign in to GitHub to send a confidential report to the maintainers. Please keep security details out of public issues, pull requests and Twitch chat.

## What this covers

Reports are welcome for both Chrome extensions, the Yap Windows installer and desktop companion, and the way either edition downloads or updates models. If you noticed a problem on an older version, include that version even if you cannot check the latest release.

This includes tab audio capture, Twitch page and draft access, local browser storage, communication with the Windows companion, translation suggestions and on-device learning. A report can also cover unexpected data sharing or incomplete deletion of local data.

## Identify your build

- [Full Yap 0.8.0](https://github.com/Eweyhen/Yap/releases/tag/v0.8.0) updates both the Chrome extension and Windows companion. The earlier v0.8.0-preview can display the same version. Include the release tag and whether you updated both files.
- [Yap Lite 0.6.5](https://github.com/Eweyhen/Yap/releases/tag/v0.6.5-lite) runs inside Chrome. It does not require a Windows installer.
- For GitHub downloads, compare the SHA-256 of each file with its release notes. If it differs, do not run or load that file. The Windows installer is unsigned. A matching checksum alone does not verify the publisher’s identity.

## What to include

- Which edition and version you used, where you installed it from, and your Chrome and operating system versions.
- What you were doing, what you expected, what happened and who could be affected.
- If helpful, a short example with invented data or a redacted screenshot.

Please leave out passwords, cookies, tokens, private messages, audio recordings, training examples, learned weights, hashed features and unedited logs. Learned files can reveal information about your examples. Do not upload your browser profile or model folders. Only share information you have permission to disclose.

## What happens next

Use the private GitHub report for follow-up questions and updates. Please coordinate public disclosure with the maintainer so affected users have time to update. Check [GitHub releases](https://github.com/Eweyhen/Yap/releases) for fixes.

For ordinary bugs or feature requests, use [GitHub Issues](https://github.com/Eweyhen/Yap/issues). If you are unsure whether a problem affects security, use the private form first.
