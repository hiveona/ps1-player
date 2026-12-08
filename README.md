# ps1-player

A private web page for playing your own PlayStation 1 disc image on a phone.

## Play

1. Open `index.html` from wherever this page is hosted.
2. Tap **Choose game file** and pick your `.bin` file from the phone.
3. Turn the phone sideways. On-screen buttons appear automatically.

The game file is read inside the browser and is never uploaded. Saves are kept
in the browser (menu button, top right, for save states).

The on-screen buttons use PlayStation symbols (✕ ○ □ △, L1 L2 R1 R2).

## Modify the game

Edit your copy of the disc image with PS1 tools on a computer (for example
`mkpsxiso` / `dumpsxiso` to unpack and repack the disc, or a hex editor for
text), then load the modified `.bin` with the same page.

## What's inside

- `index.html`: the player page
- `emulatorjs/`: EmulatorJS 4.2.3 with the PCSX-ReARMed PS1 core, stored
  here so the page works without any outside CDN (GPL-3.0, see
  `emulatorjs/LICENSE`)

No game files are stored in this repository. This repo can be public: it only holds the player.
