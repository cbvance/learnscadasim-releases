# Register maps: the input format

Every simulated device is built from a register map: one row per register, saying where it lives, what type it
is and, optionally, how its value moves. LearnSCADA Sim reads three formats:

| Format | What it is |
|---|---|
| **CSV** (`.csv`) | One row per register. Comma, semicolon or tab separated. The header row names the columns. |
| **JSON** (`.json`) | `{"name", "description", "word_order", "address_base", "registers": [ ... ]}`, or just the list. |
| **PLCSIM workbook** (`.xlsx`) | The workbook format of the LearnSCADA PLC Simulator (Registers and Settings sheets). Used as is. |

Whatever you load, the hub turns it into a workbook and checks it with the simulator's own loader before the device
starts, so a map the hub accepts is a map that runs. Problems come back numbered by row.

It can also **convert** a vendor manual or register list (PDF, Word `.docx`, text, Excel `.xlsx`/`.xls`) into a map:
see [Building a map from a device manual](#building-a-map-from-a-device-manual).

## Columns

Column names are case-insensitive and can be in any order. Common vendor headings are accepted as aliases (shown in
brackets).

| Column | Meaning |
|---|---|
| **Name** (Tag, Point, Parameter, Signal) | Tag name. Cleaned to letters, digits and `_` (40 characters max) and made unique. |
| **Table** (Function, Register Type, Area) | `coil`, `discrete`, `input` or `holding` (also `co`/`di`/`ir`/`hr` and `0x`/`1x`/`3x`/`4x`). Leave it out when Address is a Modicon reference. |
| **Address** (Register, Offset, Modbus Address) | A Modicon reference such as `40001` or `300001` sets the table and address by itself. Any other number needs a Table and is an offset from the address base (0 unless the map says 1). `0x` hex is accepted. |
| **Type** (Data Type, Format) | `bool`, `int16`, `uint16`, `int32`, `uint32`, `float32` (aliases: `int`, `uint`, `word`, `dint`, `udint`, `real`, `float` ...). Default: `bool` for coils and discrete inputs, `uint16` for registers. 32-bit types use two registers. |
| **Scale** | Register = value x Scale. `10` means the register holds tenths (450 = 45.0). |
| **Units**, **Description** | Shown on the dashboard and copied into the Ignition UDT. |
| **Access** (R/W, Mode) | `R`, `W` or `RW`. `R` makes a holding register or coil read-only in the UDT. |
| **Folder** | UDT folder. Default: `Control` for writable rows, `Status` for read-only ones. |
| **Initial** (Default, Value) | Starting value. |
| **Behavior** | How the value moves. Default `static` (it holds its value until written). See below. |
| **Min**, **Max**, **Period_s** | Range and period for the behaviors that need them. |
| **Expression** | The formula for `expr` (see below). |

Limits: addresses 0-65535, up to 10,000 registers per device, two rows can't overlap the same address.

### Behaviors

| Behavior | What the value does | Needs |
|---|---|---|
| `static` | Holds its value until a client (or the dashboard) changes it | |
| `random` | A new random value between Min and Max every scan (bool: random on/off) | Min < Max |
| `walk` | Drifts up and down in small random steps between Min and Max | Min < Max |
| `sine` | Swings between Min and Max once every Period_s seconds | Min < Max, Period_s |
| `ramp` | Climbs from Min to Max over Period_s, then starts again | Min < Max, Period_s |
| `counter` | Counts up by 1 every scan, back to Min (or 0) after Max (or the type's maximum) | |
| `toggle` | Switches between Min and Max (bool: off and on) every Period_s | Period_s |
| `expr` | Computed from an expression every scan | Expression |

Bool tags support `static`, `random`, `toggle` and `expr`. The scan runs twice a second.

### Expressions

Expressions are plain arithmetic over other tags' names, for example `Output_Frequency * 29.5`. Allowed:

- `+ - * / // %`, comparisons, `and` / `or` / `not`, and `a if condition else b`
- other tags by name (in engineering units, after Scale), and `prev` (this tag's value last scan), `t` (seconds since
  the device started), `dt` (seconds since the last scan), `scan` (scan count), `pi`
- functions: `clamp(v, lo, hi)`, `min`, `max`, `abs`, `round`, `sqrt`, `sin`, `cos`, `exp`, `log`,
  `noise(a)` (random between -a and a), `random(a, b)`, `int`, `float`, `bool`

Tags are evaluated in file order, so a tag sees the new values of rows above it and last scan's values of rows
below it. A totalizer is `prev + Flow_Rate * dt / 3600`.

## Worked example: a small drive

This is the start of [`examples/vfd.csv`](../examples/vfd.csv), using Modicon references, so no Table column:

```csv
Name,Register,Type,Scale,Units,Access,Initial,Behavior,Min,Max,Period_s,Expression,Description
Run_Command,00001,bool,,,RW,0,,,,,,Write 1 to run the motor and 0 to stop it
Running,10001,bool,,,R,,expr,,,,Output_Frequency > 0.5,Drive output is on
Output_Frequency,30001,uint16,10,Hz,R,0,expr,,,,"min(prev + 1, Speed_Reference) if Run_Command else max(prev - 1, 0)",Output frequency
DC_Bus_Voltage,30004,uint16,,V,R,650,walk,640,660,,,DC bus voltage
Speed_Reference,40001,uint16,10,Hz,RW,45,,,,,,Speed reference
```

Row by row:

- `Run_Command` at `00001` is coil 1 (zero-based address 0). `RW` and `static`: it holds whatever a client writes.
- `Running` at `10001` is discrete input 1, computed: on whenever the output frequency is above 0.5 Hz.
- `Output_Frequency` at `30001` is input register 1, Scale 10, so 45.0 Hz reads as 450. While `Run_Command` is on it
  climbs 1 Hz per scan toward `Speed_Reference`; when it's off it falls back to 0.
- `DC_Bus_Voltage` drifts between 640 and 660 V.
- `Speed_Reference` at `40001` is holding register 1, starting at 45.0 Hz (450 in the register).

The same registers with a Table column and zero-based offsets instead (the style of
[`examples/pump-station.csv`](../examples/pump-station.csv)):

```csv
Name,Table,Address,Type,Scale,Units,Access,Initial
Run_Command,coil,0,bool,,,RW,0
Output_Frequency,input,0,uint16,10,Hz,R,0
Speed_Reference,holding,0,uint16,10,Hz,RW,45
```

And as JSON (the style of [`examples/flow-transmitter.json`](../examples/flow-transmitter.json)):

```json
{
  "name": "Small_Drive",
  "word_order": "big",
  "address_base": 0,
  "registers": [
    {"name": "Run_Command", "table": "coil", "address": 0, "type": "bool", "access": "RW"},
    {"name": "Output_Frequency", "table": "input", "address": 0, "type": "uint16", "scale": 10, "units": "Hz",
     "behavior": "expr", "expression": "min(prev + 1, Speed_Reference) if Run_Command else max(prev - 1, 0)"},
    {"name": "Speed_Reference", "table": "holding", "address": 0, "type": "uint16", "scale": 10, "units": "Hz",
     "access": "RW", "initial": 45}
  ]
}
```

`word_order` is `big` (high word first, the default) or `little`, for 32-bit values. `address_base` is 0 or 1 and
applies to addresses that aren't Modicon references.

## Building a map from a device manual

Most real devices publish their Modbus map as a table in the manual. Two ways to turn it into a map:

**Convert it in the hub (best effort).** On the Convert page, give it the device's PDF manual (or just the register
map pages), a Word `.docx`, a text file or the vendor's Excel list (`.xlsx`, `.xls`). It finds the register table and
builds the workbook, the Ignition UDT and a **How to implement** PDF, then **Add as a device** starts it. The result
page lists what it read and every assumption it made; **Convert again** lets you change the address base, the default
register type or the word order. Text, date/time and 64-bit values are left out (the simulator can't model them) and
counted on the result page. Register maps come in many layouts, so always check a few registers against the manual.

**Prepare it by hand.** When the converter can't read a table fully, copy the map into a spreadsheet with the columns
above and save it as CSV. The **Tech note: preparing a register map** (PDF, in both downloads and on the Convert
page) and the CSV template there walk through it. Tips:

- Check whether the manual's addresses are one-based references (40001), one-based register numbers (1) or
  zero-based offsets (0). Off-by-one is the most common mistake. Use Modicon references or set `address_base`.
- Check the word order of 32-bit values. Many meters are big-endian; some drives and controllers are not.
- Start with the 10-20 registers your HMI actually uses. You can load a bigger map later with **Load workbook**.
- Add behaviors to the measured values (walk, sine, expr) so screens show movement; leave setpoints `static`.
