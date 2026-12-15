# card-sync

Verify that every photo on a camera SD card is safely in its local shoot folder and in the matching Adobe Lightroom Classic catalogue, copy across anything that is missing, and only then erase the card.

It was written for a tethered studio workflow. When the tether drops, the camera keeps writing to the card, so some frames never reach Lightroom. Before reformatting a card for the next shoot, you need to know that nothing on it exists only there.

## Requirements

- macOS (uses `sips`, `cmp` and `diskutil`)
- The system Python 3 (`/usr/bin/python3`); standard library only
- Lightroom Classic catalogues stored per subject, in the layout below

## Folder layout

```
~/Pictures/models/<handle>/<handle>.lrcat          one catalogue per subject
~/Pictures/models/<handle>/<YYYY>/<Month>/<D>/     one folder per shoot day
```

The day folder may be written as `2` or `02`. Override the root with `CARD_SYNC_MODELS`.

## How a shot is judged safe

1. **Exact match.** The MD5 of the card file equals that of a file in a shoot folder for the same day.
2. **Same image.** Tethered transfers sometimes differ from the card copy by a few hundred bytes of non-image data. A card file and a local file with the same size and a timestamp within 3 seconds count as the same shot when `sips` decodes both to byte-identical TIFFs.
3. **Catalogued.** The local copy is referenced by a `.lrcat` in that subject's folder. Catalogues are opened read-only, so the check is safe while Lightroom is running.

A card file can also be excluded on purpose (a test frame, for example). Exclusions are recorded by hash in `~/.config/card-sync/excluded.tsv`.

## Usage

```bash
card-sync                      # check only
card-sync --consolidate        # copy missing shots into their shoot folders
card-sync --assign 2026-12-20=handle --consolidate
                               # shots from a day with no folder go under models/handle
card-sync --exclude _GO_1234.CR3 --note "flash test"
card-sync --format             # erase the card, only once everything is safe
```

A missing shot is copied into the shoot folder that holds the shot nearest to it in time, as long as that shot is within 45 minutes. It keeps its camera filename, so it cannot clash with renamed imports. Each copy is hashed again after copying.

`card-sync` does not import into Lightroom, because writing to a catalogue outside Lightroom is unsafe. When copies are not yet catalogued, it names the catalogue and folder; open them in Lightroom and run **Library > Synchronize Folder**.

The exit status is 0 only when the card is safe to format.

### Formatting

`--format` runs only after a clean check. It asks you to type the volume name, then erases the card as exFAT with the same name and ejects it. Formatting again in the camera is still recommended, since that sets the card up exactly as the camera expects.

Videos (`.MP4`, `.MOV`, `.CRM`) are not copied. They block formatting until you copy them yourself or exclude them.

## Typical routine

```bash
card-sync --consolidate
# Synchronize Folder in Lightroom for anything it lists
card-sync && card-sync --format
```

## Licence

MIT
