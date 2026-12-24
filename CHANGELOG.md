# Changelog

Each version of the vault is a GitHub release with two archives: `Chemistry-Lab-Notebook-<version>.zip`, the whole vault for a new start, and `Plugins-update-<version>.zip`, the notebook's own plugins without their settings for updating an existing vault (see [docs/updating.md](docs/updating.md)).

## Unreleased

- Left ribbon (Commander): a hard-drive button runs **Back up journal (HTML)** of ELN Archive Export, for a backup without waiting for the reminder. Welcome note and Vault Components mention it.
- Reaction Structure Search 1.9.16: its sources are written as ES modules (`import` instead of `require()`), for the Obsidian community directory; search, the index and the ORD and PubChem exports are unchanged.
- CDX Scheme Image 1.8.17: its sources are written as ES modules (`import` instead of `require()`), for the Obsidian community directory; pictures, fields and notes are unchanged.
- README, NOTICE, Vault Components and the plugin READMEs: the former names of CDX Scheme Image, Kanban Day Planner and TLC Photo Inbox are no longer mentioned.

## v1.1 — 2026-12-12

All the notebook's own plugins are now in Obsidian's community plugin directory, each with its own GitHub repository; in a vault they update in *Settings → Community plugins → Check for updates*.

- **Download:** `Chemistry-Lab-Notebook-v1.1.zip` is the whole vault for a new start (see *Installation* in the [README](https://github.com/Paivel/chemistry-lab-notebook-for-obsidian#readme)); `Plugins-update-v1.1.zip` holds the notebook's own plugins without their settings, for updating an existing vault without the directory and for Chronology Custom, which is not in it ([how to update](https://github.com/Paivel/chemistry-lab-notebook-for-obsidian/blob/v1.1/docs/updating.md)).
- **Described in:** Sakharov, P.; Gandelman, M. Chemistry Lab Notebook for Obsidian: An ELN for CDX and CDXML Reaction Files. *ChemRxiv* 2026. DOI: [10.26434/chemrxiv.15012303/v1](https://doi.org/10.26434/chemrxiv.15012303/v1).
- Plugins written for this notebook: CDX Scheme Image 1.8.16, Reaction Structure Search 1.9.15, Chemistry Word Report 1.2.6, Reactio Draw 0.12.1 (with Reactio Draw 1.17), TLC Photo Inbox 1.3.2, NMR Downloader 1.8.9, Template Guard 1.4.2, Kanban Day Planner 0.1.3, Open Files Directly 0.1.1 (off until the user turns it on), ELN Archive Export 1.7.3. Modified plugin: Chronology Custom 1.1.14-pavel.1 (unchanged). Third-party plugins: [THIRD_PARTY_LICENSES/SOURCES.md](https://github.com/Paivel/chemistry-lab-notebook-for-obsidian/blob/v1.1/THIRD_PARTY_LICENSES/SOURCES.md) (unchanged).

Changes since v1.0:

- Reactio Draw plugin 0.12.1 with Reactio Draw 1.17 (in 0.12.1 three of its libraries start with the page, for the Obsidian community directory; see THIRD_PARTY_LICENSES/SOURCES.md) (η bonds to metals, dative bonds, Figure for LaTeX, label font sizes).
- Chemistry Word Report 1.2.6: small code changes for the Obsidian community directory, including two removed Internet Explorer code paths in the bundled docx library (see THIRD_PARTY_LICENSES/SOURCES.md); reports are unchanged.
- CDX Scheme Image 1.8.16 and Reaction Structure Search 1.9.15: small code changes for the Obsidian community directory; pictures, search and exports are unchanged. Both are described as working with .cdx and .cdxml files (Reactio Draw, ChemDraw).
- Kanban Day Planner 0.1.3: small code and style changes for the Obsidian community directory; the board and the Today panel look and work as before.
- TLC Photo Inbox 1.3.2: small code changes for the Obsidian community directory; the bot and the TLC table work as before.
- NMR Downloader 1.8.9: small code changes for the Obsidian community directory; downloads and opening the spectra work as before.
- Open Files Directly 0.1.1 (off unless turned on): a small code change for the Obsidian community directory; links open as before.
- Template Guard 1.4.2: small code changes after its review in the Obsidian community directory, where it is now published; nothing changes for the user.
- ELN Archive Export 1.7.3: prepared for the Obsidian community directory (styles in `styles.css`, no HTML written from text, Node modules loaded once, window timers); archives unchanged.
- README and `docs/updating.md`: link to the latest release.
- Welcome note, Vault Components, NOTICE, the NMR Downloader and Template Guard guides and the plugin READMEs: the plugins are in Obsidian's community plugin directory (links), update and install from there, source code in each plugin's GitHub repository; reaction files described as `.cdx`/`.cdxml` from Reactio Draw or ChemDraw; Reactio Draw 1.17 is included with one change (not "unchanged").
- README, docs/updating.md: all the notebook's own plugins are in Obsidian's community plugin directory and update from there (only Chronology Custom from the Plugins-update archive); for a new notebook download the whole vault. README links each own plugin to its directory page and its GitHub repository.

## v1.0 — 2026-12-05

First public release.

- **Download:** `Chemistry-Lab-Notebook-v1.0.zip` is the whole vault for a new start (see *Installation* in the [README](https://github.com/Paivel/chemistry-lab-notebook-for-obsidian#readme)); `Plugins-update-v1.0.zip` holds the notebook's own plugins without their settings, for updating an existing vault ([how to update](https://github.com/Paivel/chemistry-lab-notebook-for-obsidian/blob/v1.0/docs/updating.md)).
- **Described in:** Sakharov, P.; Gandelman, M. Chemistry Lab Notebook for Obsidian: An ELN for CDX and CDXML Reaction Files. *ChemRxiv* 2026. DOI: [10.26434/chemrxiv.15012303/v1](https://doi.org/10.26434/chemrxiv.15012303/v1).
- Plugins written for this notebook: CDX Scheme Image 1.8.14, Reaction Structure Search 1.9.10, Chemistry Word Report 1.2.4, Reactio Draw 0.11.0 (with Reactio Draw 1.16), TLC Photo Inbox 1.3.1, NMR Downloader 1.8.8, Template Guard 1.4.1, Kanban Day Planner 0.1.1, Open Files Directly 0.1.0 (off until the user turns it on), ELN Archive Export 1.7.1 (HTML archive of the journal and the monthly backup reminder).
- Reminder (backup reminder before ELN Archive Export) is off in the downloaded vault; the note `Stat/Reminder.md` stays as an example. Webpage HTML Export was removed (ELN Archive Export replaces it).
- Modified plugin: Chronology Custom 1.1.14-pavel.1.
- Third-party plugins and their versions: [THIRD_PARTY_LICENSES/SOURCES.md](https://github.com/Paivel/chemistry-lab-notebook-for-obsidian/blob/v1.0/THIRD_PARTY_LICENSES/SOURCES.md).
