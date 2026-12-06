# MeshToys — Specification v0.1 (DRAFT)

*A firmware marketplace for dual-slot ESP32 mesh devices. A base firmware
browses a catalog hosted in a GitHub repo, downloads a chosen firmware
("toy") over WiFi, verifies it, installs it into the idle app slot, and
boots it — no computer, no serial cable, no NAS.*

Status: draft for review. The two founding toys (MultipassRelayStation and
MultipassRelayStation-MC) already implement the install/switch half of this
spec as their "protocol switcher"; the catalog half (manifest fetch +
download) is the new work.

---

## 1. Concepts

- **Toy** — a standalone ESP32 app image built for the shared partition
  profile (§3), carrying an identity marker (§4), listed in the catalog.
- **Base** — any toy that also implements the marketplace client (§6):
  manifest fetch/cache, staged download, verification, idle-slot install,
  and boot switching. Every toy SHOULD be a base; a toy that is not a base
  can still be installed and run, it just cannot shop.
- **Catalog** — the `toys.json` manifest in the MeshToys repo (§5). The
  repo is the storefront: listings are pull requests, review is the gate.
- **Store** — the on-device staging area (the SPIFFS partition). It holds
  exactly ONE staged image at a time (§7).

## 2. Design principles

1. **Offline after acquisition.** Downloading needs the internet; a toy
   that is staged or installed keeps working — and keeps switching — with
   no internet and no LAN services. (Standing requirement, from the
   protocol-switcher design.)
2. **The running slot is sacred.** Installs only ever write the IDLE app
   slot. A failed download or flash leaves the running firmware untouched.
3. **Verify before flash, verify before boot.** Size, SHA-256, marker,
   and image structure are all checked against the manifest before an
   image is written to a slot (§6.3).
4. **Settings isolation.** Every toy owns exactly one NVS namespace and
   never writes outside it (§4.3). Switching toys never loses settings.
5. **Firmware is trust.** A toy runs with full device privileges — this is
   bare-metal code, not a sandboxed app. The catalog review is the
   security gate; the manifest's SHA-256 is the integrity anchor.

## 3. Partition profile `tlora-dual-1280`

All toys in the catalog MUST be built against this exact partition table
(LilyGO T-LoRa Dual, ESP32-PICO-D4, 4 MB flash):

| Partition | Offset   | Size     |
|-----------|----------|----------|
| nvs       | 0x9000   | 20 KiB   |
| otadata   | 0xE000   | 8 KiB    |
| app0      | 0x10000  | 1,280 KiB|
| app1      | 0x150000 | 1,280 KiB|
| spiffs    | 0x290000 | 1,408 KiB|
| coredump  | 0x3F0000 | 64 KiB   |

Fingerprint: `partitions.bin` MD5 `a039c66cd3488176037b616b7595fe72`.
A base MUST refuse a manifest whose `partitionProfile` it does not match.

Consequences:

- Catalog artifact = the **app-only** image (OTA format), never a factory
  image. Factory images live on each project's own release page and are
  for first install / serial recovery only.
- App image size limit: ≤ 1,310,720 bytes (the slot), and ≤ ~1.35 MB to
  stage in the store.
- Firmware built on other partition layouts (e.g. upstream Meshtastic or
  MeshCore trees) cannot be listed until rebuilt against this profile.

## 4. Toy identity

### 4.1 Marker

Every toy embeds, exactly once, an ASCII marker in its image:

```
meshtoy:<toy-id> rev:<version>
```

Example: `meshtoy:multipass-meshtastic rev:0.11.0`

- `<toy-id>`: lowercase letters, digits, hyphens; matches the manifest `id`.
- `<version>`: dotted-numeric (`0.10.2`); compared component-wise,
  missing components count as 0.
- The marker is how a base identifies what is in the other slot and what
  a staged file actually is, independent of filenames.

**Legacy markers (grandfathered):** the two founding toys ship with
`multipass-proto:meshtastic rev:<v>` and `multipass-proto:meshcore
rev:<v>`. Bases MUST recognize these and map them to the toy ids
`multipass-meshtastic` / `multipass-meshcore`. New toys use `meshtoy:`.

### 4.2 Boot banner

A toy SHOULD print its marker to serial at boot, so a human with a
terminal can tell what is running.

### 4.3 NVS namespace

Each toy declares one NVS namespace in its manifest entry and MUST NOT
write outside it. Founding assignments: `multipass` (Meshtastic station),
`multipassmc` (MeshCore station). Namespace ≤ 15 characters.

### 4.4 Boot guard (crash-loop self-rescue) — SHOULD for v1

A toy SHOULD implement the boot guard so a bad toy can recover without a
serial cable:

1. Early in boot, increment a boot counter kept in RTC memory (survives
   reset, not power loss).
2. After 60 seconds of healthy runtime, clear the counter.
3. If the counter exceeds 3 (three consecutive short-lived boots), set
   the boot partition back to the other slot and restart.

Bases and featured listings adopt this first; it becomes a MUST if the
catalog opens to third-party submissions.

### 4.5 Hardware notes (T-LoRa Dual)

Toy authors targeting the founding hardware must know: the LR1121
antenna path is wired to the **high-power PA only** (force HP PA /
>14 dBm), and the board is **LDO-regulator designed** (never enable the
DC-DC regulator mode). Both have bitten before; both are one line each.

## 5. The catalog: `toys.json`

Hosted at the MeshToys repo root. Canonical fetch URL:

```
https://raw.githubusercontent.com/chadodes/MeshToys/main/toys.json
```

Schema (v1):

```json
{
  "schema": 1,
  "updated": "2026-12-06",
  "partitionProfile": "tlora-dual-1280",
  "toys": [
    {
      "id": "multipass-meshtastic",
      "name": "Multipass Relay Station (Meshtastic)",
      "description": "Relay-only bridge merging the LongFast and LongTurbo public channels, with dashboard, terminal decode, MQTT/Home Assistant and OTA.",
      "version": "0.10.1",
      "url": "https://github.com/chadodes/MultiPassRelayStation-MT/releases/download/v0.10.1/multipass-stage-e-v0.10.1-app.bin",
      "size": 1154640,
      "sha256": "cfecd9282e531e496ff6111472ea5b7a7c741d087a9d15aacb1651404bcec880",
      "marker": "multipass-proto:meshtastic",
      "nvsNamespace": "multipass",
      "type": "station",
      "base": true
    }
  ]
}
```

Field rules:

- `url` points at a GitHub Release **app** asset in the toy's own repo.
  (Release downloads redirect; see §6.2.)
- `size` and `sha256` describe that exact asset. A listing update is a
  new release + a manifest PR bumping `version`/`url`/`size`/`sha256`
  together — never mutate a published asset in place.
- `marker` is the marker prefix the image must contain (without the
  ` rev:` part); the rev parsed from the image must equal `version`.
- `base: true` advertises that the toy implements §6.
- `type` classifies what kind of firmware the toy is: `station`
  (infrastructure — a relay/base implementing §6), `companion`
  (a client node that serves a phone app), or `scanner`
  (a receive-only monitor that listens and decodes but never
  transmits; added 2026-12-06 with the Meshtastic Scanner).
  Added within schema 1 as
  an additive field: existing parsers ignore it, and firmwares
  forward it in their served catalog as they rev. New values are
  added here as new kinds of toys appear; UIs may group or label by
  it (the storefront does).

## 6. Base firmware behaviour

### 6.1 Manifest fetch and cache

- "Marketplace" card in the dashboard (behind the settings unlock, like
  firmware update — downloading code is a settings-grade action).
- Refresh fetches the canonical URL over HTTPS and caches the raw JSON
  in the store partition (`/toys.json`). With no internet, the cached
  copy is used and the card says how old it is.
- A manifest whose `schema` or `partitionProfile` is not understood is
  rejected whole, with the reason shown.

### 6.2 Download

- Stream the asset to `/toy.tmp` in the store, showing progress.
  GitHub release URLs answer with an HTTP redirect to a signed asset
  URL; the fetcher MUST follow redirects (up to 5).
- On completion rename to `/toy.bin`. A partial or failed download never
  clobbers an existing staged image.
- TLS: HTTPS transport; integrity does not rest on TLS alone (§6.3).
  Pinning the manifest's SHA-256 is the anchor. (Manifest signing is a
  v2 hardening item, §8.)

### 6.3 Verification (all four, in order)

1. **Size** equals the manifest `size`.
2. **SHA-256** of the staged file equals the manifest `sha256`.
3. **Image structure**: segment-table walk proves a standalone app
   image whose computed length matches the file size (the switcher's
   existing check; factory images fail here by design).
4. **Marker**: the declared marker is present and its parsed rev equals
   the manifest `version`.

Any failure deletes the staged file and reports which check failed.

### 6.4 Install and switch

- Install writes the staged image to the **idle slot only**, using the
  OTA Update flow, then offers **Switch** (set boot partition + reboot)
  — the same two-step the switcher already uses, so an install can be
  staged and verified before committing to the reboot.
- The base MUST be able to report, for each catalog toy, one of:
  **Running**, **Installed** (marker found in the other slot, with rev),
  **Update available** (manifest version newer than installed rev),
  **Staged**, or **Not installed**.
- A base update is not special: the running firmware's own successor is
  installed to the idle slot like any toy, and takes over on Switch.

### 6.5 Loader discovery

A base MUST advertise itself on the local network with the mDNS
hostname **`meshtoy`** (i.e. its dashboard answers at
`http://meshtoy.local`), and SHOULD use the same name as its WiFi/DHCP
hostname. One fixed address for the loader, whichever base or protocol
is currently running — users bookmark `meshtoy.local` once and always
reach the device that loads the toys. (MQTT topics, discovery names and
toy identities keep their own per-toy names; only the network hostname
is standardised. The founding bases adopted this in MT 0.11.1 / MC
0.8.1, replacing their per-protocol `multipass.local` /
`multipassmc.local` names.)

### 6.6 The store is shared

The marketplace staging slot is the same store the protocol switcher
uses for its partner image — the partition fits one image, so staging a
download replaces the stored partner and vice versa. The UI must say
which toy (and rev) the store currently holds. Installed toys are
unaffected; the store is only a fallback source for re-flashing a slot.

### 6.7 WiFi credential escrow and the pre-switch check

A switched-to firmware that boots with no WiFi credentials is stranded:
no dashboard, no marketplace, recovery only by serial cable (learned
2026-12-06, twice). The ecosystem therefore keeps a shared credential
escrow that every participating firmware maintains:

- NVS namespace `meshtoy`, keys `wssid` / `wpass`.
- Whenever a firmware's own WiFi credentials are set or changed, it
  MUST mirror them into the escrow.
- At boot, a firmware whose own credentials are empty MUST adopt from
  the escrow before giving up on WiFi. (Legacy fallback: the founding
  stations' own namespaces — `multipass` keys `wssid`/`wpass`,
  `multipassmc` keys `ssid`/`pass` — which the companion toy's v0.1.1
  adoption already reads; the escrow supersedes them as firmwares rev.)
- **Pre-switch check:** when the user arms a Switch and the escrow is
  empty, the page MUST first prompt for an SSID and password and store
  them to the escrow, so the incoming firmware can adopt them on its
  first boot. When the escrow is populated, the switch proceeds and
  the page notes the incoming firmware can adopt the escrowed
  credentials if it has none of its own.

The escrow lives in NVS, not the filesystem: filesystem formats and
DataStore erases must not be able to take the credentials down with
them. (The 2026-12-06 rescue-erase that cleared station NVS namespaces
is the counterexample that motivates keeping a deliberate, single,
well-known namespace every firmware re-mirrors on change.)

### 6.8 The `/flash` page (manual OTA back door)

Every MeshToys web UI SHOULD serve a `/flash` page: a plain file
chooser that accepts an app image and writes it **directly to the idle
app slot** (the Update mechanism), bypassing the catalog and the
store. This is the recovery and experimentation path for builds that
are not in the catalog — and, on firmwares whose filesystem store
cannot hold a full image, the only OTA path at all.

- Sanity checks before writing: valid ESP32 image structure, size
  ≤ idle-slot size. Marker/profile checks are NOT required — it is a
  back door — but the page MUST say so, and say which slot will be
  written.
- After a verified write, the page offers Switch (boot the new image)
  or staying put; the previous firmware remains in the other slot.
- Access follows the hosting firmware's existing posture (stations:
  behind the settings unlock; the companion toy v1: LAN-open like the
  rest of its page).

### 6.9 The running toy's own update callout

The marketplace MUST call out the currently running toy explicitly at
the top of its UI, in plain language:

- Newer catalog version: **"Currently running \<name> vX.X — update
  available (vY.Y)"** with a single **Update** action that runs the
  whole pipeline (download, verify, install to the idle slot, reboot
  into it) with progress shown — not the bare Download → Switch
  two-step the catalog list uses for other toys.
- Same version: "Currently running \<name> vX.X — up to date."

The catalog list below keeps the per-toy statuses for everything else;
the callout exists so the common case — updating the firmware you are
looking at — reads at a glance and takes one click.

## 7. Listing a toy (author checklist)

1. Build against the §3 partition profile; confirm the partitions.bin
   MD5 matches the fingerprint.
2. Embed the §4.1 marker; declare your §4.3 namespace (check the
   manifest for collisions).
3. Publish a GitHub Release in your repo with the app image as an asset.
4. Open a PR to MeshToys adding/bumping your `toys.json` entry.
5. Review verifies: URL reachable, asset size/SHA-256 match the entry,
   marker present in the asset with the matching rev, image passes the
   §6.3 structure check, image ≤ slot size.
6. Copy the factory image into the MeshToys repo under bins/ and bump
   the matching manifest-*.json version (the web flasher at /flash.html
   serves these; release assets can't be used — no CORS).

## 8. Open questions / v2 candidates

- **Manifest signing** (e.g. a detached signature verified against a key
  baked into base firmwares) — removes the last trust in transport.
- **Trial boot with bootloader rollback** — needs
  `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE` in the bootloader build, which
  the stock Arduino-ESP32 prebuilt does not ship; the §4.4 boot guard is
  the v1 substitute.
- **More partition profiles** (other boards) — the manifest already
  carries the profile name; a base filters to its own.
- **Multiple staged images** — needs a bigger store partition, i.e. a
  new partition profile and a factory reflash to adopt.
- Whether non-base toys may be listed before the boot guard is a MUST.

---

*MeshToys is a Chad Ringstrom project. Founding toys:
[MultipassRelayStation](https://github.com/chadodes/MultiPassRelayStation-MT) ·
[MultipassRelayStation-MC](https://github.com/chadodes/MultiPassRelayStation-MC)*
