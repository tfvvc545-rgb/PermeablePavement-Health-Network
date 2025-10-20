# PermeablePavement-Health-Network

A Stacks smart-contract project for tracking permeable surface assets and their hydraulic performance. Municipalities, facilities managers, and communities can register permeable lots/pavers/trenches, record infiltration metrics, and automate maintenance triggers.

## Overview

- Asset registry for permeable surfaces (ownership, specs, and status)
- Infiltration oracle to record field readings and compute simple indicators
- Separation of concerns: no cross-contract calls; data can be used off-chain or by other on-chain apps later
- Clean, minimal Clarity with strong typing and access control

## Contracts

1) surface-asset-registry
- Register/update/deactivate permeable assets
- Store metadata: kind, area, permeability, and location tags
- Owner-based controls and contract-owner admin pathway

2) infiltration-oracle
- Submit time-series readings (rainfall, moisture, flow)
- Compute a simple infiltration score and expose read-only views
- Threshold checks to inform maintenance scheduling

## Data model

surface-asset-registry
- maps:
  - assets: {id} -> {owner, kind, area-sqm, permeability-pct, location, active}
  - owner-index: {owner, ordinal} -> {id}
  - owner-count: {owner} -> {count}
- vars:
  - next-id: running counter for asset ids

infiltration-oracle
- maps:
  - last-seq: {id} -> {seq}
  - readings: {id, seq} -> {ts, rainfall-mm, moisture, flow-lpm, score}
- constants:
  - SCORE-MAX, SCORE-MIN

## Access control

- Contract owner can perform administrative operations on both contracts
- Asset owners can manage their own asset records in the registry
- Infiltration readings are submitted by the contract owner in this reference design (no cross-contract lookups)

## Development

Prerequisites: Clarinet installed and available on PATH.

Key scripts:
- clarinet check: Validate Clarity syntax
- clarinet console: REPL for manual testing

Typical flow:
1) Write/modify contracts in `contracts/`
2) Run `clarinet check`
3) Use `clarinet console` for ad-hoc calls

## Testing

This starter focuses on contract logic and read-only views. You can add JavaScript tests under `tests/` using the generated harness or the Clarinet console for quick scenarios.

## License

MIT
