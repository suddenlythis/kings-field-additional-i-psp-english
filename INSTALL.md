# Installing the King's Field Additional I English translation (v1.0.4)

The download contains only the changes to the game's disc image, not the game. You need your own
disc image of King's Field Additional I (Japan, Asia), the Redump dump.

## What you need

- The Redump dump of **King's Field Additional I (Japan, Asia)** (product code ULJS-00070, also
  listed as UCAS-40100) as an `.iso` file. It must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `King's Field - Additional I (Japan, Asia).iso` | 809,369,600 bytes | `0955d3e00ee2f89862e546492750f7fdf9503fae` |

  With any other file the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. The download does not include
  a patching program.
- A PSP emulator such as PPSSPP, or a PSP that can run disc images.

## What is in the zip

| File | What it is |
|---|---|
| `KingsFieldAdditionalI-EN-v1.0.4.xdelta` | The patch, for the `.iso` |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `King's Field - Additional I (Japan, Asia).iso`
2. XDelta patch = `KingsFieldAdditionalI-EN-v1.0.4.xdelta`
3. Tick Backup original file in the settings, then Apply patch.

### With the command line

```
xdelta3 -d -B 1073741824 -s "King's Field - Additional I (Japan, Asia).iso" KingsFieldAdditionalI-EN-v1.0.4.xdelta "King's Field - Additional I (English).iso"
```

The `-B` option is needed because the image is large. Without it xdelta3 stops with an error.

### Check the result

The patched file is 809,369,600 bytes, the same size as the original, with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| Patched `.iso` | `908a61e2206ef0cb6b37fe561bead649611f2a04` |

## Updating from an earlier version

Each release patches the original Japanese disc image, not an image you have already patched.
To update, apply the new patch to your original `.iso` again and replace the old English image
with the result. Your saves are not affected.

## After patching

Open the patched `.iso` in your emulator, or copy it to your PSP.

The save and load screens are drawn by the PSP system, so they appear in the language your PSP or
emulator is set to. Saves made with the Japanese game keep working. Their location name in the save
list stays in Japanese until you save again.

After the ending, save the clear data. The English patch for King's Field Additional II can carry it
over with DATA CONVERT on its title screen.
