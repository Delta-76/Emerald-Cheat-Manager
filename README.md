# Emerald Cheat Manager

A Windows desktop utility for managing the original Action Replay GBA cheat database through USB, designed for Pokémon Emerald (USA).

Import multiple Pokémon Maker V5 ARv3 code blocks, organize cheats, back up your device, and verify every byte after an upload. No separate Python installation is required.

## Download

Go to the repository's **Releases** page and download the Windows installer for v0.2.0 when it becomes available. The accompanying SHA-256 file lets you check that the download matches the published installer.

## Supported hardware

| Requirement | Supported configuration |
| --- | --- |
| Operating system | Windows x64 |
| Cheat device | Original Datel Action Replay GBA, firmware V3.2 |
| Game cartridge | Pokémon Emerald USA, game ID BPEE |
| USB device | GBA Link, VID 05FD / PID DAAE |
| Driver | WinUSB |

Other firmware revisions, game regions, and Action Replay models have not been tested.

## Features

- Read and back up the physical cheat database.
- Convert an existing multi-game database into an Emerald-only profile while preserving the original database backup.
- Import multiple complete Pokémon Maker V5 ARv3 blocks or manually supplied code pairs.
- Search, rename, edit and organize ordinary cheat entries in a local draft.
- Upload changes with a live database comparison and byte-for-byte readback.
- Restore a known-good database backup.
- Detect an interrupted write and require a fresh read before another transfer.

## Quick start

1. Install the application and connect the Game Boy Advance with the Action Replay and Pokémon Emerald cartridge inserted.
2. Power on the console at the Action Replay main menu. Click **Read device**.
3. If USB detection fails, open **Device → First-time setup / driver help**. Install WinUSB for the matching GBA Link device only if required.
4. If the device has multiple games, use **Device → Activate Emerald-only profile** to preview the conversion. Confirm only if you want to remove the other games from the active database. The complete original database is backed up.
5. In Pokémon Maker V5, select USA Emerald, ARv3 and the desired empty PC slot. Copy the complete output with Pokémon and Box/Spot headers; leave Output (m) unchecked when you already have the appropriate master codes.
6. Paste the output into the manager, stage imports, then sync. Keep your console powered and connected until verification completes.
7. Turn off the Game Boy before disconnecting. Enable one intended generated Pokémon code at a time with the matching master/Anti-DMA codes. Verify the result before saving.

For more details see [the user guide](USER_GUIDE.md).

## Testing

Version 0.2.0 passed 20 offline tests and was installed and tested on a physical Action Replay GBA V3.2 with Pokémon Emerald USA. Testing included restoring a 121,240-byte, 163-game database, converting it to a 2,888-byte Emerald-only profile, and restoring a newer personal profile. Each tested transfer matched its uploaded bytes.

## Important limitations

Successful transfer verification confirms the cheat database bytes, not the in-game effects of arbitrary codes. The app does not generate Pokémon, supply cheat databases, write cartridge saves or update firmware. Make independent backups. Recovery from interrupted writes is not guaranteed.

The application source is maintained privately; this repository distributes public documentation and release files. Third-party library license notices and corresponding source availability will accompany public releases.

## Credits

Protocol reference: [Gameshark / Action Replay GBA V3 Tooling](https://github.com/kirschju/gameshark-gba-tooling), Julian Kirsch (MIT). Code imports are designed to work with Pokémon Maker V5 output.

Emerald Cheat Manager is an independent project and is not affiliated with Nintendo, Datel, or Pokémon Maker.
