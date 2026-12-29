# MeshToys

**A firmware marketplace for dual-slot ESP32 mesh devices.**

A MeshToys base firmware browses this catalog from its web dashboard,
downloads a firmware ("toy") over WiFi, verifies it against the manifest
(size, SHA-256, identity marker, image structure), installs it into the
idle app slot, and boots it — no computer, no serial cable, no NAS.
Once a toy is on the board, switching works fully offline.

Every toy in the catalog today runs on the **LilyGO T-LoRa Dual**
(ESP32-PICO-D4 with two Semtech LR1121 915 MHz radios) and is built on
the shared `tlora-dual-1280` partition profile: two 1,280 KiB app slots
plus a shared on-board store, so two firmwares live on one board and
switching between them is a reboot, not a reflash.

- **Storefront:** https://meshtoys.shop — browse the catalog, or flash a
  board over USB at https://meshtoys.shop/flash.html
- **Catalog:** [toys.json](toys.json) — the live manifest a base fetches.
  It is the authoritative source for versions, sizes, and SHA-256
  hashes; the table below mirrors it as of 2026-12-24.
- **Spec:** [SPEC.md](SPEC.md) — partition profile, toy identity rules,
  manifest schema, and base-firmware behaviour.

<!-- TODO screenshot: docs/images/storefront.png — meshtoys.shop home
     page, full catalog grid visible with all eight toy cards (name,
     version badge, BASE badge where present) and the "Flash a board
     over USB" button. No LAN IPs, SSIDs, or other private details in
     frame. -->
![The MeshToys storefront at meshtoys.shop](docs/images/storefront.png)

## The toys

| Toy | Version | What it does | App size | SHA-256 (first 16) | Repo |
|-----|---------|--------------|----------|--------------------|------|
| Multipass Relay Station (Meshtastic) | 0.12.8 | **Base.** Relay-only bridge merging the LongFast and LongTurbo public channels: packet-level forwarding, dashboard with live terminal decode, MQTT/Home Assistant, OTA, on-device protocol switcher | 1,299,936 B | `8e5adbc79bc3019c` | [MultiPassRelayStation-MT](https://github.com/chadodes/MultiPassRelayStation-MT) |
| Multipass Relay Station (MeshCore) | 0.9.5 | **Base.** Dual-radio MeshCore profile bridge (Canada 910.525 MHz ⇄ Private Fast 918.0 MHz by default) with flood routing, dashboard, terminal decode, signed adverts, MQTT/Home Assistant, OTA, on-device protocol switcher | 1,299,840 B | `8e43db86d532f6c6` | [MultiPassRelayStation-MC](https://github.com/chadodes/MultiPassRelayStation-MC) |
| MeshCore Companion (T-LoRa Dual) | 0.1.6 | Stock MeshCore WiFi companion with the radio 1/2 antenna switcher and the MeshToys marketplace web interface: companion app over TCP 5000, first-boot WiFi credential adoption from a base station's escrow, always-on serial text CLI, optional automatic adverts | 1,239,776 B | `fd809c31a805236b` | [TLoRa-Dual-MeshCore](https://github.com/chadodes/TLoRa-Dual-MeshCore) |
| Meshtastic Scanner (T-LoRa Dual) | 0.1.5 | Receive-only Meshtastic scanner: per-radio preset checklists, 8 s dwell scanning with a 3-minute hold on traffic (10-minute cap), default-channel decode into the live terminal, per-preset heard stats. Never transmits | 1,263,008 B | `aafb99ac3a274afe` | [MeshToy-Scanner-MT](https://github.com/chadodes/MeshToy-Scanner-MT) |
| MeshCore Scanner (T-LoRa Dual) | 0.1.5 | Receive-only MeshCore scanner: per-radio profile checklists (Canada, NEO CR8, SCARCS, Private Fast) plus four user-defined presets, 8 s dwell scanning with a 3-minute hold on traffic (10-minute cap), advert and Public-channel decode into the live terminal, per-profile heard stats. Never transmits | 1,285,280 B | `6be94e176907943c` | [MeshToy-Scanner-MC](https://github.com/chadodes/MeshToy-Scanner-MC) |
| Multipass Repeater + Companion (MeshCore) | 0.2.3 | Two MeshCore nodes in one board: Radio 1 is a repeater locked to a chosen profile with repeater adverts, location broadcast, MeshBud-style bot (!test/!path/!ping) and admin login/CLI, Radio 2 is a companion over Wi-Fi (app connects by IP, TCP 5000). No forwarding between radios; separate identities; companion identity and contacts preserved, companion automatic adverts optional | 1,234,448 B | `b33c4d875bb340bc` | [TLoRa-Dual-MeshCore](https://github.com/chadodes/TLoRa-Dual-MeshCore) |
| Multipass Room Server + Companion (MeshCore) | 0.1.4 | Two MeshCore nodes in one board: Radio 1 is a room server (32 stored posts, admin/guest passwords), Radio 2 is a companion over Wi-Fi (TCP 5000). No forwarding between radios; separate identities, companion automatic adverts optional | 1,233,296 B | `062519603e5c4f06` | [TLoRa-Dual-MeshCore](https://github.com/chadodes/TLoRa-Dual-MeshCore) |
| Multipass Dual Room Server (MeshCore) | 0.1.0 | Two independent room servers, one per radio, each on its own profile with separate identities and admin/guest passwords. No companion, no forwarding between rooms | 1,298,976 B | `07421e93d95be2be` | [TLoRa-Dual-MeshCore](https://github.com/chadodes/TLoRa-Dual-MeshCore) |

Full SHA-256 hashes and download URLs live in [toys.json](toys.json) —
verify against that file, not this table, before trusting an image.

**Get the board:** [T-LoRa Dual at LilyGO](https://www.lilygo.cc/3cbm9h) — *affiliate link: buying through it supports this project at no extra cost to you.*

**Board docs:** [LilyGO T-LoRa Dual wiki](https://wiki.lilygo.cc/products/t-lora-series/t-lora-dual/) — official pinout, specs, and schematic.

## Which toy do I want?

- **"I want my two Meshtastic channels to hear each other"** — the
  **Meshtastic station**. It bridges LongFast ⇄ LongTurbo (or any two
  of the 16 Meshtastic modem presets) at the packet level and doubles
  as a MeshToys base, so everything else in the catalog is one
  dashboard install away.
- **"I want my two MeshCore profiles to hear each other"** — the
  **MeshCore station**. Same idea on MeshCore flood routing, with 32
  community radio presets to pick per radio. Also a base.
- **"I just want a MeshCore node for the phone app"** — the
  **Companion**. One radio, stock companion behaviour over Wi-Fi
  (TCP 5000), with a radio 1/2 antenna switcher so you can choose
  which antenna it uses.
- **"I want a repeater *and* a companion on one board"** — the
  **Repeater + Companion**. Radio 1 repeats on a locked profile,
  Radio 2 serves the app. The two radios do not forward to each
  other; they are two independent nodes sharing a board.
- **"What's actually on the air around here?"** — a **Scanner**
  (Meshtastic or MeshCore flavour). Receive-only, so it can sweep
  presets/profiles without ever transmitting, holding on any preset
  where it hears traffic and decoding what it can into the terminal.

Not sure? Start with a station: as a base it can download, verify,
install, and boot any other toy from its own dashboard, and switch
back offline — trying a toy costs a reboot, not a reflash.

## Feature matrix

Shared behaviours, as of the versions in the table above. "—" means
not applicable to that toy.

| Toy | Improv Wi-Fi setup | `meshtoy.local` dashboard | Save-after-connect Wi-Fi | Catalog validate-before-cache | Settings PIN |
|-----|:------------------:|:-------------------------:|:------------------------:|:-----------------------------:|:------------:|
| Multipass Relay Station (Meshtastic) 0.12.8 | ✅ | ✅ | ✅ | — | `1234` |
| Multipass Relay Station (MeshCore) 0.9.5 | ✅ | ✅ | ✅ | — | `1234` |
| MeshCore Companion 0.1.6 | — (adopts escrow) | ✅ | — (adopts escrow) | — | none |
| Meshtastic Scanner 0.1.5 | ✅ | ✅ | ✅ | — | `1234` |
| MeshCore Scanner 0.1.5 | ✅ | ✅ | ✅ | — | `1234` |
| Multipass Repeater + Companion 0.1.4 | ✅ | — (dashboard by IP) | ✅ | ✅ | `1234` |

What those columns mean:

- **Improv Wi-Fi setup** — provision Wi-Fi from the browser over the
  serial port (the meshtoys.shop flasher offers it after install, or
  use improv-wifi.com/serial). The companion is the exception: on
  first boot it adopts Wi-Fi credentials from the shared escrow a
  base station left behind, so a board that has ever run a base
  joins the network by itself.
- **`meshtoy.local`** — the dashboard answers at
  http://meshtoy.local whichever toy is running, so you bookmark one
  address. The repeater + companion toy is the exception so far: no
  mDNS in that build, reach its dashboard by IP.
- **Save-after-connect** — new Wi-Fi credentials (Improv or the
  serial `w` prompt) are tried first and only saved — to the toy's
  own settings and the shared escrow — after a successful connect.
  On failure the previous credentials are restored; a typo can't
  strand the board off-network.
- **Catalog validate-before-cache** — a freshly fetched `toys.json`
  is validated before it replaces the cached copy, so a bad fetch
  can't poison the offline catalog. Rolled out in the repeater +
  companion toy first; the other toys gain it as they rev.
- **Settings PIN** — dashboard stats are open on the LAN; controls
  (settings, marketplace installs, firmware update) sit behind a
  4-digit code, default `1234` where a toy has one. The companion
  has no PIN.

Every toy also carries the marketplace client or can be installed by
one that does, keeps its settings in its own NVS namespace (switching
toys never loses settings), and shares the Wi-Fi credential escrow so
the next toy you boot is already on your network.

![The on-device marketplace in a station dashboard](docs/images/marketplace.png)

## First install: the meshtoys.shop flasher

A board joins MeshToys by flashing a complete factory image once over
USB serial. The web flasher at https://meshtoys.shop/flash.html does
this straight from the browser (Chrome or Edge on desktop, via Web
Serial) — for first installs and recovery. Upgrades belong in the
on-device marketplace instead, where they arrive over WiFi and keep
everything in place.

> **Warning:** a factory install resets NVS settings — Wi-Fi, MQTT,
> and the settings PIN will need re-entry afterwards. The shared
> filesystem is **not** touched: a companion's identity and contacts,
> for example, survive.

The board has no USB of its own; it talks through a 3.3 V TTL UART
adapter, and these adapters have no auto-reset. The five steps:

1. **Hold BOOT & connect.** Hold BOOT (GPIO 0 to GND) while you plug
   in the board's UART adapter, click Connect in the flasher, and
   pick the serial port. Release BOOT once installing starts.
2. **Install.** Pick a firmware on the flasher page and choose
   Install. Wait for it to finish writing.
3. **Unplug & replug.** When installing finishes, unplug the board
   and plug it back in. Without this power-cycle it stays in
   download mode and the new firmware never starts — it will look
   like nothing happened.
4. **Connect again.** Click Connect again and pick the same serial
   port — no BOOT hold this time.
5. **Set up Wi-Fi, then Visit Device.** The flasher dialog now offers
   Wi-Fi setup right in the browser (Improv) on firmwares that
   support it — pick your network there, then Visit Device to open
   the dashboard at http://meshtoy.local. No Improv? Use the serial
   `w` scan-and-pick prompt instead (115200 baud: it scans, you pick
   by number or type an SSID). Companions may also adopt Wi-Fi from
   the credential escrow on first boot.

Power note: feed the board a solid 5 V with short leads. High-power
TX pulls hard bursts, and thin USB leads brown out at 22 dBm — the
stations let you turn TX power down per radio if your supply is
marginal (11 dBm is proven stable on serial-adapter power).

<!-- TODO screenshot: docs/images/flasher-improv.png — meshtoys.shop
     flash.html with a firmware card's install dialog open at the
     Improv "Set up Wi-Fi" step (network picker visible), ideally
     showing the five-step "How to flash" section below. Use a
     throwaway/demo SSID list or blur real SSIDs. -->
![Flashing from meshtoys.shop, then Improv Wi-Fi setup in the browser](docs/images/flasher-improv.png)

## How the marketplace works

1. **Browse** — a base fetches `toys.json` and caches it on the
   device, so the catalog works offline too.
2. **Download** — the chosen toy streams over HTTPS into the on-board
   store partition, never touching the running firmware.
3. **Verify** — four checks before anything is installed: file size,
   SHA-256, image structure, and the toy's identity marker and
   revision.
4. **Switch** — install writes the idle app slot only, then a boot
   flip runs the new toy. Your other firmware stays one switch away,
   and switching back works fully offline.

## Listing a toy

Build against the spec's partition profile, embed your identity
marker, publish a release in your own repo, and open a PR bumping
`toys.json`. The full checklist is SPEC §7.

## Status

Spec v0.1 draft, eight toys in the catalog (two bases, a companion, two
scanners, the repeater + companion, the room server + companion, and
the dual room server), storefront and web flasher
live at https://meshtoys.shop. The catalog client — manifest
fetch/cache, verified download into the on-board store, install via
the switcher — is verified working on device, and every toy above
carries the marketplace web interface, so each can update itself and
be installed by any base.

---

*Designed by Chad Ringstrom, 2026.*
