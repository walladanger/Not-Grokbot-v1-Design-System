# Gaps

Nothing was invented to fill these. Each one is missing from the source or could not be collected.

## Missing from the source

- **Shadow tokens:** none. The code uses Tailwind's `shadow-xs`, `shadow-sm`, `shadow-md` and `shadow-lg`.
- **Motion tokens:** none. The preview lists the durations, easings and springs found in the code.
- **Spacing tokens:** none. The app uses Tailwind's 4px scale.
- **Light theme surfaces:** `card` and `muted` are darker than `background`, the reverse of dark. The source's `DESIGN.md` lists this as undecided.
- **App fonts:** none. The app uses system fonts. Aeonik is only shipped with the marketing site.
- **Editable artwork:** no Figma, Photoshop or 3D files. The only layered source is the app icon's `icon.json` and its PNG.

## Not collected

- **Other companies' material:** 89 files were left out because this repository is public: 58 website screenshots, 26 logos, 4 store and Product Hunt badges and the Aeonik font. `manifest.csv` lists each one with `copied` set to `no`, its source path and commit.
- **Marketing pages:** most moved to a private repository on 2026-11-17 (commit 1bbe6e0bfc). Only versions before that are here.
- **App store screenshots:** none were found in the source.
- **Forks:** pull requests that exist only in contributors' forks were not searched.
- **Web addresses:** none were given.
- **SF Symbols:** they belong to Apple, so they are listed by name in `design-system/tokens/icons.ts`.

## Not previewed

- Mobile and Exact components can't run in a web page. The mobile code is included, but the preview shows only its tokens.
- `design-system/source` is for reference. It isn't a standalone package and won't build without the rest of the source repository.

## Unclear rights

- The source doesn't say who made its illustrations, avatar samples, wallpaper or call sounds.
- `avatar-custom/pixar.webp` is named after a company that may object to the use of its name.
