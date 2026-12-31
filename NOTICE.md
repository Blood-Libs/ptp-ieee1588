# NOTICE

`ptp_ieee1588` (`Blood-Libs/ptp-ieee1588`) is an independent, clean-room pure Blood
implementation of the **IEEE 1588-2008 / IEEE 1588-2019 (PTPv2 / PTPv2.1)** Precision Time
Protocol and **IEEE 802.1AS (gPTP)** binary wire codec, typed TLV decoder suite, Best Master
Clock Algorithm (BMCA §9.3) dataset comparison engine, exact 128-bit E2E/P2P delay & offset
calculator, and canonical slice/growable wire writers.

## Upstream Reference Studied

- **Project:** `trifectatechfoundation/statime` (`statime 0.5.0` & `statime-wire-ptp 0.2.1`)
  - **Repository:** <https://github.com/trifectatechfoundation/statime>
  - **Commit SHA studied:** `540a3ceb98d57b970c2f1bc79c825aa5f507443f` (`2.0.0-beta.20261224`,
    matching crates.io `statime-wire-ptp 0.2.1`) and crates.io release `statime 0.5.0`
  - **Original Authors / Copyright:** Trifecta Tech Foundation, Tweede Golf, David Venhoek,
    Folkert de Vries, Dion Dokter, Ruben Nijveld, Bram Bruines, Marlon Peeters, Rick van der Wal,
    and contributors
  - **Original License:** `Apache-2.0 OR MIT`

## Specifications Implemented

- **IEEE Std 1588-2008 (PTPv2) & IEEE Std 1588-2019 (PTPv2.1):**
  - Core wire types (§5.3, §7.1.4, §7.5.2, §7.6.2): 80-bit `Timestamp`, 64-bit Q48.16
    `TimeInterval` (`ScaledNs`), `ClockIdentity` (EUI-64), `PortIdentity`, `ClockQuality`,
    `ClockAccuracy`, `TimeSource`, 12-bit `SdoId`, `PtpVersion`, and 16-bit `flagField`
  - 34-byte common header (§13.3) and all 10 Event & General message bodies (§13.5–§13.12, §15.4.1):
    `Sync`, `DelayReq`, `PdelayReq`, `PdelayResp`, `FollowUp`, `DelayResp`, `PdelayRespFollowUp`,
    `Announce`, `Signaling`, and `Management` (strict Table 70 byte layout)
  - TLV framing (§14.1.1) and typed TLV decoders (§14.3, §15.5, §16.1–§16.3, §16.13):
    `MANAGEMENT`, `MANAGEMENT_ERROR_STATUS`, `ORGANIZATION_EXTENSION`, Unicast Negotiation TLVs
    (`REQUEST`/`GRANT`/`CANCEL`/`ACKNOWLEDGE_CANCEL`), `PATH_TRACE`,
    `ALTERNATE_TIME_OFFSET_INDICATOR`, and `PAD`
  - Best Master Clock Algorithm Data Set Comparison (§9.3.4 Figures 34 & 35), State Decision
    recommendations (§9.3.3 Figure 33), and E2E/P2P delay & offset formulas (§11.3, §11.4)
- **IEEE Std 802.1AS-2020 (gPTP):**
  - `sdoId = 0x100` (`majorSdoId = 1`), `Follow_Up` Information Organization Extension TLV
    (`OUI 00-80-C2`, `organizationSubType = 0x000001`, 96-bit `lastGmPhaseChange`)

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the Apache
License, Version 2.0 (see `LICENSE`).
