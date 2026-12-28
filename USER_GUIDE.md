# User guide

## USB setup
Connect your supported Action Replay GBA V3.2 with a USB data cable and Pokémon Emerald USA cartridge. Power on the Game Boy at the Action Replay menu.

Click **Read device**. If the device is not detected or cannot be opened, check Windows Device Manager. A compatible USB interface identifies as GBA Link (VID 05FD, PID DAAE). Install WinUSB if needed using [Zadig](https://zadig.akeo.ie/). Check the device identifiers before replacing a driver. Do not select unrelated hardware. The Emerald Cheat Manager installer does not change USB drivers automatically.

## Backups and conversion
A successful device read saves the database in your per-user backups folder. Use **File → Open data and backups folder** to locate it. Keep independent copies of important backups.

If the database contains multiple games, choose **Device → Activate Emerald-only profile** after reading. The preview lists the database sizes and counts. Confirmation replaces the active database with the existing Emerald game record; all other records remain in the backed-up original database. It stops if the Emerald entry is absent or ambiguous. Do not interrupt any write.

## Importing and syncing
Use your own compatible ARv3 codes. Import one or more complete Pokémon Maker V5 outputs (including their Pokémon and Box/Spot headers), or paste raw code pairs with a custom cheat name. Stage imports; staged edits do not affect the physical device until synced. If the device has changed since the last read, sync stops so you can inspect the new database. Export any unsynced draft before replacing the local workspace. Use only compatible master codes and an empty PC target slot.

When **Verified — all bytes match** appears, the transfer is complete. Power off the console before disconnecting. Activate the intended cheat manually; use one generated Pokémon code at a time. Turn off generation codes before saving. Verification confirms the transferred bytes, not the correctness of a cheat.

## Restoring a backup
Read the device, then select **Device → Restore device from backup**. Choose a known-good backup from the same compatible Action Replay. Review the game and cheat counts and size before confirming. Restoration replaces the entire cheat database, including master codes and newer entries. A fresh backup of the current database is created before writing.

The tool allows full restoration up to the largest database size tested (121,296 bytes). Other configurations and capacities are untested.

## Interrupted transfer
If a transfer stops, do not immediately retry. Preserve your backups. Wait until device activity stops and return to the Action Replay menu before reading again. The app records the pending write and blocks additional writes until a successful read. An unreadable database may need separate recovery; the tool does not guarantee repair.

## Local data
The installed application uses `%LOCALAPPDATA%\EmeraldCheatManager`. The application installer does not deliberately remove this directory on uninstall or upgrade. Keep a separate backup of important data.

## Download verification
In Git Bash, from the folder containing the installer and checksum file:

```bash
sha256sum -c EmeraldCheatManager-0.2.0-Setup.exe.sha256
```

The expected result is OK. The installer is unsigned unless explicitly indicated on the release. A checksum verifies the file against the published digest; it is not a digital signature.
