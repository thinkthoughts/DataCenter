# RLT-DC-001A roadmap

2026-12-30. All stages are NOT_STARTED. The hypotheses and controls are in [REGISTRATION.md](REGISTRATION.md).

## Stages

| Stage | Name | Output | Requires |
|---|---|---|---|
| S0 | Freeze | environment lock, manuscript hash, source list, 004A/004B pins | approval of this registration |
| S1 | Replay | 454-name comparison in an isolated copy; numerical dataset comparison | S0 |
| S2 | Check and fault audit | mutation runs; traced fault classes; controls N-1 to N-3, N-7, N-14 | S1 |
| S3 | Energy, temperature, units | independent cycle model; temperature-resolved ledger; full-boundary ledger; DM-01 to DM-14 | S0 |
| S4 | Matched computation and heat | two matching rules; e and source-energy sweeps; added comparators | S3 |
| S5 | Dataset amortization | sharing and siting decomposition; comparator roster; storage; target dependence | S1 |
| S6 | Carbon | counterfactual ledger with a sourced range of grid intensity | S3, S4, S7 carbon inputs |
| S7 | Provenance | 71 benchmarks at source, priority A first | S0 |
| S8 | Model and measurement | evidence class for every claim; the list of measurements that would test each physical link | S3 to S7 |
| S9 | Seal and developer results | sealed candidate, results with every refutation kept | S1 to S8 |
| S10 | Independent VPS acceptance | replay from the pinned candidate by the acceptor | S9 and separate approval |

S1, S3 and S7 can run in parallel after S0.

## Order of work

1. **Temperature compatibility (S3, H-13 to H-16).** This comes first because the archive's own tables appear to conflict with a headline sentence: the configurations that return 24.0 to 35.0% electricity reject their heat to a 35 °C sink.
2. **Matched computation (S4, H-17 to H-20).** The 52 to 54% figure rests on SiC logic matching silicon per joule.
3. **Amortization (S5, H-21 to H-24).** Sharing and siting are separated, and the strongest solver is included.
4. **Carbon (S6, H-28 to H-32).** This needs the e result from S4 and sourced grid intensities from S7.
5. **Energy conservation (S3, H-09 to H-12).** The recorded ledger is expected to close; the work extends its boundary.

## Limits

| Limit | Value |
|---|---|
| Wall time per protocol | 3,600 s |
| Memory per protocol | 8 GiB |
| Developer runtime, total | 8 h |
| Evidence size | 1 GB |
| Network | dependency staging and source checking only |

The archive reports about fifteen minutes for E7 and seconds to a few minutes for each other protocol. `requirements.txt` sets minimum versions only, so S0 records exact versions and hashes. A run that reaches a limit is kept and reported as INCOMPLETE.

## Decision points

| Gate | Decision by the acceptor |
|---|---|
| G0 | approve this registration; supply the manuscript |
| G1 | after S0: approve the environment lock and any manuscript amendment |
| G2 | after S2: accept reclassified checks before results use them |
| G3 | after S9: independent review, then VPS acceptance |
| G4 | after acceptance: separate approval for author contact, upstream issues or publication |

## Possible later studies

| ID | Subject | Waits for |
|---|---|---|
| RLT-DC-001B | improvements offered to the archive: a convergence gate, a pre-run checksum, an e parameter, a temperature-resolved ledger, a carbon counterfactual | 001A acceptance |
| RLT-DC-001C | physical correspondence: the measurements that would test chip, exchanger and cycle links | 001A acceptance and a source of physical data |

These are placeholders and carry no approval.
