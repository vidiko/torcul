---
description: Preview the media tracks torcul selects by policy, copy them without re-encoding and verify the staged file.
---

# torcul

Use torcul to preview which tracks its fixed policy selects. The Rust CLI
copies those tracks to a staging directory without re-encoding and verifies
the copy against the original. Your source file stays in place.

Start with the [track-policy CLI](guides/track-policy-cli.md) to try a dry
run with generated media. See the first implementation in
[ADR-0002](adr/0002-pipeline-architecture.md#decision-17-first-slice)
for its limits.

Language checks, applying changes to your library and
[video encoding](adr/0001-vmafx-integration.md) are planned.

## The name

Pronounce *torcul* **TOR-kul** (/ˈtɔr.kʊl/). The name shortens the Latin
*torcular*, a wine or oil press, from *torquere*, “to twist”. As a press takes
in fruit and yields a pressed product, the encode service takes in a video
stream and aims to produce a smaller encode of that same stream.
[Project naming note](../README.md) · [Wiktionary, *torcular*](https://en.wiktionary.org/wiki/torcular#Latin)

## Where to go next

- [Track-policy CLI](guides/track-policy-cli.md) walks through a dry run, a
  remux and verification using generated media.
- [Architecture decisions](adr/README.md) explain how torcul selects media
  backends and where VMAFx fits.
- [Repository](../) contains the Rust workspace, fixtures and contribution
  guidelines.
