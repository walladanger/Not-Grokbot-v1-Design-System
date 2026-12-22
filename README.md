# Rakazo design system and archive

Extracted from [elie222/rakazo](https://github.com/elie222/rakazo) at commit `668a5a5cdd` on 2026-12-22.

| Path | What it holds |
| --- | --- |
| [`design-system/`](design-system) | What the app uses. Open `index.html` to preview it. |
| [`archive/`](archive) | Backup and inspiration only. Never part of the app or design system. Open `index.html` for the gallery. |
| [`manifest.csv`](manifest.csv) | Every file, where it came from, whether it was copied, whether it is in use and any licensing flag. |
| [`GAPS.md`](GAPS.md) | What is missing or could not be collected. |

Download the repository and open either `index.html` in a browser. Neither needs a server.

## Inside `design-system`

- `tokens/`: the original token files, and `tokens.json` with every value resolved
- `source/`: component, avatar and style code at its original paths
- `icons/`, `images/`, `sounds/`: assets grouped by app, plus the Lucide icons the app uses
- `previews/`: screenshots of the chat screens
- `docs/`: the source's own design guidance

## License and rights

The source is licensed under Apache 2.0. Its [LICENSE](LICENSE) and [NOTICE](NOTICE) are included, and files under `source/` and the original assets are unmodified copies. Bundled packages are listed in [THIRD-PARTY.md](THIRD-PARTY.md).

Apache 2.0 does not grant rights to the Rakazo name, logo or mascot as trademarks. 89 files that belong to other companies were not copied: the Aeonik font, company logos, website screenshots and store badges. The manifest lists where each one is in the source. Some images here have no documented creator, and the sign-in button code draws other companies' logos. Check `licensing_flag` in the manifest before you reuse a file.
