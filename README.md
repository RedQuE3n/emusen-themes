# emusen-themes

Themes for [EmuSen](https://github.com/RedQuE3n/EmuSen)'s big picture mode, every theme credited to its authors and kept
under its own licence.

Big picture reads ES-DE's theme format, so the themes here are ES-DE themes: ones made for EmuSen, and links to the
others in their authors' own repositories. None is bundled with the program.

## Layout

- `themes.json`: the index EmuSen's theme downloader reads. Each entry names the theme, its author, its repository, the
  branch and **the exact commit EmuSen offers**, its licence and where that was read, ES-DE's list fields (variants,
  colour schemes, aspect ratios, …), and links to its screenshots. `emusen` holds EmuSen's own verdict on the theme once
  it has been surveyed with EmuSen's loader, and is `null` until then.
- `upstream/<theme>/`: each theme as a git submodule, a link to its authors' repository at that commit. Nothing of a
  theme is copied here; it is downloaded from its authors. `git submodule update --init upstream/<theme>` fetches one.
- `themes/<theme>/`: a theme made for EmuSen, kept here in full with its own `LICENSE`.
- `packs/eclipse-console-art/`: curated high-resolution vertical gameplay slices (`640×1200` RGBA PNGs and `manifest.json`) for Eclipse's Console Selection monoliths, fetched cleanly by EmuSen into the player's media store.
- `ATTRIBUTION.md` lists every theme, its authors, its licence, and the commit linked.

The themes were first gathered from ES-DE's theme list (`gitlab.com/es-de/themes/themes-list`), whose `themes.json` this
index follows; the screenshots stay in that list's repository and are linked, not copied. Moving a theme to a newer
commit is a change to its submodule and its entry, made once the new commit has been checked.

## Compatibility

Each entry of `themes.json` carries an `emusen` object: how well EmuSen's big picture mode draws the theme, read from the
theme's XML at its pinned commit against the loader and the scene as they stood on the date given (`surveyed`, `loader`).
Images, fonts and sound are not read; the rating is about the layout, not the artwork.

| Rating | Meaning |
|---|---|
| `full` | every element and property the theme uses is drawn |
| `minor` | only cosmetic properties are missing; the theme reads and navigates correctly |
| `major` | something that matters is missing, such as video playback or a carousel type |
| `fails` | the loader would refuse the theme |

`missing` lists the `element.property` pairs the scene does not draw. `video.playback` stands for the video element itself,
which shows its still image until playback is built. The survey, its method and the work that would raise every theme to
`full` are in `EmuSen_BigPicture.md` §47 of the EmuSen manual. A rating is a snapshot: it is surveyed again when the
loader or scene changes.

## Licences

**Each theme is under its own licence**, in its folder, and that licence governs it alone. Many ES-DE themes are under
Creative Commons licences with a NonCommercial term (Art Book Next is CC BY-NC-SA 4.0): they are shared here unchanged,
with attribution, for non-commercial use, and are never relicensed. The collection's own files (this README, the
attribution list, any index or tool) are under the GNU General Public License, version 3 (`LICENSE`).
