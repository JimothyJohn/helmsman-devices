# Helmsman device library

Devices mapped once, for everyone who runs them with Helmsman. One folder
per device: how to reach it, what its points mean, where each fact comes
from. A controller or its agent looks a device up here before working the
mapping out from a manual.

## Finding a device and using it

[`CATALOG.md`](CATALOG.md) is every device in one list, a table per
category (I/O blocks, drives, valve terminals, IO-Link masters, ...), each
row with what its folder gives a project. From a shell:

```sh
python3 -I scripts/find.py                    # the categories
python3 -I scripts/find.py drive powerflex    # a category, narrowed by words
python3 -I scripts/find.py --id 48:14076      # by the identity a device answered with
python3 -I scripts/use.py devices/turck/tben-s2-8dxp --address 192.168.1.20
```

`use.py` prints the lines that go into a Helmsman project's I/O map for the
device you picked, best way first (a profile, a map, the vendor's EDS, the
connection written out, Modbus TCP), then the documented points and what
no unit has confirmed yet. Both only read this checkout.
[`AGENTS.md`](AGENTS.md) walks an agent through it.

## Layout

```
devices/<vendor>/<model>/
  device.toml     identity, protocols, settings, points, sources
  enip.map        the I/O map lines for EtherNet/IP (if the device speaks it)
  modbus.map      the I/O map lines for Modbus TCP (if it does)
  README.md       the device in words, with the manual's page for each claim
  record.json     a wired sensor's or actuator's facts as JSON, built from device.toml
```

A family that shares a manual and a firmware line gets a page beside its
folders (`devices/moxa/iologik-e1200-series.md`). A folder whose facts
nobody has checked on a unit has no `checked_on` and says so at the top of
its README. How firmware and versions are to be handled is planned in
[`docs/firmware-and-resilience.md`](docs/firmware-and-resilience.md).

`index.json` and `CATALOG.md` at the root are built from the folders by
`scripts/build-index.py`; neither is edited by hand.

`device.toml` is the record a lookup matches: first by what the wire gives
(an EtherNet/IP vendor id and product code from ListIdentity, a Modbus
unit's identification), then by vendor and model text. See
[`docs/device-toml.md`](docs/device-toml.md).

## Vendor files

Vendor files (an EDS, a manual) are not committed unless their terms allow
redistribution. A folder gives the file's name, size and SHA-256 and where
to download it; a controller with the file at hand checks the hash before
trusting it. `*.eds` and `*.pdf` are ignored here on purpose.

**IODDs are not mirrored from IODDfinder.** Its terms (Clause 5.2, read
2026-11-25) let a registered user store IODDs for internal use and bar
passing them to third parties, free or paid; Clause 5.3 bars using them to
imitate the portal. An IO-Link entry keeps the vendor, product, `ioddId`,
version, the vendor's own page, the SHA-256 of the file one contributor
downloaded and the date it was read, and no file. Where the vendor posts
the IODD on its own site, cite that page. This is a reading of the terms,
not legal advice, and the portal can change them (Clause 9). Source:
<https://io-link.com/legal-information>.

## Collecting documents

[`collect/`](collect/README.md) records where each vendor file comes from
and what was fetched: `scripts/docs-fetch.py` downloads the files a
`collect/<vendor>.toml` names (https only, public addresses only,
robots.txt honoured, every file's type and hash checked) into an ignored
`cache/`, and `scripts/eds-draft.py` drafts a folder's `device.toml` from
an EDS. `scripts/iodd-draft.py` does the same for a sensor or an actuator
from its IODD (the description file every IO-Link device has): who makes
it, its variants, how each connector is wired and what its signals are
called, for a device that sits on a plain digital channel
([`docs/device-toml.md`](docs/device-toml.md)). In Claude Code, the `collect-docs` skill runs the whole loop,
searching for the files included.

## Contributing

Open a pull request with one folder. Say which unit and firmware you
checked the facts on; mark anything inferred as inferred. An agent working
for someone with a device on their network follows [`AGENTS.md`](AGENTS.md):
identify the unit, draft or look up its entry, test it against the unit,
send the pull request. Metadata and map
lines in this repository are MIT licensed; the vendors' files keep their
own terms.

Contributions are MIT in, MIT out. GitHub's Terms of Service (section D.6)
say: "Whenever you make a contribution to a repository containing notice of
a license, you license your contribution under the same terms, and you agree
that you have the right to license your contribution under those terms."
Write the facts in your own words from a source you cite. Do not paste a
vendor's register table, file or text into an entry.

## First publish

`scripts/create-github-repo.sh` makes the first commit if there is none,
creates the public repository `JimothyJohn/helmsman-devices` and pushes
`main` and `dev`.
