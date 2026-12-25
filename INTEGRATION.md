# TrxNet Integration Profile

**A normative, form-independent profile for TrxNet devices.**

This document defines *how* a device should expose TrxNet — its settings, its
publish/subscribe roles, and its diagnostics — so that every device in the
remoteQTH family behaves consistently regardless of its user interface (web page,
LCD menu, serial console, headless). The wire protocol and the library API are
specified in [README.md](README.md); this document sits one layer above and
prescribes the *application-level contract*.

It is derived from a survey of seven shipping implementations
(WIF, OI3, ROT, DIN, WX, INK, ANT) and is intended to be the convergence target
they are refactored toward.

---

## 1. Scope and conformance keywords

The keywords **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are
used as in RFC 2119.

- **MUST** requirements are needed for *interoperability* — a device that
  violates one can silently break the network for others (wrong enable
  semantics, wrong topic direction, wrong payload encoding).
- **SHOULD** requirements are for *consistency* of configuration and diagnostics
  across the fleet. A device with no display or no web UI MAY omit the *form* of
  a SHOULD, but MUST still honour the underlying data/behaviour where it applies.

"Form-independent" means: this profile prescribes **settings, functions and
data**, never **how** they are rendered. A setting defined here as
`publish_enable` may be a web checkbox, an LCD menu item, or a serial command —
the profile does not care, as long as the semantics match.

---

## 2. Device identity and naming

Every device has a **type** and a **NET_ID**, combined into a network name.

```
name = "<TYPE>.<NET_ID as 2-digit lowercase hex>"     e.g.  WIF.01, OI3.ff, ROT.0a
```

- **TYPE** is fixed by the firmware (a short 2–3 char string). It is **not** a
  user setting. It MUST be stable for a given product.
- **NET_ID** is a user setting, `uint8_t`, range `0x00`–`0xff`. `0x00` is the
  reserved **disabled sentinel** (see §3).
- The name MUST be assembled at runtime (from EEPROM/NVS), not hard-coded, and
  passed to `net.begin(name)`. Max length `TRXNET_MAX_DEVICE_NAME - 1` (31).

### Reserved type prefixes

| TYPE  | Device                              |
|-------|-------------------------------------|
| `WIF` | WIFILT (`705` up to FW 20261224.3)   |
| `OI3` | Open Interface III (k3ng CW keyer)  |
| `ROT` | IP-rotator                          |
| `DIN` | ETH DIN-rail dev kit (TrxNetSwitch) |
| `WX`  | Weather station                     |
| `INK` | e-ink telemetry display             |
| `ANT` | AntHub-NET antenna matrix           |
| `PA`  | EXPERT 1K-FA linear amplifier       |
| `RTY` | RTTY text-stream listener / recorder (Python, wifilt `tools/`) |
| `JTY` | JTTY stream listener (Python, wifilt `tools/`) |
| `LTX` | local-trx — PC audio + remote rig control for wifilt (C++, wifilt `local-trx/`) |

New types MUST NOT collide on their first 4 characters with an existing type
(priority prefixes match on ≤4 chars — see §5).

---

## 3. Enable model

A device decides whether to join the network from **two** settings that combine
with a hard interlock.

| Setting  | Type   | Meaning                                             |
|----------|--------|-----------------------------------------------------|
| `net_id` | uint8  | Device ID; `0x00` = disabled sentinel.              |
| `enable` | bool   | Master on/off switch for the TrxNet stack.          |

**Rules (MUST):**

1. The device joins the network — i.e. calls `net.begin()` — **iff**
   `enable == true` **AND** `net_id != 0x00`.
2. When `net_id == 0x00`, `enable` is **forced off and locked**: the UI MUST
   present it as un-togglable (greyed/read-only), and firmware MUST treat any
   attempt to set `enable = true` while `net_id == 0` as a no-op.
3. `enable` and `net_id` are **independent stored values**. Turning a device off
   via `enable` MUST preserve its `net_id`, so the previously configured ID
   returns when it is re-enabled. (This is why a bare sentinel is not enough.)

> **Rationale.** The sentinel alone (used today by WIF/OI3) cannot express
> "disabled but remember my ID". A separate enable flag alone (WX byte 35) lets
> a user create the nonsensical state *enabled with ID 0*. Combining them, with
> the sentinel as a hard interlock over the flag, gives both a persistent ID and
> a coherent off state.

Devices for which TrxNet is only **one of several transports** (INK: MQTT vs
TrxNet; DIN: TrxNetSwitch is one module mode) MAY gate the whole stack behind a
higher-level mode selector, but once TrxNet is the selected transport they MUST
still honour §3.1–§3.3 within that branch.

---

## 4. Canonical settings

Every TrxNet device MUST expose the following logical settings. Only the
**names, types, ranges, defaults and semantics** are normative — the **physical
storage** (EEPROM offset, NVS key) is left to the device, and legacy layouts are
not required to move. New ESP32 devices SHOULD use these exact NVS key names.

| Key                 | Type          | Range / format                | Default            | Notes |
|---------------------|---------------|-------------------------------|--------------------|-------|
| `net_id`            | uint8         | `0x00`–`0xff`                 | product-specific   | `0x00` = disabled (§3). |
| `enable`            | bool          | on/off                        | `off`              | Locked off when `net_id==0` (§3). |
| `port`              | uint16        | `1`–`65534`                   | `5683`             | Same on all peers; different port = separate network. |
| `publish_enable`    | bool          | on/off                        | role default (§6)  | Gates the outbound (state) direction. |
| `subscribe_enable`  | bool          | on/off                        | role default (§6)  | Gates the inbound (command) direction. |
| `priority_prefixes` | string        | space-separated, ≤8×4 chars   | product-specific   | See §5. Empty = feature off. |

- A device MUST NOT invent a differently-named setting for the same concept
  (e.g. `proto`, `Configuration==4`, enable-byte-35 all collapse into
  `net_id`+`enable` per §3).
- `publish_enable` / `subscribe_enable` MUST only be shown for directions the
  firmware actually supports (§6).
- Devices MAY add product-specific settings beyond this core (e.g. **target
  bindings**, §9) — but the six keys above are the shared vocabulary.

---

## 5. Priority prefixes

`priority_prefixes` protects high-value peers from eviction when the peer table
(`TRXNET_MAX_PEERS`) fills — critical on the AVR node (OI3, table = 8), harmless
on ESP32 (table = 24). It maps directly onto
`TrxNet::setPriorityPrefixes()`.

**Canonical format (MUST):**

- A single **space-separated** string, e.g. `"OI3 ANT ROT"`.
- Up to **8 prefixes**, each up to **4 characters** (`TRXNET_MAX_PRIO_PREFIX_LEN`).
- Normalised: trim, collapse internal whitespace, upper-case, clamp each token to
  4 chars and the list to 8 tokens. Stored form == applied form.
- Matched with `strncmp` (prefix match), so `"WIF"` matches `WIF.01`, `WIF.ff`, …
- Tokenised into a **stable buffer** whose lifetime ≥ the `TrxNet` object
  (spaces replaced by `\0`, pointer array handed to the library). The library
  keeps the pointers — they MUST NOT dangle.
- An empty string means **feature off** (`setPriorityPrefixes(NULL, 0)`).

`setPriorityPrefixes()` MUST be called **before** `begin()`.

> **4 chars is enough.** Real names are `TYPE.NN` where TYPE is 2–3 chars, so a
> 4-char prefix uniquely selects a type (and the README's 6-char `"IC-705"`
> example is longer than any real name `WIF.01`).

### Recommended library extension (see §10)

Today every device re-implements this normalisation with different limits
(8×8, 3×8, 8×5, 32-char). The profile RECOMMENDS moving it into the library:

- define `TRXNET_MAX_PRIO_PREFIX_LEN` (= 4) as the canonical clamp, and
- provide a helper that parses a space-separated string into the stable buffer
  + pointer array, so all devices share identical behaviour.

Until that lands, each device MUST implement the §5 rules identically.

---

## 6. Publish / subscribe split

TrxNet traffic is split into two independent directions, each with its own
runtime switch.

### 6.1 Topic direction convention (MUST)

| Topic form | Direction | Meaning                    | Examples |
|------------|-----------|----------------------------|----------|
| `/x`       | **state** | published by the *owner* of the value | `/hz`, `/mode`, `/gpio`, `/azimuth`, `/temp` |
| `/s-x`     | **command** (set-point) | subscribed by the *target* device | `/s-hz`, `/s-mode`, `/s-gpio`, `/s-azimuth`, `/s-cw` |

`s-` reads as "set". A device publishing `/hz` announces *its* frequency; a
device subscribing `/s-hz` accepts a *commanded* frequency. This makes the two
directions machine-separable and lets the two switches below be defined cleanly.

### 6.2 The two switches (MUST)

- **`publish_enable`** gates the **outbound state** direction: periodic
  `publish("/x", …)`, change-driven publishes, **and** the new-peer greeting
  snapshot (`onPeerAdded` → `publishTo`). When off, the device announces its
  presence (discovery keepalive still runs) but sends **no** state.
- **`subscribe_enable`** gates the **inbound command** direction: the device
  registers its `/s-x` subscriptions only when on. When off, it does not act on
  commands.

Notes:

- Discovery/keepalive and diagnostics (§8) run whenever the stack is enabled
  (§3), independent of both switches.
- A device MUST expose only the switches for directions it implements:
  a publish-only node (WX) hides `subscribe_enable`; a subscribe-only node (INK)
  hides `publish_enable`.
- The greeting snapshot is part of the **publish** direction — it MUST NOT be
  sent when `publish_enable` is off.

### 6.2b More than one publisher of the same `/x` (MUST)

A state topic is owned by *a* device, not by *the* device: `/hz` is published by
both `WIF` and `OI3`, and any subscriber that follows it blindly follows
whichever spoke last. A device that acts on a state topic — tunes to it, steps a
rotator to it, switches an antenna on it — **MUST** therefore be able to
restrict which peer it accepts that topic from, by name, and the setting **MUST**
be reachable in the same place as `subscribe_enable`.

An empty restriction means "any peer", which is the right default for a display
and the wrong one for anything that moves. The peer name in a packet is
**unsigned**: this is a guard against a misconfigured device, not against an
attacker.

### 6.3 Recommended code structure (SHOULD)

Mirror the split in code with two functions:

```cpp
void publishState();   // one place that emits every /x this device owns
void subscribeAll();   // one place that registers every /s-x this device accepts
```

`publishState()` is called both periodically/on-change **and** from the
per-peer greet drain, so a newly joined peer gets the full state snapshot with
no duplicated topic list. `subscribeAll()` is called once from setup after
`begin()`.

---

## 7. Topic contract and payload encodings

All payloads are **raw little-endian bytes**; the library never interprets them.
Every callback MUST guard length (`if (len < sizeof(T)) return;`). The
authoritative encoding tables live in [README.md](README.md#conventions); the
canonical set is summarised here with its direction:

| Topic       | Dir | Type      | Encoding                              |
|-------------|-----|-----------|---------------------------------------|
| `/hz`       | pub | uint32    | frequency in Hz                       |
| `/mode`     | pub | uint8     | ICOM CI-V mode byte                   |
| `/flags`    | pub | uint16    | bitfield                              |
| `/azimuth`  | pub | uint16    | degrees                               |
| `/elevation`| pub | uint16    | degrees                               |
| `/gpio`     | pub | uint8[2]  | DIN: [output map, applied input]; confirm on byte 1 (old DIN: 1 byte) |
| `/temp`     | pub | int16     | °C × 100                              |
| `/hum` `/press` `/rain` `/winddir` `/windavg` `/windmax` | pub | uint16 | scaled ints (see README WX table) |
| `/s-hz`     | sub | uint32    | commanded frequency                   |
| `/s-mode`   | sub | uint8     | commanded CI-V mode                   |
| `/s-azimuth`/`/s-elevation` | sub | uint16 | commanded degrees          |
| `/s-gpio`   | sub | uint8     | commanded 8-bit output map            |
| `/s-cw`     | sub | char[]    | CW/text, `TRX_CON`; single byte `0xFF` (what `WIF` sends) or `0x03` = "stop sending" — OI3 acts on both; an earlier draft said `0x00` |
| `/s-ptt`    | sub | uint8     | 1 = key / renew the PTT lease, 0 = unkey now — `TRX_NON` only (§7.3) |
| `/ptt`      | pub | uint8     | 0/1 — PTT state of the `/s-ptt` lease, to the commanding peer (§7.3) |
| `/wl-host`  | pub | uint8[11+n] | state of the machine running native wifilt, to the OI3 (§7.4) |
| `/pa-flags` | pub | uint16    | amplifier state, bit map below |
| `/fwd`      | pub | uint16    | forward power, W × 10 (instantaneous, not a peak) |
| `/ref`      | pub | uint16    | reflected power, W × 10 (instantaneous) |
| `/swr`      | pub | uint16    | SWR × 100; `0` = unknown, `65535` = infinite |
| `/band`     | pub | uint8     | band in metres: 160, 80, 40, 30, 20, 17, 15, 12, 10, 6 |
| `/pa-temp`  | pub | int16     | amplifier temperature, °C × 100 — same encoding as `/temp`, separate topic |
| `/pa-src`   | pub | char[]    | device name of the peer whose `/hz` the amplifier follows (§6.2b); empty = none |
| `/s-on`     | sub | uint8     | 0/1 — mains / standby of a whole device |
| `/s-operate`| sub | uint8     | 0 = STANDBY, 1 = OPERATE |
| `/s-full`   | sub | uint8     | 0 = half power, 1 = full power |
| `/s-tune`   | sub | uint8     | 1 = start tuning (momentary; 0 is a no-op) |
| `/rtty1` `/rtty2` | pub | uint8 + char[] | RTTY decoder 1 / 2 text: `[seq][ASCII 1–63 B]`, `TRX_NON`, only to subscribers (§7.1) |
| `/rtty-tx`  | pub | uint8 + char[] | RTTY transmitted text, `[seq][ASCII 1–63 B]` at TX start; `[seq][0x00]` = TX aborted (§7.1) |
| `/s-rtty`   | sub | uint8     | 1 = subscribe to / renew the three RTTY topics, 0 = unsubscribe (§7.1) |
| `/jtty-rx`  | pub | struct    | JTTY decoded text: `[seq][msgId][flags][audioHz u16 LE][snr i8][ASCII 0–58 B]`, `TRX_NON`, only to subscribers (§7.2) |
| `/jtty-tx`  | pub | uint8 + char[] | JTTY transmitted text, `[seq][ASCII 1–63 B]` per committed segment; `[seq][0x00]` = TX aborted (§7.2) |
| `/s-jtty`   | sub | uint8     | 1 = subscribe to / renew the two JTTY topics, 0 = unsubscribe (§7.2) |

`/pa-temp` is deliberately not `/temp`. The encoding is identical — one shape
for a temperature whatever measures it — but `/temp` is the WX node's outdoor
reading, and a subscriber or monitor that met both under one name would report
an amplifier heatsink as the weather. Same reasoning as `/flags` vs `/pa-flags`
below. The publisher converts: the SPE amplifier reports whole degrees in
either °C or °F (Rev. 2.0 `FLAGS` bit 7 selects; Rev. 1.0 does not say, and °C
is assumed), and what goes on the wire is always °C × 100.

`/pa-flags` carries the amplifier's state. Its low byte is the amplifier's own
FLAGS byte, passed through unchanged, so a reading can be checked against the
SPE protocol document directly:

| bit | meaning | | bit | meaning |
|----|---------|---|----|---------|
| 0 | TUNE | | 7 | always 0 — means two different things by amplifier revision |
| 1 | OPERATE | | 8 | ON — the device is powered and running |
| 2 | TX | | 9 | LINK — telemetry is arriving |
| 3 | ALARM | | 10 | REV2 — protocol revision of the amplifier |
| 4 | FULL | | 11 | PINNED — the `/hz` source is fixed by configuration (§6.2b) |
| 5 | CONTEST | | 12–15 | reserved, zero |
| 6 | BEEP | | | |

`/pa-src` is the other half of §6.2b: the amplifier chooses whose `/hz` it
acts on, and says so, because a panel showing the amplifier beside a radio
cannot tell which radio otherwise. It names the peer whose `/hz` was last
accepted, or before that the configured source; with bit 11 clear it is only
whoever moved last and can change with the next `/hz`.

A new topic MUST follow §6.1 direction naming and MUST document its encoding
here before use across devices.

`TRX_CON` (retransmit-until-ACK) MUST be used for text/command payloads that must
not be lost (`/s-cw`, greeting snapshots). `TRX_NON` (fire-and-forget) SHOULD be
used for periodic telemetry where the next update supersedes a lost one.

### 7.1 RTTY text stream — `/rtty1` `/rtty2` `/rtty-tx` (`WIF`, since FW 20260925)

The interface publishes the text of both its RTTY decoders and every RTTY
transmission for analysis on another device. Off by default (DATA → RTTY-ICOM →
SETTINGS → *TrxNet text stream*), and even when on it is **not** broadcast:

- A listener sends `/s-rtty` = `1` to the interface (`publishTo` by name, or
  `publish`), and repeats it every 30 s. The subscription lapses 90 s after the
  last one; `0` ends it at once. At most 4 listeners; a fifth is refused.
- The interface resolves the sender by IP from its peer table, so the listener
  must be a discovered peer first (announce like any node) -- and there can be
  only one listener per IP address: a second one on the same host is taken for
  the first, renews its subscription and receives nothing.
- Packets go to each listener with `publishTo(..., TRX_NON)`. **Not** CON: `/s-cw`
  and `/s-lptune` share the one pending queue, and a listener gone without
  unsubscribing would fill it with retransmits for the whole lease.
- Payload `[seq uint8][ASCII]`; `seq` counts per topic and wraps. A skipped
  number is a lost packet or characters the interface dropped. No terminator,
  no NUL inside text; on `/rtty-tx` a payload of `[seq][0x00]` alone means the
  transmission was aborted (by the operator or a fault) and the rest did not go
  out. For an external FSK keyer it means "abort was requested".
- `/rtty1` / `/rtty2` carry exactly what the decoders hand the RX tape,
  including `\r` `\n`, after whatever squelch the decoding page applies (the
  QRPlog palette runs without one, so noise comes through too).

A listener takes type `RTY` (§2). The interface should list `RTY` in its
priority prefixes (§5): the stream goes to a listener by name, so one evicted
from a full peer table stays subscribed and receives nothing.

A reference listener is `tools/rtty-stream-listen.py` (`RTY.fe`) in the wifilt
repository; `tools/rtty-stream-record.py` (`RTY.01`) records `/rtty1` and
`/rtty2` to two files per day for analysis.

### 7.2 JTTY stream — `/jtty-rx` `/jtty-tx` (`WIF`, since FW 20261029)

The same arrangement as §7.1 for the JTTY mode (WSJT-X 3.2's asynchronous
4-GFSK keyboard mode): off by default (DATA → JTTY → SETTINGS → ADVANCED →
*TrxNet text stream*), `/s-jtty` = `1` subscribes or renews every 30 s, the
lease lapses after 90 s, at most 4 listeners, one per IP, `TRX_NON`.

- JTTY arrives in whole frames, not characters, so `/jtty-rx` carries records:
  `[seq u8][msgId u8][flags u8][audioHz u16 LE][snr i8][ASCII 0..58 B]`.
  `flags` bit 0 = end of message. `msgId` numbers the messages being received
  (it wraps); a listener appends each packet's text to its `msgId` and closes
  it on the EOM flag. One packet is what a message gained since the last one --
  usually one 1.888 s frame's worth; a longer gain is split, EOM on its last
  piece. An EOM packet may carry no text at all.
- `audioHz` is the lowest tone's audio frequency, as WSJT-X shows it; `snr` is
  the message's SNR in 2500 Hz, dB.
- `/jtty-tx` is `[seq][ASCII]` per segment committed to the air -- a whole
  message, or each piece of a live-entry transmission as it is typed (filler
  is not sent). `[seq][0x00]` alone = the transmission was aborted.
- `seq` counts per topic and wraps; a skipped number is a lost packet or one
  the interface dropped because its queue was full.

A listener takes type `JTY` (§2). The reference listener is
`tools/jtty-stream-listen.py` (`JTY.fe`) in the wifilt repository.

### 7.3 PTT lease — `/s-ptt` `/ptt` (`OI3`, since FW 20261031)

Remote PTT for audio modes (JS8, WSPR, SSB) where the device holding the
radio's PTT line is not the one producing the audio — `LTX` keying an `OI3`.
A lost packet must never leave a transmitter keyed, so PTT is a lease, not a
switch:

- The commander sends `/s-ptt` = `1` with `publishTo`, and repeats it every
  300 ms while it wants PTT (MUST be ≤ 500 ms). It sends `0` to release, and
  SHOULD repeat the `0` twice within 200 ms — only while it is still released.
- Always `TRX_NON`. A `TRX_CON` retransmit of a `1` arriving after the `0`
  would key the radio again.
- The target MUST unkey when no `1` has arrived for 1500 ms, and MUST keep
  running `loop()` while keyed through `/s-ptt` — otherwise it never reads the
  `0` or notices the lease lapse.
- The first peer that keys holds the lease until it releases or the lease
  lapses; `/s-ptt` from any other peer is ignored meanwhile.
- The target MUST refuse — stay unkeyed — while its own PTT is already active
  (CW from its keyer or paddle, `/s-cw`) or an interlock blocks transmitting.
- The target answers on `/ptt` with `publishTo` to the commander, `TRX_NON`:
  on every change of the lease output, and once per refused `1`. A commander
  that sees no `/ptt` = `1` within a second of keying SHOULD report the target
  as not supporting `/s-ptt` (older firmware) or refusing.

The reference commander is `local-trx` (`LTX`, wifilt repository); the
reference target is the OI3 keyer firmware.

### 7.4 Host state — `/wl-host` (`WIF` native → `OI3`, since FW 20261112)

A Raspberry Pi running the native wifilt build together with `local-trx`, with
an OI3 as local-trx's CAT/CW/PTT, usually has no screen. wifilt tells the OI3
how the Pi is doing, and the OI3 shows it in its LCD menu item "RPI".

- Sent only by the native build, only on a Raspberry Pi, and only once a
  `LTX.*` peer on the sender's own address has been seen since start (sticky:
  when local-trx stops later the state keeps coming, with `LTX` clear).
- With `publishTo`, only to the `OI3.*` that local-trx uses for CAT, CW or PTT
  (`trxnet.peer` in its config), to none when it uses none; other OI3s on the
  network have nothing to do with this Pi. Up to wifilt REV 20261224.3 it went
  to every `OI3.*`. Never to the Pi's own address, where local-trx's FSK
  stand-in carries an `OI3.*` name.
- `TRX_NON`: every 5 s, at once on a change (at most once a second), and twice
  50 ms apart on the way down. The receiver ages it out on its own (OI3: RUN
  quiet for 15 s = offline), since TrxNet has no "peer left" event.

Payload, 11 + n bytes:

| Offset | Size | Field |
|--------|------|-------|
| 0 | 1 | version = 1 (a receiver accepts ≥ 1 and ignores bytes it does not know) |
| 1 | 1 | state: 0 RUN, 1 RESTART (wifilt re-executes itself), 2 STOP (service stopped), 3 REBOOT (the system shuts down or reboots), 4 UPDATE (web update under way) |
| 2 | 1 | flags: bit 0 LOCKED (root is the fslock overlay), 1 LOCKABLE (fslock installed), 2 AP (the WiFi interface runs a hotspot), 3 WIFI (a WiFi interface is up with an address), 4 LTX (local-trx present), 5 TRXLINK (wifilt's radio slot to local-trx is linked), 6 IP_ETH (the address is not the WiFi interface's) |
| 3 | 1 | int8 dBm of the WiFi client link, 0 = none |
| 4 | 1 | update progress 0–100, 255 = none |
| 5 | 1 | reserved, 0 |
| 6 | 4 | IPv4 address to browse to, in order a.b.c.d (0.0.0.0 = none) |
| 10 | 1 | n = SSID length, 0–32 |
| 11 | n | SSID (the associated network, or the hotspot's own name), no terminator |

The sender is wifilt `host_status.h`; the receiver is the OI3 firmware
`rpi_status.ino`.

---

## 8. Diagnostics

Every enabled device MUST make the following diagnostic model available in some
form (web JSON, LCD browse, serial dump — form is free). The **data** is
normative; the **rendering** is not.

### 8.1 Data model

**Per peer** (for each entry `0 … peerCount()-1`):

| Field      | Source                                   | Meaning |
|------------|------------------------------------------|---------|
| `name`     | `peer->name`                             | device name `TYPE.NN` |
| `ip`       | `peer->ip`                               | IPv4 |
| `port`     | `peer->port`                             | UDP port |
| `ageMs`    | `millis() - peer->lastSeen`              | ms since last announce |
| `priority` | `net.isPriorityPeer(name)` (§10)         | true = protected from eviction |
| `self`     | `name == own name`                       | true for this device's own entry (if listed) |

**Global:**

| Field        | Source                          | Meaning |
|--------------|---------------------------------|---------|
| `name`       | own device name                 | identity |
| `port`       | `port` setting                  | active port |
| `enabled`    | §3 state                        | stack running |
| `publishOn`  | `publish_enable`                | outbound state on |
| `subscribeOn`| `subscribe_enable`              | inbound command on |
| `peerCount`  | `net.peerCount()`               | active peers |
| `peerMax`    | `TRXNET_MAX_PEERS`              | table capacity |
| `tableFull`  | `peerCount >= peerMax`         | warning: peers are being dropped |

`tableFull` is the key troubleshooting signal — it tells the operator *why* a
device X is not visible (the table filled and X was evicted or never admitted).
Prioritised peers MUST be visibly marked in whatever list form is used.

> **The priority mark is per-node.** `priority` answers *"do **I** protect this
> peer?"* — it is a local, receiver-side decision that **never travels on the
> wire** (see §5, §10.1). It is therefore only meaningful, and only visible, in a
> device's **own** diagnostics. The passive TrxNet Monitor sniffs packets and so
> cannot show it: it knows *who* is on the network, not *whom each node
> prioritises*. Surfacing priority in the monitor would require sending it on the
> wire — a discovery-format change subject to the forward-compatibility rule in
> §10.1 — which is out of scope for the layout-neutral v1.06 extensions.

### 8.2 Serialisation (SHOULD)

Devices with a web/API surface SHOULD serialise the model with these canonical
JSON keys, so the TrxNet Monitor, NodeRed and companion UIs read one shape:

```json
{
  "self": { "name": "WIF.01", "port": 5683, "enabled": true,
            "publishOn": true, "subscribeOn": true,
            "peerCount": 3, "peerMax": 24, "tableFull": false },
  "peers": [
    { "name": "OI3.ff", "ip": "10.0.0.7", "port": 5683,
      "ageMs": 4200, "priority": true,  "self": false },
    { "name": "ANT.01", "ip": "10.0.0.9", "port": 5683,
      "ageMs": 1100, "priority": true,  "self": false }
  ]
}
```

LCD/serial forms are free (e.g. OI3's "Peers" menu browsing IP tails). They MUST
still surface `name`, reachability (age), and the `priority` mark.

---

## 9. Target bindings (per-device pattern, non-core)

Some devices send **directed** commands to a *named* peer via `publishTo()`,
distinct from broadcast `publish()`:

- WIF → OI3 keyer(s): `publishTo(OI3.<id>, "/s-cw"|"/s-hz", …)` (settings
  `TRX2_NET_ID`, `TRX3_NET_ID`)
- ANT → DIN: `publishTo(DIN.<id>, "/s-gpio", …)` (setting `trxnetDinName`)

This is a real need but is **not** part of the six-key core (§4). A device that
needs it SHOULD model it as **0..N named target slots**, each `{label, target
NET_ID or name}`, default empty/0, and SHOULD list its own targets as separate
priority prefixes so they survive table pressure. It MUST use the §6.1 `/s-x`
naming for the directed topics.

---

## 10. Library extensions (shipped in v1.06)

To let devices implement §5 and §8 without duplicating logic, the library gained
two **additive** members in **v1.06** (`TRXNET_VERSION >= 0x0106`):

1. **`bool TrxNet::isPriorityPeer(const char* name) const`** — public, mirrors
   the internal `_isPriority()` prefix match. Enables the `priority` diagnostic
   field (§8) without the app re-implementing matching. It reflects *membership
   of the priority set*, regardless of whether the table is currently full.
2. **`TRXNET_MAX_PRIO_PREFIX_LEN` (= 4)** plus the static parser
   **`TrxNet::parsePriorityPrefixes(src, buf, ptr, maxTokens)`**, which
   normalises a space-separated string exactly as §5 prescribes (skip empty
   tokens, upper-case, clamp each token to 4 chars and the list to `maxTokens`)
   into a caller-owned stable buffer + pointer array ready for
   `setPriorityPrefixes()`. All devices thus share identical behaviour.

```cpp
// One-time setup, replaces each device's hand-rolled normaliser:
static char        prioBuf[8][TRXNET_MAX_PRIO_PREFIX_LEN + 1];  // stable storage
static const char* prioPtr[8];
uint8_t n = TrxNet::parsePriorityPrefixes(prioStr, prioBuf, prioPtr, 8);
net.setPriorityPrefixes(n ? prioPtr : nullptr, n);              // before begin()
```

> **`bool priority` in `TrxPeer` was rejected** as an alternative: adding a data
> member changes `sizeof(TrxPeer)`/`sizeof(TrxNet)` and trips the ABI guard — see
> Compatibility below. The pure method carries the same information at zero
> layout cost.

### 10.1 Compatibility

Three independent kinds of compatibility, deliberately all preserved:

**A. Between devices on the network (mixing library versions).**
The discovery "hello" packet carries a **protocol-version byte** (`DISC_VERSION`,
currently `0x01`) and the receiver drops any packet whose byte differs — so two
devices interoperate **only if `DISC_VERSION` matches**. The v1.06 extensions add
**nothing to any packet** and priority is a purely *local, receiver-side* decision
(who *I* protect in *my* table, who *I* reach — it never travels on the wire).
Therefore:

> ✅ **Old and new devices see each other and exchange topics identically. Mixed-
> version networks work.** New features appear only on devices you actually
> reflash; the rest are unaffected.

**MUST NOT** bump `DISC_VERSION` for a change that leaves the packet layout
unchanged — doing so would silently partition the network into version islands.

**B. Inside one binary (sketch translation unit vs library `.cpp`).**
The `TRXNET_MAX_*` macros that size class `TrxNet` carry the ODR hazard the header
warns about, guarded since v1.05. The v1.06 additions are chosen to be
**layout-neutral**:

| Addition | Sizes the class? | Effect |
|----------|:----------------:|--------|
| `isPriorityPeer()` (method) | no | ABI-neutral; old sketches link unchanged |
| `parsePriorityPrefixes()` (static) | no | touches only caller memory |
| `TRXNET_MAX_PRIO_PREFIX_LEN` | **no** | the prefix buffer is caller-owned; the macro must never size a `TrxNet` member |

**C. Source (recompiling an old sketch against the new header).**
Purely additive API + a non-sizing macro → old sketches compile unchanged.
`TRXNET_VERSION` is bumped to `0x0106` so sketches can gate new calls with
`#if TRXNET_VERSION >= 0x0106` (as OI3 already does for `0x0104`).

**Forward-compatibility note.** `_processDiscovery()` today rejects a mismatched
`DISC_VERSION` with a hard `!=`, so the protocol is *not* forward-compatible: any
future version bump splits the network. If the wire format ever must change,
accept a **compatible range** of versions and make new fields **trailing/optional**
so old parsers ignore rather than drop them. Out of scope for these extensions
(they leave the wire untouched), but noted here as the migration rule.

---

## 10a. Library extensions (shipped in v1.07)

One **additive** member in **v1.07** (`TRXNET_VERSION >= 0x0107`), wire format
untouched:

**`void TrxNet::onAnyTopic(TrxTopicCallback cb)`** — a catch-all observer fired for
every arriving topic before the subscribe table is consulted, and regardless of
whether anything is subscribed to that path.

```cpp
typedef void (*TrxTopicCallback)(const char* from, const char* path,
                                 const uint8_t* data, size_t len);
```

Rationale: §6 makes `subscribe()` a purely local callback table, so nothing on the
wire announces what a device publishes and a node MUST NOT be expected to discover
topics by asking. But `publish()` unicasts a copy to every active peer, so every
node already **receives** the whole network's traffic. This hook exposes that
without spending a `_subs` slot — the enabling piece for a device that has to
present the network's topics to an operator (wifilt's JS8 TELEMETRY panel) rather
than consume a fixed, known set.

Callers MUST NOT publish from inside the callback, MUST copy `path`/`data` if they
keep them (both point into the receive buffer), and MUST re-register after any
re-`begin()` — which drops it exactly as it drops subscriptions.

A consumer that stores what it observes SHOULD filter `/s-*` set-points out: by §6
those are an order aimed at another device, not a reading the observing node owns,
and beaconing or logging them as local state misreports the network.

---

## 10b. Library extensions (shipped in v1.08)

Two **additive** members in **v1.08** (`TRXNET_VERSION >= 0x0108`); the packet
layout and `DISC_VERSION` are unchanged:

1. **`void TrxNet::setDiscoveryPort(uint16_t port)`** — the port discovery
   broadcasts go to, when it differs from the port the node listens on
   (`setPort()` sets both). For a second node on a machine that already holds
   the network port: `local-trx` next to a native wifilt listens on 5684 and
   discovers on 5683. Its ANNOUNCE carries 5684, so peers send to 5684.
2. **`void TrxNet::probe()`** — broadcast a PROBE now, as `begin()` does, for an
   operator-triggered scan. Peers treat it as a restart and re-greet.

Three behaviour changes, all invisible on a single-port network:

- A PROBE is answered at the port the prober announced, not at the
  responder's own port (identical when everyone uses one port).
- The periodic ANNOUNCE is also unicast to every active peer whose announced
  port differs from the discovery port — such a peer cannot hear the
  broadcast and would time this node out.
- A message's sender (`from` in callbacks), the CON dedupe ring and ACK
  matching key on IP **and** port, IP alone as the fallback. Two nodes on one
  machine share the IP, and both msgId counters start at 1. Keyed on IP alone,
  an OI3 named the wrong one as the `/s-ptt` holder and dropped a CON as a
  "duplicate" of the other node's.

Mixed versions: an off-port node still reaches and is reached by older peers,
but only learns peers on 1.08+ (an older peer answers its PROBE at the wrong
port). `sizeof(TrxNet)` grew (one `uint16_t`, plus one per `TRXNET_MAX_SEEN` entry); the ABI guard (§10.1 B) catches
a stale object.

## 10c. Library extensions (shipped in v1.09)

One **additive** member in **v1.09** (`TRXNET_VERSION >= 0x0109`); no wire change:

**`void TrxNet::onNameConflict(TrxConflictCallback cb)`**, with
`void cb(const char* name, IPAddress ip, IPAddress otherIp)`, reports one device
name (§2) announced from two places. That is two devices set to the same NET_ID.
The peer table keys on the name and follows whichever announced last, so
without this the only symptom is messages reaching the wrong device.

- **Another peer:** its announces return to an address it left less than
  `TRXNET_PEER_TIMEOUT_MS` ago (A → B → A). `ip` is the address heard now,
  `otherIp` the other one. A device that only moved (new DHCP lease) changes
  once and never fires.
- **This node's own name:** `ip` is the sender and `otherIp` is `0.0.0.0`. Fires
  for every such announce, including the node's own broadcast where the stack
  loops it back (Linux does). The app must drop its own addresses.

The callback runs inside `loop()`, under the same rules as `onPeerAdded`, so do
not send from it. Every `TrxPeer` gains `prevIp` + `ipChangedAt`, which grows
`sizeof(TrxNet)`; the ABI guard (§10.1 B) catches a stale object. wifilt shows the
conflict in SETUP → TrxNet.

## 10d. Library extensions (shipped in v1.10)

One **additive** member in **v1.10** (`TRXNET_VERSION >= 0x010A`); the packet
format is unchanged:

**`bool TrxNet::nameTaken() const`** — true once an ANNOUNCE carrying this node's
own name has arrived since `begin()`: a running device already uses the NET_ID.
A PROBE for the own name does not set it, because that comes from a newcomer, and
the newcomer is the one to yield.

Behaviour that changed with it: a PROBE carrying the receiver's **own** name, so
far ignored, is answered with a **broadcast** ANNOUNCE. Unicast would not do: OI3
derives its MAC from NET_ID, so two units with one NET_ID share MAC and usually
IP. An ANNOUNCE is never answered, so there is no ping-pong.

- A twin on 1.10+ is found within a round trip of `begin()`; an older one only by
  its periodic announce, up to `TRXNET_ANNOUNCE_MS` later.
- Not usable where the stack loops own broadcasts back (Linux): use
  `onNameConflict()` there and compare the address.
- `sizeof(TrxNet)` grew by the flag; the ABI guard (§10.1 B) catches a stale object.

OI3 uses it to refuse to run with a NET_ID that is already on the network.

---

## 11. Per-device profiles

Platform note: **OI3 is the only AVR node** (ATmega2560, `TRXNET_MAX_PEERS = 8`,
so priority prefixes matter most there). All others are ESP32 (`= 24`).

| Device | Platform | Role | Publishes | Subscribes | `publish_enable` default | `subscribe_enable` default | Priority default | Target bindings |
|--------|----------|------|-----------|------------|--------------------------|----------------------------|------------------|-----------------|
| **WIF** | ESP32 | pub + sub + commander | `/hz`; `/wl-host` (native build on a Pi, §7.4) | `/hz`, `/mode`, `/s-hz` | on | on | `OI3 ANT` | `TRX2/3_NET_ID` → OI3 `/s-cw`,`/s-hz` |
| **OI3** | ATmega2560 | pub + sub | `/hz`, `/mode`, `/lptune`, `/ptt` | `/s-hz`, `/s-mode`, `/s-cw`, `/s-lptune`, `/s-ptt`, `/wl-host` | on | on | `WIF ANT ROT` | — |
| **ROT** | ESP32 | pub + optional sub | `/azimuth`, `/elevation` | `/s-azimuth`, `/s-elevation` | on | **off** (legacy `TrxNetSubEnabled`) | `INK 705` | — |
| **DIN** | ESP32 | sub + echo | `/gpio` (outputs + applied input) | `/s-gpio`, or one picked peer topic (SETUP-4) | on (echo) | on | `ANT` (+ source type auto-added) | — |
| **WX**  | ESP32 | publisher-only | 7 WX topics | — | on | *(hidden)* | `INK` | — |
| **INK** | ESP32 | subscriber-only | — | up to 8 arbitrary `/x` paths (dynamic) | *(hidden)* | on | type of mirrored source (`WX`/`ROT`/…) | — |
| **ANT** | ESP32 | sub + commander | — | `/hz`, `/gpio` | *(hidden)* | on | `OI3 WIF` | `trxnetDinName` (picked on /setup) → DIN `/s-gpio` |
| **LTX** | Linux/Windows C++ | sub + commander | — | `/hz`, `/mode`, `/ptt` — from the configured peer only (§6.2b) | *(hidden)* | on | — | `trxnet.peer` (picked by scan in its wizard) → `/s-hz`,`/s-mode`,`/s-cw`,`/s-ptt` |
| **PA** | Linux/Python | pub + sub | `/pa-flags`, `/fwd`, `/ref`, `/swr`, `/band`, `/pa-temp`, `/pa-src` | `/hz`, `/s-on`, `/s-operate`, `/s-full`, `/s-tune` | on | **off** | `705 OI3` | — |

Notes:
- `705` in the priority defaults of ROT and PA is WIFILT's name up to FW 20261224.3;
  with a newer WIFILT set `WIF` there by hand. OI3 and ANT default to `WIF` since
  2026-12-25, but a value already stored (OI3's `oi3.cfg` on the SD card, ANT's
  `/setup`) wins over the default and has to be changed too.
- **INK** is the generalised subscriber: it maps N configured topic paths to
  trampoline callbacks and only displays. It has no publish direction, so
  `publish_enable` is hidden and its greeting behaviour is N/A.
- **WX** is the pure publisher: it greets new peers with a `TRX_CON` snapshot of
  all 7 topics, one peer per loop iteration.
- **ROT**'s existing `TrxNetSubEnabled` **is** `subscribe_enable`; it should be
  renamed to converge, keeping default off (a rotator ignores remote targets
  unless the operator opts in).

---

## 12. Conformance matrix

Snapshot of where the fleet stands against this profile.
✓ = conforms, ✗ = diverges (needs migration), ~ = partial, N/A = not applicable.

| Requirement | WIF | OI3 | ROT | DIN | WX | INK | ANT |
|-------------|:---:|:---:|:---:|:---:|:--:|:---:|:---:|
| §3 `net_id`+`enable` interlock | ~¹ | ~¹ | ~¹ | ✗² | ✗³ | ✗⁴ | ~¹ |
| §4 canonical setting names | ~ | ~ | ~ | ✗ | ✗ | ✗ | ~ |
| §5 priority format 8×4 + normalise | ✗⁵ | ~⁶ | ✗⁵ | ~⁷ | ✗⁸ | ✗ | ✗ |
| §6.1 topic direction `/x` `/s-x` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| §6.2 `publish_enable` switch | ✗ | ✗ | ✗ | ✗ | ✗ | N/A | N/A |
| §6.2 `subscribe_enable` switch | ✗ | ✗ | ✓ | ✗ | N/A | ✗ | ✗ |
| §8 diagnostics: peer list | ✓ | ~⁹ | ✓ | ✗ | ✗ | ✓ | ✗ |
| §8 diagnostics: priority mark | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| §8.2 canonical JSON keys | ✗ | N/A | ✗ | N/A | ✗ | ✗ | N/A |
| §10 uses `isPriorityPeer()` | ✗ | ~⁶ | ✗ | ✗ | ✗ | ✗ | ✗ |

¹ Sentinel only — no separate persistent `enable`; add the interlocked flag.
² Uses `Configuration==4` module mode instead of `net_id`+`enable`.
³ Uses a separate enable byte (35) *and* NET_ID, but not interlocked per §3.
⁴ Uses `proto` (MQTT vs TrxNet) selector; wrap TrxNet branch in §3 semantics.
⁵ 8×8 today — clamp to 4 chars.
⁶ OI3 already has a local `_isPriority`-equivalent and 3-slot prefix list; align length + adopt library helper.
⁷ 3×8 today — widen to 8, clamp to 4.
⁸ 8×5 today — clamp to 4.
⁹ LCD browse of peer IP tails; no priority mark, no capacity readout.

**Priority migrations (highest value first):**
1. Add the §8 **priority mark** to every peer list (needs §10.1 lib extension) —
   this is the headline feature requested and currently ✗ everywhere.
2. Land the §10 library extensions (`isPriorityPeer`, prefix parser + 4-char
   clamp) so §5/§8 stop being re-implemented per device.
3. Converge the enable model (§3) — DIN, WX, INK are the biggest deviations.
4. Add the missing `publish_enable` switch fleet-wide and rename ROT's
   `TrxNetSubEnabled` → `subscribe_enable`.
