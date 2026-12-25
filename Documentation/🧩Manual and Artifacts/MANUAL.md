# Manual: DAQ instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 4 data acquisition and switch units for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The data acquisition unit must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: none.
- Without a table, the panel only shows data.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.DAQ/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the unit in the OS Instruments tab or the Discovery Engine page.
2. Open its touch panel.
3. Read the identity fields.
4. Read the REACHABLE lamp before you trust the other fields.

## Screen description

The panel shows ten read-only fields. It does not show scan channels or readings.

![The 34970A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-34970A.png)

*The 34970A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The panel shows no scan list | No DAQ model has a `.komand` table | Send raw SCPI through `POST /api/instrument/send` |
| You need to open all relays | The panel has no such control | Use `:ROUTe:OPEN:ALL` as raw SCPI, after you check what is connected |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- No DAQ model has a `.komand` table.
- Plug-in cards are not described. The baseline gives channel lists as a free argument.
- The baseline rows carry no `unverified` mark. That does not prove that an instrument answered them.
