# Lost Heroes 2 — English & Spanish Fan Translation

[Release 0.7.1-D14](https://github.com/gabalva98-hub/Lost-Heroes-II-Premium-Edition-English-Spanish-Fan-Translation-AI-Assisted/releases/tag/0.7.1-D14) · [All project updates](https://github.com/gabalva98-hub/My-projects-status)

[Download Lost_Heroes_2_0.7.1_D14_TEST.zip](https://github.com/gabalva98-hub/Lost-Heroes-II-Premium-Edition-English-Spanish-Fan-Translation-AI-Assisted/releases/download/0.7.1-D14/Lost_Heroes_2_0.7.1_D14_TEST.zip)

**IMPORTANT: Use the original, unmodified Japanese Premium Edition base game, without official game updates. Do not select an update CIA as the game input. Compatibility with official game updates has not been verified.**

[Español](README_ES.md)

An unofficial, free English and Latin American Spanish fan translation of **Lost Heroes 2: Premium Edition** for **Nintendo 3DS**, presented by **Gyasuke**.

**AI-assisted project:** This project makes use of artificial intelligence (AI) in translation, editorial and terminology review, ROM hacking, and tool development. The use of AI is disclosed for transparency. The translation remains under review, and community testing and feedback help identify and correct errors.

The translation is distributed through an **offline HTML patcher**. The game is not included: you must provide your own original game dump from the supported Japanese edition.

**IMPORTANT — Browser compatibility:** The HTML patcher may not work correctly in some browsers, such as **Brave**. To avoid patching issues, the latest version of **Microsoft Edge or Google Chrome** is strongly recommended.

**Version:** 0.7.1  
**Release:** 0.7.1-D14 · Updated patcher with experimental DLC support  
**Supported edition:** Japanese Premium Edition — **0004000000146C00**  
**Translation languages:** English and Latin American Spanish  
**Patcher interface languages:** English and Spanish, independent of the selected game language.

**Required file:** an original, decrypted Japanese Premium Edition game image in CIA, 3DS, CCI or CXI format. Encrypted and previously patched game images are not supported.

## Screenshots

Actual screenshots of the Premium 0.7.1 build (emulator option) running in Azahar 2126.2 at native resolution. The dialogue screenshots show matching scenes in both languages.

| English | Latin American Spanish |
| --- | --- |
| ![Title EN](screenshots/lh2-title-en.png) | ![Title ES](screenshots/lh2-title-es.png) |
| ![Main menu EN](screenshots/lh2-menu-en.png) | ![Main menu ES](screenshots/lh2-menu-es.png) |
| ![Prologue EN](screenshots/lh2-story1-en.png) | ![Prologue ES](screenshots/lh2-story1-es.png) |
| ![Story dialogue EN](screenshots/lh2-story2-en.png) | ![Story dialogue ES](screenshots/lh2-story2-es.png) |

## What's included

- English and Spanish translations of all 47,729 extracted main-story dialogue records per language.
- English and Spanish translations of 2,581 additional dialogue records per language, covering optional base conversations and side missions.
- Translated skills, attacks, items, equipment, mission objectives, descriptions, menus, and other interface text. Proper names of heroes, villains, and units use consistent English designations in both languages.
- Translated Japanese interface graphics and adjustments to text layout.
- Redesigned small Latin bitmap font for improved legibility, with refined strokes and spacing, and support for Latin American Spanish characters.
- Script-wide layout review covering 875 event text banks and 61,492 records per language, with a conservative 330-pixel line-width limit and preservation of dynamic text controls.
- Compact item and material names, adjusted material descriptions, reserve-task labels, database graphics, and translated cube and area labels.
- Additional subtitles for selected Kamen Rider transformation sequences, device announcements, and special attacks during story events. These include voice effects that were not subtitled in the original Japanese game.
- Additional subtitles for selected transformation announcements from the Ultraman series.
- Fixes for crashes involving skill and enemy-name text, along with shorter names and descriptions to prevent text from overflowing its intended space.
- Experimental English and Spanish translations of the included Hero Senki bonus game (H63), now included in both patcher modes.
- A standalone HTML patcher with both translations included. The rebuilt game retains the original input file format.
- Local processing: your game is not uploaded to a server.

The additional Rider subtitles preserve the original spoken device terminology in both languages. Some of the newly subtitled story sequences require pressing A to continue, just like regular dialogue. Combat animation voice effects retain their original behavior to avoid introducing stability or synchronization problems.

**The translation remains under review.** The extracted main-story dialogue and the identified optional conversation banks are translated, but not every scene, interface, graphic, or gameplay variation has received final in-game verification.

## Included bonus game: Hero Senki

Both Lost Heroes 2 and the included SNES game Hero Senki are translated in every build. The patcher offers two target-platform modes: Nintendo 3DS (real hardware) and emulator (restart fix). Both support English and Latin American Spanish. Hero Senki remains experimental.

The Hero Senki translation includes 2,367 identified main dialogue records per language, translated menus and 19 graphical battle command buttons, shortened party names, and a redesigned title logo with localized subtitles (Project Olympus / Proyecto Olimpo). Some graphics, map labels and combat text layout still require review. The original Japanese credits are intentionally left unchanged in both games.

## What's new in 0.7.1

- Translated Hero Senki title logo and its animated subtitle variants in both languages.
- Added an emulator compatibility fix for the restart that can occur when selecting Hero Senki, including on the unmodified Japanese game. The fix keeps both games accessible from the original menu; it does not force a direct boot into Hero Senki.
- Simplified the patcher to two platform choices. Both always translate both games, and the real-hardware mode retains the original launch behavior.

### Choosing a platform

- **Both games — Nintendo 3DS (real hardware):** original launch behavior, intended for a real console with compatible CFW.
- **Both games — Emulator (restart fix):** uses a temporary, single-use marker on the virtual SD card to preserve the intended destination across the game's internal restart. Keep virtual SD enabled. No emulator modification is required. If the emulator is closed between creation and consumption of the marker, Hero Senki may open once at the next launch. The fix does not directly modify save files.

## Installation

1. Back up your original game and save data.
2. Open **Lost_Heroes_2_0.7.1_D14_TEST.html** in an up-to-date compatible browser on a computer or Android device. Chrome or Edge on a computer is recommended if your mobile browser runs out of memory.
3. Select your original, decrypted Japanese **Lost Heroes 2: Premium Edition** game image. The patcher accepts CIA, 3DS, CCI, and CXI files. Do not select a ZIP archive, an encrypted game, or an already patched copy.
4. Choose **English** or **Latin American Spanish** under **Game translation language**. **Interface language** only changes the patcher's own text. You can use **Check original game** to verify the selected file before proceeding.
5. Choose the target platform: **Nintendo 3DS (real hardware)** or **Emulator (restart fix)**. Both games are translated in the selected language. If using the emulator mode, enable virtual SD before starting the game.
6. Select **Rebuild translated game** and wait for the process to finish. Keep the browser open and allow enough free memory and storage for the original game and rebuilt file.
7. Download the resulting game image. The output uses the same file format as your original input.
8. To play on a real Nintendo 3DS, use a compatible custom firmware setup and install the rebuilt CIA with a compatible title installer. For other supported image formats, use a compatible loader or emulator. Remove any earlier Lost Heroes 2 mods that could conflict with the translation.

**Important:** always start with the original Japanese game, never a previously patched image. This release is cumulative; no previous patch is required. Back up your save before replacing an existing installation.

## Optional D14 DLC (experimental)

In section 5, select your original decrypted Japanese DLC v0.2.0 CIA (`0004008C00134300`). Choose English or Spanish independently and save the output CIA. Install it alongside the translated game. The patcher checks internal resources across seven contents and accepts variations in decryption metadata. Two copies were tested in both languages. In-game testing remains pending.

## Compatibility and testing

**Gameplay testing during development was carried out on a real Nintendo 3DS.**

The patcher supports the Japanese Premium Edition, title ID **0004000000146C00**. It is not prepared for other editions or title IDs. Modified game images require a compatible environment; the patch does not provide custom firmware or installation tools.

The main-game translation passed native reconstruction and integrity checks for 4,991 internal files per language. The 0.7.1 emulator fix was tested in **Azahar 2126.2 (Linux), Spanish, CXI**: launch Lost Heroes 2, select Hero Senki, return to Lost Heroes 2 and re-enter Hero Senki, without a debugger. The new title logo was also checked in the emulator. The internal restart still occurs, but the correct game opens afterward.

The emulator fix has not been verified on real hardware, in English gameplay, with installed CIA files, or for save/load. Other emulator versions and formats are not guaranteed. File checks do not replace a complete gameplay review; not every scene, battle combination or newly subtitled event has been tested individually.

## Known limitations and bug reports

- Unidentified or unreviewed text and graphics may still appear in Japanese. The original Japanese credits are intentionally outside the translation scope.
- Translation errors, inconsistent terminology, clipped text, or alignment issues may remain.
- Additional subtitles cover selected story events only. Unsubtitled device announcements during battle animations remain unchanged.
- Hero Senki is an included experimental translation, not a completed translation in this release. Some battle text, graphics, and map labels may require further adjustments.

When reporting a problem, include the patch version, selected platform mode, emulator/version or console, input format, selected language, affected mission, event or screen, and steps to reproduce it. A screenshot or short video helps identify the issue. Back up your save before attempting to reproduce a bug.

**Do not include game files or BIOS files in bug reports.**

## Credits

**Project presentation and coordination:** Gyasuke.

## Distribution

This is an **unofficial, non-commercial fan translation**. It is not affiliated with or endorsed by Bandai Namco or any original rights holder. The game, characters, music, and trademarks belong to their respective owners.

**The patch is free. It must not be sold or placed behind a paywall. If you paid for it, you were scammed; the project does not authorize anyone to charge for this patch.**

No game copies, BIOS files, or original executables are distributed. You must provide your own original game dump.

---

Thank you for playing Lost Heroes 2 in English or Spanish!
