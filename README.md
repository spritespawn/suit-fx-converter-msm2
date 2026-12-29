# Suit FX Converter by Mannie (Basic)

> **This is a tool that converts suit mods, not a suit itself.** It won't add a
> new costume on its own. You point it at suits you already have and it gives
> their fabric physics.

Give your suit mods real cloth motion. This tool converts Marvel's Spider-Man 2
suit mods so the fabric ripples, folds, and the muscles move as Spidey does.
Point it at a suit, convert, and install the result with Overstrike.

## Features

- Adds ripples, folds, and muscle movement to a suit's cloth, reacting to motion in game.
- Folds intensity control (0, 25, 50, 100) so you pick how strong the folds read.
- Works on standard suit mods, including custom and modded suits.
- Shareable presets: save your settings to a small file and hand it to a friend, or drop one someone sent you into the presets folder and load it.
- Stays out of the way: it only reads your game and your mods, and writes only inside its own folder. It never changes game files.

## Requirements

- Overstrike (mod manager, to install the converted suits).
- Mod Settings (the in-game settings framework the Suit FX Script runs through).
- Suit FX Script by Mannie (required for the physics to run in game). Install it alongside the converted suits.
- A PC copy of Marvel's Spider-Man 2.
- Converting a suit can use up to 6 GB of RAM while it runs.

## How to use

1. Close the game before you start.
2. Download and unzip.
3. Open the application.
4. Choose your game folder (the one with the game's .exe).
5. Select the suits you want to convert (modded suits included) and click Convert. The converted suit file lands in the tool's folder. Add that file to Overstrike along with the Suit FX Script.
6. **Most important:** close the converter first, wait 5 to 10 seconds, then click Install Mods in Overstrike.

## Good to know

- You only install the Suit FX Script once. It powers every converted suit, so you don't need a separate copy per suit.
- Keep the tool's folder together. The app needs the files next to it, so run it from its own folder rather than moving the .exe out on its own.
- Symbiote and fully armored suits are skipped. An armored suit with a jacket, hoodie, or cape gets the effects on that part.
- Animated suits are skipped unless you tick Convert anyway.
- After a game update, convert and reinstall again, since updates can break mods.
- Convert your suits from the originals with this build, and test the results before relying on them.
- IMPORTANT - Expect bugs with certain modded suits with unusual build types or proportions.

## Troubleshooting

- Effects not applying, or a crash on install: you almost certainly installed while the converter was still open. Close it, wait a few seconds, then Install Mods.
- Windows SmartScreen or your antivirus may warn about the app because it is a new, unsigned tool. Choose More info then Run anyway if you trust it.

## Is it safe?

The download is a self-contained app. To save you from installing Python, it
ships its own copy of the Python runtime plus the open-source libraries NumPy,
SciPy, and python-lz4, which is why it includes `.exe` files and is larger than
a typical mod. It only reads your game files and your mods, and writes a
converted suit into its own folder. It makes no network connections and changes
no system or game files. An unsigned tool like this can trip Windows SmartScreen
or a heuristic antivirus flag; that is a false positive from the packaging, not
a sign of anything harmful.

## AI disclosure

I built this tool myself over several months of design, testing, and
refinement. Getting the motion to look right meant countless hours studying how
cloth and muscle actually behave, poring over real physics and film clips frame
by frame, and carrying what I learned back into the tool. I used AI as a coding
assistant along the way to help write and debug parts of it, always under my
direction and to my own design. Every decision about how it works, and all of
the in-game testing and tuning, were mine. I review and stand behind what ships.

For clarity, there is no AI-generated art, audio, or suit assets in this mod.
The bundled open-source libraries are credited below.

## Credits and licenses

- Made by Mannie.
- Bundles Python, NumPy, SciPy, python-lz4, texture2ddecoder, three.js, and the
  Archivo Narrow and IBM Plex fonts. Their licenses are in the `LICENSES` folder
  inside the download, please keep it with the tool.
