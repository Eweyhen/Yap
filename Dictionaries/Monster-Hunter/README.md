# Monster Hunter dictionary for YAP

[Browse the Japanese–English dictionary](monster-hunter-ja-en-v1.tsv) · [Download the TSV](https://raw.githubusercontent.com/Eweyhen/Yap/main/Dictionaries/Monster-Hunter/monster-hunter-ja-en-v1.tsv)

**Version 1** covers Monster Hunter Wilds. It includes 1,036 entries, with 55 monsters, 773 items, 178 skills, 14 weapon types, nine locations and seven additional names and abbreviations. The tab-separated file is about 41 KB.

## Can I use it now?

Anyone can search the table on GitHub or open the downloaded file in a spreadsheet. If the download opens as text, use Save As and keep the .tsv extension. Select UTF-8 and Tab if your spreadsheet asks.

**Full YAP 0.11.0 and YAP Lite 0.7.0 do not have the importer.** The instructions below apply to builds with **Game dictionaries** in Settings. The dictionary is optional. It does not install an extension, update a model or replace personal training.

## In a compatible build

1. Open **Settings → Game dictionaries** in YAP or YAP Lite.
2. Select **Download & install** to fetch the file from GitHub. Alternatively, use **Import TSV** and select the original file downloaded above.
3. Look for **1,036 verified entries**. Save any unsent message and refresh Twitch.
4. Open a Monster Hunter stream with Japanese and English selected. Try searching the dictionary for 鎧玉 (Armor Sphere), 王アルシュ (Arch-Tempered Arkveld) or Rathian (リオレイア).

The pack works locally in either direction. Recognition depends on the Twitch category. It covers standalone names and selected short phrases in captions, chat, drafts and channel text. Longer sentences still depend on translation quality. Aliases can share a meaning, so translating back can produce the longer name. Review drafts before sending.

The importer checks the file against a built-in SHA-256 digest. A modified or mismatched file will be rejected. To uninstall, choose **Remove** on the dictionary page and refresh Twitch.

Downloading contacts GitHub. The dictionary download does not send chat, subtitles or drafts. Your existing cloud translation preferences are separate.

## Source and licensing

This is an unofficial community glossary. It is not affiliated with or endorsed by Capcom. Monster Hunter and its game terminology belong to their respective owners.

The Japanese and English label pairs for monsters, items, skills and locations are drawn from the [MHDB Wilds data project by LartTyler and contributors](https://github.com/LartTyler/mhdb-wilds-data/tree/c15e8c5488a17b4bcd2c6d5efaacbce68303f8d0/output/merged). The sources are Monsters.json, Item.json, Skill.json and Stage.json. The YAP adaptation selects names, filters ambiguous duplicates, adds weapon and shorthand entries and supplies an editable TSV. No artwork, game files or descriptive passages are included.

The dictionary compilation is distributed under the [GNU GPL version 3](LICENSE), following the source project. The TSV itself is the editable source. This license applies to the dictionary compilation and does not grant rights in third-party trademarks or game assets.

SHA-256 for the original UTF-8 file with LF line endings

`23c09a77b07c157ab590e1b4cc783e055a14539f75472aea202fbd235ecb3431`

[Suggest a correction](https://github.com/Eweyhen/Yap/issues). Please include the term and its in-game meaning. Leave out private messages and identifying details.
