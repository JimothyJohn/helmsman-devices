# device.toml

One file per device. Keys and what a lookup does with them.

The keys a file may hold, and the type of each, are in
[`device.schema.json`](device.schema.json). `scripts/build-index.py --check`
refuses a key that is not listed there and a value of the wrong type, so a new
key is added to the schema in the same change that starts using it.

```toml
[device]
vendor = "Moxa"                 # text, for a search
model = "ioLogik E1213"         # text, for a search
kind = "remote-io"              # remote-io | drive | controller | sensor | other: what a box reads
category = "panel-io"           # the shelf it is listed on, see "Categories" below
channels = "8 DI, 4 DO, 4 DIO (source type)"   # from: <document, page>. What it has, see "Channels" below
checked_on = "2026-11-02"       # the date the facts were last checked on a unit
firmware = "V3.1 Build19110615" # the firmware they were checked against
profile = "moxa-iologik-e1213.device"  # the device profile in this folder (helmsman-device 1): a controller copies it into a project when the device is added

[device.photo]                  # optional: the vendor's own picture of the unit, for a gallery page
url = "https://..."             # the image, linked from the vendor's server and never stored here
page = "https://..."            # the page it was seen on; the gallery credits the photo to it
seen = 2026-11-16               # the date it was seen there

[identity.enip]                 # ListIdentity, the first key a lookup tries
vendor_id = 991
product_code = 515
device_type = 12
revisions = ["3.1", "4.1"]      # the ones known to match this record

[identity.modbus]               # Read Device Identification (FC 43/14) when the device answers it
vendor_name = "Moxa"
product_code = "E1213"

[protocols.enip]
driver = "enip-io"              # the Helmsman driver
map = "enip.map"                # the map lines to append, with ADDR to fill in
profile = "moxa-e1213"          # a built-in profile, if Helmsman has one
eds = { name = "...", size = 42906, sha256 = "...", url = "..." }   # the vendor's file, by reference

[protocols.modbus]
driver = "modbus-tcp"
map = "modbus.map"
unit = 1

[[points]]                      # what the bytes and registers mean, one per channel group
name = "DI-00..DI-11"
enip = "in:0.0..in:1.3"         # Helmsman point syntax
modbus = "di:0..di:11"
meaning = "digital input state, 1 = on"
source = "E1200 manual v15.10 p. B-1; bench 2026-11-02"

[[sources]]
title = "ioLogik E1200 Series User's Manual, Version 15.10"
sha256 = "..."
where = "..."

[[questions]]                   # what the documents leave open or contradict; a unit settles it
ask = "Which coil switches the first output: 0x0000, as the table says, or 0x0001, as the example writes?"
source = "Modbus TCP Manual p. 7 (the table) and p. 8 (the example)"
```

A `[[questions]]` entry is removed in the change that answers it, and the
answer goes where it belongs (a point, an assembly) with the unit and
firmware it was seen on.

Everything a lookup matches on is under `identity`; everything a map needs
is under `protocols`; everything a person wants to read is in the
folder's README. A field nobody has checked is left out, not guessed.

## Provenance of a vendor file

A fact about a device comes from a vendor file, and the entry says which
file, where it was read and when, so a changed file is noticed. Each file
the entry leans on has one `[[sources]]` table (title, `sha256`, `where`)
and, for an EDS or an IODD, the `file` table of `protocols.enip.eds` or
`iodd` (name, size, `sha256`, `url`). Put these in `where`, in this order,
separated by semicolons: the vendor's page for the device, the file's URL,
the date it was read, and the page that states the terms of use, or
`terms: none stated` when no page was readable. The hash is of the file a
person downloaded on that date. No new key is needed for any of this.

Worked example, the first row (Turck Li-Q25L, read 2026-11-24, no entry
for the device exists yet):

```toml
[[sources]]
title = "IODD IO-Link Li-Q25L (zip of IODD 1.0.1 files, dated 2010-12-22)"
sha256 = "2493001ddf733e1670e923e9b70f1710e409933e8bdfd23da66d0fb0c75d104f"
where = "page https://www.turck.us/en/product/IODD%20IO-Link%20Li-Q25L; file https://www.turck.us/attachment/IODD_IOL_LI-Q25L.zip; read 2026-11-24; terms: none stated"
```

The zip is 200141 bytes (downloaded again and hashed on 2026-11-29; the
hash matched). The Li-Q25L IODDs are IODD 1.0.1 (namespace `http://www.io-link.com/IODD/2009/11`),
which `scripts/iodd-draft.py` does not read: it reads 1.1 only. No terms of
use for these files were readable on Turck's pages, so ask Turck in
writing before fetching their files in bulk.

Not built yet: a check that fails CI when a recorded hash changes, and a
`read` date and `terms` URL as keys of their own (both need a schema
change, so they wait for Nick's call).

## Categories

`category` is where a device is listed: its table in
[`CATALOG.md`](../CATALOG.md), what `scripts/find.py` lists and what a page
filters by. It is finer than `kind` because most of the library is one kind,
`remote-io`. It is the editor's reading of what the vendor calls the device,
not something a device reports, so a lookup never matches on it.

| id | listed as | what is in it |
| --- | --- | --- |
| `io-block` | I/O blocks (on the machine) | fixed channels in one sealed housing with M12 ports |
| `panel-io` | I/O modules (in the cabinet) | fixed channels in one module with terminals, on a DIN rail |
| `io-coupler` | Modular I/O couplers | the head of a row of I/O slices or modules; the channels depend on what is fitted |
| `iolink-master` | IO-Link masters | ports that speak IO-Link to sensors and actuators |
| `valve-terminal` | Valve terminals | pneumatic valve manifolds and their bus nodes; an output switches a solenoid |
| `drive` | Drives | frequency inverters, servo drives and their network option cards |
| `motor-starter` | Motor starters and protection | starters, soft starters and motor management relays |
| `power-meter` | Power meters | meters that give voltage, current, power and energy |
| `vision` | Vision sensors and code readers | cameras that inspect, and readers of 1D and 2D codes |
| `robot` | Robots | robot controllers, as a device another controller reads and commands |
| `controller` | Controllers | programmable controllers that also answer as a device |
| `sensor` | Sensors and actuators on a digital channel | wired to a point of an I/O block, not on the network |
| `other` | Other | on the network, and none of the above |

The list is `CATEGORIES` in `scripts/build-index.py`: a new shelf is added
there, with its row here and in `AGENTS.md`. An id that is not in the list
is refused. A folder with no `category` is not guessed at: a wired sensor
or actuator (no `protocols`) goes under `sensor`, anything else under "Not
yet sorted" (`unsorted` in `index.json`), and `build-index.py` names it
when it writes, so a draft is seen and sorted.

`index.json` carries `category` on every device and, beside `devices`,
`categories`: the ids in use, in this order, each with its `label` and
`what`. A box reads `format` and `devices` by key and ignores the rest.

## Channels

`channels` is one line, at most 120 characters, saying what the device has:
what a list shows beside the model and what a search by capability matches
(`find.py "16 DI"`, `find.py relay`). It is read from a document, and the
comment after it names the document: `# from: data sheet p. 2`,
`# from: EDS ProdName '...'`, or the vendor's page with the date it was
seen. A model number that seems to spell it out is not a source.

| the device | the line |
| --- | --- |
| fixed I/O | counts first, in the words a search uses: `8 DI, 8 DO (2 A each)`, `16 DIO`, `4 AI`, `6 DI, 6 relays`; `DIO` is a channel that is an input or an output |
| an IO-Link master | `8 IO-Link ports (4 class A, 4 class B), 4 DIO` |
| a valve terminal | `32 solenoid outputs`, `up to 32 solenoid outputs` when the document gives a maximum |
| the head of a modular station | `none of its own: the <family> modules behind it (up to N) set the I/O`, the number only when a document states it |
| a drive, a starter, a camera, a meter | what it exchanges with a controller, as the EDS's assembly members or the manual name it: `1 drive: control word and speed reference out, status word and actual speed in`; built-in terminals only when a document states them |

When the documents give sizes and no names, the line says that
(`500 bytes each way, no members named in the EDS`). When no document in
reach says what the device has, the line is left out.

## A sensor or actuator on a digital channel

A proximity switch, a photo eye or a valve is not reached over a network:
one of its wires goes to a digital input or output of a remote I/O block,
and the block's record covers the address. What the library holds for such
a device is what it is and what its signals mean. Most of them are also
IO-Link devices, and every IO-Link device has a description file from its
vendor, the IODD. The library reads the IODD for the device's metadata
whether or not IO-Link is ever spoken to it. `scripts/iodd-draft.py`
drafts the record from the IODD; it has no `protocols` table.

```toml
[device]
vendor = "..."                  # the IODD's vendorName
model = "..."                   # its DeviceName
kind = "sensor"                 # sensor | actuator | other: inputs make a sensor, outputs alone an actuator
family = "..."                  # its DeviceFamily
vendor_url = "..."

[identity.iolink]               # what the device answers on an IO-Link port; how the record is found from an IODD
vendor_id = 310
device_id = 666

[[variants]]                    # the order numbers the one IODD covers
product_id = "..."
name = "..."
description = "..."

[wired]                         # the device with no IO-Link master
sio = true                      # it switches its C/Q wire on its own
switching = "Switching signal 1"   # which signal that wire carries: from the manual, never from the IODD
source = "manual, p. 12"

[[wired.connections]]           # one per connector or cable the variants have
type = "M12-4"                  # M5 | M8 | M12-4 | M12-5 | Cable | Other
products = ["..."]
wires = [
  { n = 1, function = "L+", color = "BN" },
  { n = 2, function = "Other", color = "WH", name = "Q2 (second switching output)" },
  { n = 3, function = "L-", color = "BU" },
  { n = 4, function = "C/Q", color = "BK" },
]

[[signals]]                     # as the device names them over IO-Link
dir = "in"
name = "Switching signal 1"
type = "bool"                   # bool | int | uint | float32 | string | octets | time | timespan
bits = "0"                      # in its IO-Link process data, counted from the last octet's lowest bit
off = "No target"               # what each state is called, when the IODD says
on = "Target present"
description = "..."

[[settings]]                    # a parameter that is a choice, with the value it leaves the factory with
name = "SSC1 Config: Logic"     # a record's item is "record: item"
index = 61                      # where it is on the device, for a tool that can set it
subindex = 1
default = "0"
default_name = "High active"
values = { 0 = "High active", 1 = "Low active" }

[iodd]
file = { name = "...", size = 123456, sha256 = "...", url = "https://..." }
version = "V1.2"
date = "2026-11-14"
profile_characteristic = [1, 32768, 32769]   # the profiles and function classes the device declares
```

`settings` holds only choices: a boolean, or a number whose values have
names, that is read-write and has a default in the IODD. They are what a
sensor does as delivered: whether its output is PNP or NPN, whether a
switching signal is high or low when a target is there, what the second
pin does. A setpoint or a delay is a number someone sets and is not
listed. On the standard connectors (M5, M8, M12 with 4 or 5 poles) wire 1
is L+ (brown), wire 3 is L- (blue) and wire 4 is C/Q (black) by the IODD
schema, so the draft fills them in when the file leaves them bare.

An IODD says how the device is wired and what its signals are called. It
does not say which signal the switching wire carries when no master is
connected, or whether the output is normally open: `wired.switching`
stays out of a draft until someone has read it in the manual and given
the page. The Smart Sensor Profile leaves it open too: "While the Device
is used in SIO the physical output on C/Q may represent the activity
state of the switching signal SSC1. The behavior of the sensor in SIO
mode is not scope of this standard." (IO-Link Smart Sensor Profile
V1.2.1, order no. 10.042, p. 59-60.) The index carries `identity.iolink`
beside `identity.enip`, and the variants' order numbers as `products`,
so a search by the number on the label finds the record.

`scripts/build-records.py` writes `record.json` beside the `device.toml`
of every folder with a `[wired]` table: the same facts, checked and
bounded, as JSON (format `helmsman-device-record 1`), because a
controller reads JSON and not TOML. It carries `"draft": true` until the
folder has a `checked_on`, and `wired.switching` only together with its
`source`. The index entry says `"record": "record.json"`. Run the script
after editing such a folder; CI fails when a `record.json` is stale.

The IODD comes from IODDfinder (https://ioddfinder.io-link.com), as a
`kind = "archive"` entry in `collect/<vendor>.toml`; the record's
`iodd.file` is the description inside that zip, with its own hash.
