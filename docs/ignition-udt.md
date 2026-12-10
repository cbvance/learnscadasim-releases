# Exporting the Ignition UDT

For every device, LearnSCADA Sim generates an **Ignition 8.1 UDT** (a `UdtType` JSON) from the device's register
map, plus one example instance. Download both from the device's row in the hub. The same files come out of the
Convert page when you convert a manual.

## What's in the UDT

- Two parameters: `DeviceName` (the Ignition Modbus device name) and `UnitID` (default 1).
- One OPC tag per register, bound to the Ignition Modbus driver address for its table and type:

  | Table | Types and prefixes |
  |---|---|
  | Holding register | `HR` (int16), `HRUS` (uint16), `HRI` (int32), `HRUI` (uint32), `HRF` (float32) |
  | Input register | `IR`, `IRUS`, `IRI`, `IRUI`, `IRF` |
  | Coil | `C` |
  | Discrete input | `DI` |

  Addresses are one-based, matching the Ignition device setting **Zero-Based Addressing off**.
- Units, descriptions and a format string from the map. A Scale becomes Linear scaling on the tag, so the tag shows
  engineering units (450 in the register reads as 45.0).
- Read-only rows are `readOnly`. Tags are grouped in a **Control** folder (writable) and a **Status** folder
  (read-only), or the folders your map's Folder column names.

For example, `Motor_Speed` from [`examples/vfd.csv`](../examples/vfd.csv) (input register 3, uint16) becomes:

```json
{
  "name": "Motor_Speed",
  "tagType": "AtomicTag",
  "valueSource": "opc",
  "opcServer": "Ignition OPC UA Server",
  "opcItemPath": { "bindType": "parameter", "binding": "ns=1;s=[{DeviceName}]{UnitID}.IRUS3" },
  "dataType": "Int4",
  "readOnly": true,
  "documentation": "Estimated motor speed (4-pole motor) (300003, uint16)",
  "formatString": "#0",
  "engUnit": "rpm"
}
```

## Using it in Ignition

1. **Add the Modbus device.** Gateway > Config > OPC UA > Device Connections > Create new device > Modbus TCP.
   Hostname: the simulator's address (from the hub's **Serving on** box). Port: the device's port (5020, for
   example). Settings: **Zero-Based Addressing off**, **Span Gaps off**. Turn on **Reverse Word Order** only if the
   UDT's documentation says the map is little-endian. Give the device a name, for example `vfd`.
2. **Import the UDT.** In the Designer's Tag Browser, open UDT Definitions, then Import Tags and choose the
   `<name>_UDT.json` file.
3. **Make an instance.** Import `<name>_Instance_01.json`, or create one from the UDT. Set its `DeviceName` parameter
   to the device name from step 1 and `UnitID` if you changed it.
4. The tags should show Good quality and live values. If they show Bad, check the device name and that the port
   matches the hub.

Each device's **How to implement** PDF (from its row in the hub) repeats these steps filled in with the device's real
address, port and full register table.

## What the UDT doesn't have

A hand-built device UDT often adds status-bit decoding, state text, fault decoding, alarms and history. A register map
doesn't carry that knowledge, so the generated UDT doesn't include them. Add them on top in Ignition.
