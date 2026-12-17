# Attribution & provenance

This repository is a **derivative contribution** on top of prior work.

## Upstream

The ESPHome Glue-lock component in [`components/glue_lock/`](components/glue_lock/)
and the example configuration originate from:

- **@adde** — <https://github.com/addelovein/GlueHome>

That project did the Glue BLE protocol reverse-engineering and wrote the
ESPHome component, the key-bank logic, and the Home Assistant key-push/refill
tooling. The component source files here (`glue_lock.h`, `glue_protocol.h`,
`__init__.py`, `lock.py`, and the bulk of `glue_lock.cpp`) are their work,
reproduced here only so the fix below is usable as a whole.

Please consult the upstream project for licensing terms. If you are @adde and
would prefer this be distributed only as a patch against your repository (see
[`patch/`](patch/)) rather than as a copy of the component, open an issue and it
will be changed.

## Modifications in this repository

Added on top of the upstream component:

1. **Single-characteristic firmware support** (GL04A fw 0.50) — a fallback in
   the GATT discovery path when the lock exposes only `LOCK_PROTOCOL` instead of
   the three characteristics the upstream expects. This is the substance of the
   repo; see [`README.md`](README.md) and
   [`patch/single-char-fw0.50.patch`](patch/single-char-fw0.50.patch).
2. **ESPHome 2025.7.x build compatibility** — the BLE notify-registration call
   and an enlarged partition table (see README).

Modifications are not affiliated with or endorsed by Glue Home.
