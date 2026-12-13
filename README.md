# XL Vision / XE Vision firmware 7F

SD card firmware for the XL Vision and XE Vision HDMI boards for Atari 8-bit computers.
Use it to make a new SD card or to update an older card.

## Which file

| Your board | Your Atari's video | Download | Start screen reads |
|---|---|---|---|
| XL Vision (800XL) | NTSC | `XLVision-7F-NTSC.zip` | kernel 7F |
| XL Vision (800XL) | PAL | `XLVision-7F-PAL.zip` | kernel 7F PAL |
| XE Vision (130XE / 65XE) | NTSC | `XEVision-7F-XE-NTSC.zip` | kernel 7F XE |
| XE Vision (130XE / 65XE) | PAL | `XEVision-7F-XE-PAL.zip` | kernel 7F XE PAL |

## How to install

1. Use a microSD card formatted FAT or FAT32.
2. Unzip the download.
3. Copy every file inside the `sdcard` folder onto the card, replacing what is there.
   Copy the files themselves, not the folder.
4. Put the card in the board and switch on. The start screen shows the version.

Updating an older card replaces your saved settings with the defaults.

## New in 7F

- Genlock: a menu line that locks the HDMI picture to the Atari's own frame rate.
  It is off as shipped. Switch it on in the menu and choose Save to keep it.
  If your monitor shows no picture with Genlock on, switch the power off and on again:
  the setting is not kept until you Save.
- The artifact colour hue is now saved for every hue.
