# HP EliteDesk / ProDesk Six-Drive SATA Expansion Guide

## Project Overview

Expand a compatible HP EliteDesk 800 G3 or ProDesk 600 G3 to support up to six external 2.5-inch SATA drives while keeping the original computer case intact.

**Video Tutorial:** [HP EliteDesk / ProDesk Six-Drive Storage Setup](https://www.youtube.com/watch?v=JCYT7M1rAEA)

## 1. Parts and Components

### SATA Expansion and Data

| Component | Purpose |
|---|---|
| [10Gtek M.2 to SATA Adapter (ASM1166)](https://www.amazon.com/dp/B0B5RJHYFD) | SATA expansion controller |
| [OIKWAN 90-Degree SATA Cables, 19-inch, 4-Pack](https://www.amazon.com/dp/B0FC2LRP65) | SATA data connections |
| Additional SATA data cables | Needed to connect all six drives |
| HP EliteDesk 800 G3 or ProDesk 600 G3 | Host computer |
| Up to six 2.5-inch SATA drives | Storage |
| External drive enclosure | Holds the drives |

### Hard Drive Power

| Component | Purpose |
|---|---|
| [ALITOVE 12V 15A 180W Power Supply](https://www.amazon.com/dp/B0CZ76B6RN) | Dedicated external drive power |
| [SinLoon DC5525 to SATA 1-to-3 Cable](https://www.amazon.com/dp/B0FQNHPTGK) | Converts DC input into SATA power connections |
| [SIOCEN DC Power Y-Splitter](https://www.amazon.com/dp/B0HFZPRZWP) | Splits the DC power connection |

**Power supply specifications:**
- Output: 12V DC
- Maximum current: 15A
- Maximum rated power: 180W
- Barrel connector: 5.5 × 2.5mm

**Power warning:** The SIOCEN splitter listing specifies 5.5 × 2.1mm, while the ALITOVE supply specifies 5.5 × 2.5mm. Verify connector compatibility before connecting them. Six drives also require enough SATA power outputs and appropriately rated wiring.

## 2. Prepare the Computer

1. Shut down the computer and disconnect power.
2. Open the computer case.
3. Remove the existing drive caddy.
4. Remove the original SATA connector.
5. Remove the Flex I/O module.
6. Remove the Wi-Fi card if required by your chosen adapter arrangement.
7. Temporarily disconnect the fan if necessary.
8. Keep removed components and screws in a safe place.

Be careful when disconnecting the original SATA connector. Its plastic retaining piece can be damaged by excessive force.

## 3. Install the SATA Adapter

1. Locate the compatible M.2 M-key slot.
2. Verify that the slot supports the 10Gtek adapter.
3. Install the 10Gtek ASM1166 M.2-to-SATA adapter.
4. Secure the adapter.
5. Confirm that the SATA ports are accessible.
6. Identify which connections support booting.

**Important:** The 10Gtek adapter is an M-key M.2 device. Do not assume it fits the Wi-Fi card's M.2 A/E-key slot. Verify the motherboard's slot type and compatibility before installation.

## 4. Connect and Route SATA Data Cables

1. Connect the SATA data cables to the expansion adapter.
2. Use the OIKWAN 90-degree cables where their angled connectors help with clearance.
3. Route the cables toward the outside of the case.
4. Keep the cables flat and organized.
5. Keep cables away from the fan and other moving components.
6. Use straight connectors at the adapter end if angled connectors interfere with the available space.
7. Make sure you have six data cables for six drives.

The goal is to route all six connections without preventing the original case cover from closing.

## 5. Connect the Dedicated Hard Drive Power Supply

This build uses an external ALITOVE 12V 15A power supply instead of the video's USB-powered arrangement.

Intended arrangement:

**ALITOVE 12V Power Supply → DC Power Distribution → SinLoon SATA Power Adapters → SATA Drives**

1. Place the ALITOVE power supply outside the computer.
2. Verify the barrel connector dimensions.
3. Connect the DC distribution splitter only if its connectors are compatible and its current rating is sufficient.
4. Connect the SinLoon DC-to-SATA power cable.
5. Provide enough SATA power connections for all six drives.
6. Check that every power connection is secure.

**Important precautions:**
- Confirm the voltage regulator supplies the correct SATA power voltages.
- Check the combined startup power requirements of the drives.
- Ensure splitters and wiring are rated for the total current.
- Do not exceed the ratings of individual cables or connectors.
- Keep exposed electrical connections protected.
- Do not power the drives until connector compatibility has been verified.

## 6. Install the Drives

1. Place the 2.5-inch SATA drives in an external enclosure.
2. Connect each drive's SATA data cable.
3. Connect each drive's SATA power cable.
4. Organize the cables.
5. Reconnect the computer's fan if disconnected.
6. Check that nothing interferes with the fan.

## 7. Test Before Closing the Case

1. Verify all SATA data and power connections.
2. Connect the external power supply.
3. Power the drives.
4. Start the computer.
5. Check that all connected drives are detected.
6. Confirm the boot drive is connected to a boot-capable SATA connection.
7. Shut down the computer.
8. Carefully arrange the remaining cables.
9. Install the original case cover.

The original case should close without cutting or removing the cover latch.

## 8. Operating System

Use a SATA SSD for the operating system rather than booting from a mechanical hard drive.

1. Connect the SSD to a boot-capable SATA connection.
2. Install the operating system.
3. Use the remaining drives for storage.
4. Verify that the computer boots correctly.

## 9. Storage Configuration

Windows 11 includes Storage Spaces for combining multiple drives.

1. Open the Start menu.
2. Search for **Manage Storage Spaces**.
3. Select **Create a new pool and storage space**.
4. Select the drives.
5. Choose the storage layout.

### Simple Storage

- Combines multiple drives into one storage space.
- Provides more combined capacity.
- Has no redundancy.
- Losing one drive can result in losing the entire storage space.

### Two-Way Mirror

- Stores duplicated data across two drives.
- Can continue operating if one drive fails.
- Provides less usable capacity.
- Requires replacing a failed drive to restore redundancy.

**Important:** Storage Spaces is for secondary storage, not the operating-system boot drive. Neither configuration replaces a separate backup.

## 10. Final Verification

- [ ] 10Gtek adapter is compatible with the motherboard's M.2 slot.
- [ ] SATA adapter is securely installed.
- [ ] Six SATA data cables are available.
- [ ] All six drives are detected.
- [ ] Boot drive uses a boot-capable connection.
- [ ] External power supply connections are compatible.
- [ ] SATA power distribution supports all six drives.
- [ ] Power supply and cables are rated for the drive load.
- [ ] Fan is reconnected and unobstructed.
- [ ] Original case cover closes properly.
- [ ] Storage configuration works as intended.
- [ ] Important data is backed up.

## Compatibility Notes

- The video demonstrates the HP EliteDesk 800 G3 and ProDesk 600 G3.
- G4 models have tighter internal clearance.
- The 10Gtek adapter requires a compatible M.2 M-key connection.
- The six-port adapter's boot support should be verified before choosing the operating-system drive.
- Verify power requirements before connecting six drives.

## Expected Result

A compact six-drive SATA storage system using an HP EliteDesk or ProDesk G3, a 10Gtek SATA expansion adapter, OIKWAN SATA data cables, and a dedicated external 12V power supply.
