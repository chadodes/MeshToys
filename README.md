# MeshToys

**A firmware marketplace for dual-slot ESP32 mesh devices.**

A MeshToys base firmware browses this catalog from its web dashboard,
downloads a firmware ("toy") over WiFi, verifies it against the manifest
(size, SHA-256, identity marker, image structure), installs it into the
idle app slot, and boots it — no computer, no serial cable, no NAS.
Once a toy is on the board, switching works fully offline.

- **Spec:** [SPEC.md](SPEC.md) — partition profile, toy identity rules,
  manifest schema, and base-firmware behaviour.
- **Catalog:** [toys.json](toys.json) — the live manifest a base fetches.

## The founding toys

| Toy | What it does | Repo |
|-----|--------------|------|
| Multipass Relay Station (Meshtastic) | Bridges the LongFast ⇄ LongTurbo public channels | [MultipassRelayStation](https://github.com/chadodes/MultiPassRelayStation-MT) |
| Multipass Relay Station (MeshCore) | Bridges MeshCore Canada ⇄ Private Fast profiles | [MultipassRelayStation-MC](https://github.com/chadodes/MultiPassRelayStation-MC) |

Both run on the LilyGO T-LoRa Dual and already ship the install/switch
half of the spec as their on-device protocol switcher.

**Get the board:** [T-LoRa Dual at LilyGO](https://www.lilygo.cc/3cbm9h) — *affiliate link: buying through it supports this project at no extra cost to you.*

**Board docs:** [LilyGO T-LoRa Dual wiki](https://wiki.lilygo.cc/products/t-lora-series/t-lora-dual/) — official pinout, specs, and schematic.

## Listing a toy

Build against the spec's partition profile, embed your identity marker,
publish a release in your own repo, and open a PR bumping `toys.json`.
The full checklist is SPEC §7.

## Status

Spec v0.1 draft. The catalog client (manifest fetch/cache, verified
download into the on-board store, install via the switcher) is verified
working on device in MultipassRelayStation 0.11.3 and
MultipassRelayStation-MC 0.8.3 — the catalog points at those releases.
The first non-base toy joined the catalog on 2026-12-06: the MeshCore
Companion (T-LoRa Dual) v0.1.2, which carries the same marketplace
client, so it can update itself — and be installed by any base.
Bases answer on the LAN as `meshtoy.local` (SPEC §6.5), and the
storefront lives at https://meshtoys.shop.

---

*Designed by Chad Ringstrom, 2026.*
