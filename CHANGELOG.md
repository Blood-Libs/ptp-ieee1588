# Changelog

All notable changes to `ptp_ieee1588` (`Blood-Libs/ptp-ieee1588`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Big-Endian Helpers (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `PtpError` covering truncation, buffer sizing,
    PTPv2 version checks, 12-bit `SdoId` bounds, unknown message types, invalid `messageLength`,
    48-bit seconds / `< 10^9` nanoseconds validation, odd/truncated/trailing TLV framing errors,
    typed TLV payload errors, writer state guards, and integer/length overflows.
- **Core IEEE 1588 Wire Types (`types.blood`):**
  - Exact two's-complement `Int128` for overflow-free 48-bit timestamp and Q48.16 sub-nanosecond
    arithmetic (`WireTimestamp.to_nanos_i128` / `from_nanos_i128` / `diff_nanos`).
  - `WireTimestamp` (80-bit BE), `ScaledNs` (64-bit Q48.16 `TimeInterval`), `ClockIdentity`
    (EUI-64 + `xx-xx-xx-xx-xx-xx-xx-xx` formatting + MAC derivations), `PortIdentity`,
    `ClockAccuracy`, `ClockQuality`, `TimeSource`, 12-bit `SdoId` (including `SdoId.gptp()`),
    `PtpVersion`, and `PtpFlags` (all 13 standard IEEE 1588 flags).
- **34-Byte Header & All 10 Message Bodies (`message.blood`):**
  - Complete `PtpHeader` and all 10 Event & General PTPv2 / PTPv2.1 bodies (`Sync`, `DelayReq`,
    `PdelayReq`, `PdelayResp`, `FollowUp`, `DelayResp`, `PdelayRespFollowUp`, `Announce`,
    `Signaling`, and strict IEEE 1588-2019 Table 70 `Management`).
  - Zero-allocation `PtpPacketView`, `parse_packet`, `parse_packet_exact`, `PtpPacketIter`, and
    `FramedPtpIter`.
- **Zero-Alloc TLV Iterator & Typed TLV Decoders (`tlv.blood`):**
  - `TlvIter` (`lengthField % 2 == 0` + exact bounds + `next_announce_propagate`) and typed
    zero-alloc views for `MANAGEMENT`, `MANAGEMENT_ERROR_STATUS`, `ORGANIZATION_EXTENSION`
    (including **IEEE 802.1AS gPTP `Follow_Up` Information TLV** `OUI 00-80-C2, subType 1` with
    96-bit `GptpScaledNs96`), Unicast Negotiation (`0x0004..0x0007`), `PATH_TRACE` (`PathTraceIter`
    + loop detection), `ALTERNATE_TIME_OFFSET_INDICATOR`, and `PAD`.
- **BMCA & Exact 128-Bit Delay/Offset Engine (`bmca.blood`):**
  - Complete IEEE 1588-2019 §9.3.4 `bmca_compare` (Figures 34 & 35: `BetterByTopology`, `Better`,
    `Same`, `Worse`, `WorseByTopology`, `Error1`, `Error2`) and §9.3.3 `bmca_recommend_state`.
  - Exact 128-bit `compute_e2e_offset_delay`, `compute_p2p_link_delay`, and
    `compute_p2p_offset_from_master`.
- **Canonical Wire Writers (`writer.blood`):**
  - Zero-alloc `@derive(Copy)` `SlicePtpWriter` over `mut [u8]` and growable `PtpWriter` over
    `std.bytes.Bytes`, both automatically backpatching `header.message_length` after TLVs.
- **Verification Suite (`types_message_tests.blood`, `tlv_bmca_tests.blood`, `property_tests.blood`):**
  - 32 BIR VM tests covering upstream `statime` byte vectors, all 10 messages & all 10 typed TLVs,
    every BMCA Figure 34/35 branch, exact 128-bit E2E/P2P math, `@budget(max_heap_allocs: 0)`
    proofs, `std.Tape` property round-trips and BMCA antisymmetry, and zero-trap fuzzing.
