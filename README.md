# Glue GL04A fw 0.50 — single-characteristic BLE fix (ESPHome)

Local, cloud-free control of an **abandoned Glue smart lock** from Home Assistant
over Bluetooth LE — and specifically a fix that makes it work on **older/newer
lock firmware that exposes the lock protocol through a single GATT
characteristic**, where the stock ESPHome component bails out with:

```
[E][glue_lock]: Missing Glue characteristics (tried all candidate services)
```

If you have a Glue lock that connects fine over BLE but refuses to operate with
that error, this repo is for you.

> **Status:** verified working end-to-end on a **GL04A, firmware 0.50**
> (serial `GL04A.AL1736.xxxx`). Both unlock and lock were confirmed on the
> physical lock, a real single-use key was consumed, and the bank refilled.

---

## Background

This builds on the excellent reverse-engineering and ESPHome component by
**@adde** — <https://github.com/addelovein/GlueHome>. That project drives the
Glue lock as a native Home Assistant `lock` entity, authenticating with
single-use offline keys that Home Assistant pushes to the ESP32 (the ESP holds
no cloud credentials). **All credit for the protocol work and the component is
theirs.** See [`NOTICE.md`](NOTICE.md).

This repo is a small, focused contribution on top of that: a compatibility fix
for a firmware variant the upstream component didn't handle, plus the full
debugging write-up so others don't have to repeat it.

## The problem

The upstream component was validated against **GL04A firmware 0.32**, whose
custom BLE service carries **three** characteristics:

| Characteristic | UUID | Role |
| --- | --- | --- |
| `LOCK_PROTOCOL` | `e4b264d7-4e56-424f-8b5c-d4089ea216ef` | command/response — write + **indicate** |
| `WAKE_UP` | `94a8dfd9-49f7-4365-95d2-d2b94624b72c` | wake (raw `0x01`) — write-with-response |
| `HOST_READY` | `8e939cff-3d83-4f61-8eb9-b5f25d39c15c` | wake ack — **notify** |

The component looks up all three under the lock service
(`fec3892f-e506-4956-89c8-9bb5934e3121` on GL04) and gives up if any is missing.

**Firmware 0.50 does not have three characteristics.** Its service exposes
**only `LOCK_PROTOCOL` (`e4b264d7…`)** — wake, commands *and* responses all go
through that one characteristic. So the three-characteristic lookup always
fails, and the lock never operates.

### Evidence (GATT dump from the lock, fw 0.50)

Captured by raising the ESPHome `logger` to `VERY_VERBOSE` and connecting:

```
Service UUID: 0x1800                                   start 0x1  end 0x7
Service UUID: 0x1801                                   start 0x8  end 0xb
Service UUID: FEC3892F-E506-4956-89C8-9BB5934E3121     start 0xc  end 0x10
Service UUID: 0x180A                                   start 0x11 end 0xffff
  characteristic E4B264D7-4E56-424F-8B5C-D4089EA216EF  handle 0xe  properties 0x2a
```

The custom service `FEC3892F` spans only handles `0xc–0x10` — just enough for
**one** characteristic (`E4B264D7`, properties `0x2a` = READ + WRITE +
INDICATE) and its CCCD. There is no `WAKE_UP` and no `HOST_READY`.

## The fix

If the three-characteristic lookup fails, fall back to **single-characteristic
mode**: point the lock / wake / ready handles all at `LOCK_PROTOCOL`, and
register for indications on it just once. The rest of the state machine already
routes every write and every response through those handle variables, and the
wake step already has a short timed fallback — so no further changes are needed.
Wake (`0x01`), login and operate are simply written to the one characteristic,
and every response arrives as an indication on it.

```cpp
if (!lc || !wc || !rc) {
  // Single-characteristic firmware (e.g. GL04A fw 0.50): the lock exposes only
  // LOCK_PROTOCOL (write + indicate). Wake, commands and responses all share
  // that one characteristic; there is no separate WAKE_UP / HOST_READY char.
  for (const char *svc_uuid : CANDIDATE_SERVICES) {
    const auto svc = esp32_ble::ESPBTUUID::from_raw(svc_uuid);
    auto *l = parent()->get_characteristic(svc, lp);
    if (l) {
      lc = wc = rc = l;
      ESP_LOGI(TAG, "Single-characteristic Glue lock under service %s", svc_uuid);
      break;
    }
  }
}
```

The registration is then guarded so the shared characteristic is only
registered once (`rc->handle != lc->handle`). The three-characteristic firmware
path is completely unchanged.

The full change is in [`patch/single-char-fw0.50.patch`](patch/single-char-fw0.50.patch),
and already applied to the component in [`components/glue_lock/`](components/glue_lock/).

### Verified flow (fw 0.50, instrumented run)

```
Single-characteristic Glue lock under service fec3892f-e506-4956-89c8-9bb5934e3121
TX cmd=0x00 raw=1  handle=0xe  data=01                 (wake)
RX handle=0xe  len=9  (wake ack)
TX cmd=0x19        handle=0xe  (login, offline key)
RX handle=0xe  data=19 09 00 .. .. .. 00 ..            (login status 0x00 = SUCCESS)
TX cmd=0x32        handle=0xe  data=32 .. .. .. 00 ..   (operate: unlock)
RX handle=0xe  data=32 09 00 .. .. .. 00 ..            (operate status 0x00 = SUCCESS)
'Varaston ovi': Sending state UNLOCKED
```

A single-use key was consumed (bank 5 → 4), confirming this is a genuine
authenticated unlock, not a replay.

## Using it

1. **Apply the fix** — either copy [`components/glue_lock/`](components/glue_lock/)
   into your ESPHome config, or apply the patch to your copy of the upstream
   component:
   ```sh
   git apply patch/single-char-fw0.50.patch
   ```
2. **Configure** — see [`example/glue-lock.example.yaml`](example/glue-lock.example.yaml).
   Fill in the lock's BLE MAC and your lock UUID. Keys are pushed from Home
   Assistant via the `add_key` service; see the upstream project for the HA-side
   refill worker.
3. **Flash** a plain **ESP32** (classic WROOM-32 / ESP32-D0WD; it needs BLE +
   WiFi — not an ESP8266, not an S2). After the first USB flash you can update
   over the network (`ota:` / `esphome upload … --device <ip>`).

### Two gotchas we also hit (ESPHome 2025.7.x)

Independent of the firmware issue, building the upstream component on the
ESPHome version available on PyPI needed two tweaks (both already in this repo's
component / example):

- **BLE notify API** — `parent()->register_for_notify(handle)` isn't present on
  `BLEClient` in 2025.7.x; it's replaced with the ESP-IDF call
  `esp_ble_gattc_register_for_notify(get_gattc_if(), get_remote_bda(), handle)`.
  (Same hunk as the fix patch.)
- **Partition table** — the firmware is ~1.89 MB and overflows the default
  1.75 MB app partition. Use the enlarged table in
  [`example/partitions_glue.csv`](example/partitions_glue.csv), referenced from
  YAML via:
  ```yaml
  esphome:
    platformio_options:
      board_build.partitions: partitions_glue.csv
  ```
  (On the Arduino framework ESPHome sets `board_build.partitions` but does not
  copy the CSV into the build dir, so give an absolute path or keep the CSV
  beside the YAML.)

## Caveats

- Keys are **single-use and capped at 5** in the on-device bank. While Glue's
  cloud still answers, a burned key is refilled using your account API key. If
  Glue shuts the cloud down, you're limited to the keys you've stored. (True
  cloud independence would need an nRF52 flash dump — out of scope here.)
- GL04 hardware reports no bolt-position, so the HA `lock` entity is
  *optimistic* (assumed state). The last operated state (locked/unlocked) is
  persisted to flash and **restored on boot**, so a reboot no longer leaves the
  entity showing *unknown* until the next operation.
- **Not affiliated with or endorsed by Glue Home.** This is independent
  interoperability work for locks their owners already possess. Use at your own
  risk.
