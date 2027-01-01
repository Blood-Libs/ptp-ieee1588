# `ptp_ieee1588` — Pure Blood Zero-Alloc IEEE 1588-2008/2019 (PTPv2/v2.1) & IEEE 802.1AS (gPTP) Wire Codec and BMCA Engine

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ptp-ieee1588/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ptp-ieee1588/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ptp-ieee1588@v0.1.0 --name ptp_ieee1588`
> **Docs & Benchmarks:** [blood-libs.github.io/ptp-ieee1588/](https://blood-libs.github.io/ptp-ieee1588/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.072 ms | 0.071 ms | Rust 1.02× faster |
| WASM32 `Oz` gz | 3.7 KiB | 9.6 KiB | -61% |
| Native ELF / RSS | 147.3 KiB / 1908 KiB | 302.3 KiB / 2156 KiB | -51% ELF |
| LLVM Tests | 32/32 passed (0.85s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary wire codec, typed TLV decoder suite, IEEE 1588-2019 §9.3 Best
Master Clock Algorithm (BMCA) engine, exact 128-bit End-to-End / Peer-to-Peer delay & offset
calculator, and canonical slice/growable wire writers for **IEEE 1588-2008 / IEEE 1588-2019
(PTPv2 / PTPv2.1)** and **IEEE 802.1AS (gPTP)** in pure **Blood `v0.0.26`**, inspired by
`trifectatechfoundation/statime` (`statime 0.5.0` & `statime-wire-ptp 0.2.1`).

Core capabilities:

- **Core IEEE 1588 Wire Types (`types.blood`):**
  - `Int128`: exact signed two's-complement 128-bit arithmetic for full 48-bit timestamps
    (`2^48 * 10^9 ≈ 2^78` ns) and Q48.16 sub-nanosecond corrections with zero overflow or float drift.
  - `WireTimestamp` (80-bit BE: 48-bit `seconds` + 32-bit `nanos < 1_000_000_000`, `to_nanos_i128`,
    `from_nanos_i128`, signed `diff_nanos`, `checked_add_nanos`, `checked_add`).
  - `ScaledNs` (64-bit Q48.16 `TimeInterval` correction field with `from_nanos`, `from_nanos_i64`,
    `to_nanos_f64`, `to_nanos_trunc`, `sub_nanos_frac`, `is_too_large`).
  - `ClockIdentity` (8-byte EUI-64, `from_mac_eui48`, `from_mac_padded`, canonical
    `xx-xx-xx-xx-xx-xx-xx-xx` formatting), `PortIdentity` (10B), `ClockQuality`, `ClockAccuracy`,
    `TimeSource`, 12-bit `SdoId` (`SdoId.default_ptp()`, `SdoId.gptp()` = `0x100`), `PtpVersion`
    (`2.0` / `2.1`), and `PtpFlags` (all 13 standard IEEE 1588 flags).
- **34-Byte Common Header & All 10 Message Bodies (`message.blood`):**
  - `PtpHeader` (34B big-endian) + all 4 Event messages (`Sync`, `DelayReq`, `PdelayReq`,
    `PdelayResp`) and all 6 General messages (`FollowUp`, `DelayResp`, `PdelayRespFollowUp`,
    `Announce`, `Signaling`, `Management` strictly following IEEE 1588-2019 §15.4.1 Table 70).
  - Zero-alloc `@derive(Copy)` `PtpPacketView`, `parse_packet` (handles trailing L2 Ethernet
    padding per §13.3.2.4), `parse_packet_exact`, `PtpPacketIter` (concatenated stream framing),
    and `FramedPtpIter` (`u16 LE` length-prefixed framing).
- **Zero-Alloc TLV Iterator & Typed TLV Decoders (`tlv.blood`):**
  - `@derive(Copy)` `TlvIter` validating `lengthField % 2 == 0` and exact bounds, plus
    `next_announce_propagate` (§14.1.1 boundary clock propagation filter).
  - Typed zero-alloc decoders for `MANAGEMENT (0x0001)`, `MANAGEMENT_ERROR_STATUS (0x0002)`,
    `ORGANIZATION_EXTENSION (0x0003 / 0x4000 / 0x8000)` including **IEEE 802.1AS gPTP `Follow_Up`
    Information TLV** (`OUI 00-80-C2`, `subType 0x000001`, 96-bit `GptpScaledNs96`),
    `REQUEST_UNICAST_TRANSMISSION (0x0004)`, `GRANT_UNICAST_TRANSMISSION (0x0005)`,
    `CANCEL_UNICAST_TRANSMISSION (0x0006)`, `ACKNOWLEDGE_CANCEL_UNICAST_TRANSMISSION (0x0007)`,
    `PATH_TRACE (0x0008)` (`PathTraceIter` + loop detection), `ALTERNATE_TIME_OFFSET_INDICATOR
    (0x0009)`, and `PAD (0x8008)`.
- **IEEE 1588-2019 §9.3 BMCA & §11.3/§11.4 Offset/Delay Math (`bmca.blood`):**
  - Complete `DatasetComparison` (Figures 34 & 35: `BetterByTopology`, `Better`, `Same`, `Worse`,
    `WorseByTopology`, `Error1`, `Error2`) + `bmca_recommend_state` (Figure 33).
  - Exact 128-bit `compute_e2e_offset_delay` (`t1..t4` + `corr_sync`, `corr_follow_up`,
    `corr_delay_resp`), `compute_p2p_link_delay` (two-step & one-step), and
    `compute_p2p_offset_from_master`.
- **Canonical Zero-Alloc & Growable Wire Writers (`writer.blood`):**
  - `@derive(Copy)` `SlicePtpWriter` directly into caller-owned `mut [u8]` with automatic
    `message_length` backpatching after appending TLVs, plus growable `PtpWriter` over
    `std.bytes.Bytes` — wire-compatible with `statime-wire-ptp` and `statime`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `parse_packet`, `PtpPacketIter`, `TlvIter`,
  `RawTlvView.decode`, `PathTraceIter`, `SlicePtpWriter`, `bmca_compare`, and E2E/P2P delay/offset
  math perform **0 heap allocations** — proven by `@budget(max_heap_allocs: 0)` unit tests and
  across the full 207.23 KiB / 3,200-packet benchmark fixture in the Blood BIR VM.

## Installation

Add `ptp_ieee1588` to your `package.blood`:

```blood
Package {
    name: "my_ptp_clock"
    src: "."
    deps: [
        Dep { name: "ptp_ieee1588", git: "https://github.com/Blood-Libs/ptp-ieee1588", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Packet & IEEE 802.1AS gPTP TLV Decoding

```blood
let pkt: ptp_ieee1588.PtpPacketView = ptp_ieee1588.parse_packet(wire_bytes)?
let hdr: ptp_ieee1588.PtpHeader = pkt.header
let it: ptp_ieee1588.TlvIter = pkt.tlvs()
loop {
    let .Some(raw) = it.next()? else { break }
    match raw.decode()? {
        .OrganizationExtension(org) => {
            if org.as_gptp_follow_up_info() is .Some(info) {
                let _ = (hdr.sequence_id, info.cumulative_scaled_rate_offset, info.gm_time_base_indicator)
            }
        }
        .PathTrace(pt) => {
            let pit: ptp_ieee1588.PathTraceIter = pt.iter()
            loop {
                let .Some(cid) = pit.next() else { break }
                let _ = cid.to_u64_be()
            }
        }
        _ => ()
    }
}
```

### Canonical Zero-Alloc Encoding & BMCA Comparison

```blood
let buf: [u8; 256] = [0u8; 256]
let w: ptp_ieee1588.SlicePtpWriter = ptp_ieee1588.SlicePtpWriter.new()
let gm: ptp_ieee1588.ClockIdentity = ptp_ieee1588.ClockIdentity.from_mac_eui48([0x00u8, 0x1Bu8, 0x21u8, 0x10u8, 0x20u8, 0x30u8])
let hdr: ptp_ieee1588.PtpHeader = ptp_ieee1588.PtpHeader.new(.Announce, 0u8, ptp_ieee1588.PortIdentity.new(gm, 1u16), 1u16)
let ann: ptp_ieee1588.AnnounceBody = ptp_ieee1588.AnnounceBody {
    origin_timestamp: ptp_ieee1588.WireTimestamp.new(1_767_168_000u64, 0u32)?,
    current_utc_offset: 37i16,
    reserved: 0u8,
    grandmaster_priority1: 128u8,
    grandmaster_clock_quality: ptp_ieee1588.ClockQuality.new(6u8, ptp_ieee1588.CLOCK_ACCURACY_NS25, 0x4E5Du16),
    grandmaster_priority2: 128u8,
    grandmaster_identity: gm,
    steps_removed: 0u16,
    time_source: .Gps,
}
w.begin_packet(mut buf, hdr, .Announce(ann))?
w.push_path_trace_tlv(mut buf, [gm])?
let pkt_len: u64 = w.finish_packet(mut buf)? // automatically backpatches header.message_length

let rx_port: ptp_ieee1588.PortIdentity = ptp_ieee1588.PortIdentity.new(ptp_ieee1588.ClockIdentity.zero(), 1u16)
let foreign: ptp_ieee1588.BmcaDataset = ptp_ieee1588.BmcaDataset.from_announce(hdr, ann, rx_port)
let local_d0: ptp_ieee1588.BmcaDataset = ptp_ieee1588.BmcaDataset.from_default_ds(
    128u8, ptp_ieee1588.ClockQuality.default_ordinary(), 128u8, rx_port.clock_identity,
)
let cmp: ptp_ieee1588.DatasetComparison = ptp_ieee1588.bmca_compare(foreign, local_d0) // .Better
let _ = (pkt_len, cmp)
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `PtpError` taxonomy, checked `u64` math, fast big-endian load/store helpers |
| `types.blood` | `Int128`, `WireTimestamp`, `ScaledNs`, `ClockIdentity`, `PortIdentity`, `ClockAccuracy`, `ClockQuality`, `TimeSource`, `SdoId`, `PtpVersion`, `PtpFlags` |
| `tlv.blood` | `TlvType`, `RawTlvView`, `TlvIter`, `validate_tlv_suffix`, and all 10 typed TLV decoders including IEEE 802.1AS gPTP `Follow_Up` Information TLV and `PathTraceIter` |
| `message.blood` | `MessageType`, `ManagementAction`, 34B `PtpHeader`, all 10 message bodies, `PtpPacketView`, `parse_packet`, `parse_packet_exact`, `PtpPacketIter`, `FramedPtpIter` |
| `bmca.blood` | IEEE 1588-2019 §9.3 BMCA (`DatasetComparison`, `BmcaDataset`, `bmca_compare`, `bmca_recommend_state`) and §11.3/§11.4 exact 128-bit E2E/P2P delay & offset math |
| `writer.blood` | Zero-alloc `SlicePtpWriter` and growable `PtpWriter` with automatic `message_length` backpatching |
| `types_message_tests.blood` | Core type, upstream byte vector, all-10-message round-trip, stream iterator, and writer guard tests |
| `tlv_bmca_tests.blood` | All typed TLV decoders, gPTP, PathTrace, BMCA Fig. 34/35 & state decision, and 128-bit E2E/P2P tests |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property round-trips/antisymmetry, and zero-trap fuzzing |

## Coverage & Parity vs Upstream (`statime`)

| Capability | `ptp_ieee1588` (Blood) | `statime` / `statime-wire-ptp` (Rust) |
|---|---|---|
| Core IEEE 1588 wire types (`Timestamp`, `ScaledNs`/`TimeInterval`, `ClockIdentity`, `PortIdentity`, `ClockQuality`, `TimeSource`, `SdoId`, `PtpVersion`, `PtpFlags`) | Complete (0-alloc + exact `Int128` nanosecond math) | Complete |
| 34-byte header + all 10 Event & General message types (`0x0..0x3`, `0x8..0xD`) | Complete (strict Table 70 `Management` layout) | Complete (note: `statime-wire-ptp 0.2.1` `management.rs` has an off-by-one at offsets `11..13` vs Table 70 `10..12`) |
| Zero-alloc TLV iterator (`length % 2 == 0`, `announce_propagate`) | Complete (`TlvIter`) | Complete (`TlvSet`) |
| Typed TLV decoders (`Management`, `ManagementErrorStatus`, `OrganizationExtension` + IEEE 802.1AS gPTP `Follow_Up` Info, Unicast `0x0004..0x0007`, `PathTrace`, `AlternateTimeOffsetIndicator`, `Pad`) | Complete (0-alloc views & `PathTraceIter`) | Raw `Tlv` bytes only in `statime-wire-ptp` |
| IEEE 1588-2019 §9.3 BMCA Dataset Comparison (Fig. 34 & 35) & State Decision | Complete (0-alloc `bmca_compare` + `bmca_recommend_state`) | Complete (internal in `statime 0.5.0`) |
| IEEE 1588-2019 §11.3 E2E & §11.4 P2P delay/offset formulas | Complete (exact 128-bit `Q112.16` arithmetic) | Complete |
| Full stateful PTP daemon, Kalman servo filter, Linux kernel sockets/SO_TIMESTAMPING | Out of scope (pure wire codec & BMCA core; host I/O stays in caller) | In `statime` daemon + `statime-linux` |

## Limitations

- **Pure protocol core (`caps: []`):** Network sockets, hardware timestamping (`SO_TIMESTAMPING`),
  and OS clock discipline (`adjtimex` / Kalman servo loops) are intentionally outside this
  freestanding wire-codec and BMCA package.
- **PTP security / Annex P (`AUTHENTICATION` TLV `0x8009`):** Framed and iterated via `TlvIter`
  as `TlvType.Authentication`, while cryptographic ICV verification (HMAC-SHA256 / AES-GMAC) is
  left to the host security layer.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `statime-wire-ptp` 0.2.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`8224321395198054622`), ABBA interleaving, and `5×` liveness gates. Full harness and all 200 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 200-ptp-ieee1588 Benchmark Workload (IEEE 1588-2019 PTPv2.1 & IEEE 802.1AS gPTP)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.072 ms/call | 0.071 ms/call | Rust 1.02× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1908 KiB | 2156 KiB | -12% |
| **Native ELF binary** (stripped release) | 147.3 KiB | 302.3 KiB | -51% |
| **Release build time** (cold) | 2.2s | 5.0s | 2.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.088 ms/call | 0.127 ms/call | **Blood 1.45× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 9.6 KiB / **3.7 KiB** | 24.3 KiB / 10.2 KiB | -63% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 7.4 KiB / **3.7 KiB** | 21.0 KiB / 9.6 KiB | -61% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (0.85s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.02×** natively (`0.072 ms` vs `0.071 ms`) and **Blood is 1.45× faster in WASM32** (-61% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -12% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **Apache License, Version 2.0** (`LICENSE`). See `NOTICE.md` for upstream
attribution to `trifectatechfoundation/statime` (`Apache-2.0 OR MIT`) and IEEE 1588 / IEEE 802.1AS
specification credits.
