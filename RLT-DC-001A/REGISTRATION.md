# RLT-DC-001A: independent verification of David Swanagon's DataCenter research

2026-12-30. Preregistration. No upstream program has been run and nothing has been measured. Work stops here until the acceptor approves.

Files: this document, [ROADMAP.md](ROADMAP.md), the specification roster [registration.json](registration.json), the four rosters in `inventory/`, and `SHA256SUMS`.

## 1. Question

Which statements in the DataCenter archive follow from its stated inputs, which depend on an assumption that the archive leaves unregistered, and which need a physical measurement?

The study aims to improve the author's research through reproducible evidence. Results that favour the archive and results that count against it are kept alike.

## 2. Pins

| Item | Identity |
|---|---|
| Candidate, fork and upstream `main` | `90de1511b6b640eaf462675131ba51e331ca5653` |
| Candidate tree | `29aa6872de458ed22e926d6263c45b8141d47a57` |
| Upstream repository | `theorem46/DataCenter` |
| Branch of this study | `rlt-dc-001a`, all work in `RLT-DC-001A/` |
| RLT-RL-004A acceptance | `thinkthoughts/InfinityTwo` at `154b03662948aa7af94952a0f4930b409d94a7a8` |
| RLT-RL-004B acceptance | `thinkthoughts/InfinityTwo` at `ade5728c0aa18e2a1bb07bd409011cbd813815df` |

**Manuscript: not supplied.** The request refers to a supplied manuscript, and no file reached this session. The archive states that the manuscript is hosted elsewhere (DOI 10.5281/zenodo.24419368). Claims below come from `README.md` and from `Experiment Logs/paper_figures.tex`, which the archive describes as the figures typeset in the paper. Stage S0 records the manuscript's SHA-256 and adds a page locator to every claim. Any claim whose manuscript wording differs from the README is amended before it is tested.

## 3. What was known at registration

The recorded logs and all source files were read before the predictions were written. Each hypothesis therefore carries a basis:

- **READ** (29 of 38): the source or a recorded log already bears on the answer. Confirming one of these is a check on our reading, with little value as a prediction.
- **BLIND** (9 of 38): the answer was unknown when the prediction was written.

Three static checks were made while reading, and they are exploratory evidence:

- All 12 committed dataset files match the committed manifest, and the manifest's generator hash matches the committed `Scripts/E2_insight_baseline.py`.
- Each of the 19 DERIVED entries declares every registry entry that its expression reads directly.
- The totals 454, 41, 155 and ten agree with the logs and with `registry.py`.

Figures in the predictions are hand arithmetic on recorded values.

## 4. Inventory

| Protocol | Program | Checks | Faults |
|---|---|---|---|
| E1 | `Scripts/E1_geometric_heat.py` | 52 | 5 |
| E2 | `Scripts/E2_insight_baseline.py` | 75 | 5 |
| E3 | `Scripts/E3_cascade.py` | 104 | 6 |
| E4 | `Scripts/E4_leakage_crossover.py` | 43 | 4 |
| E5 | `Scripts/E5_tower.py` | 21 | 3 |
| E6 | `Scripts/E6_best_uses.py` | 38 | 5 |
| E7 | `Scripts/E7_uncertainty.py` | 27 | 3 |
| E8 | `Scripts/E8_incremental_production.py` | 34 | 5 |
| E9 | `Scripts/E9_dataset_value.py` | 31 | 5 |
| D | `dependency_graph.py` | 29 | 0 |
| **Total** | ten protocols | **454** | **41** |

Every check has an ID, its recorded name, detail, verdict and log line in `inventory/checks.json`. The 41 faults are among the 454 checks.

### Checks by static class

| Static class | Meaning | Checks |
|---|---|---|
| COMPARISON | a result set against a baseline, threshold or ordering | 117 |
| PHYSICAL_BOUND | a law or limit, such as Carnot, entropy or junction temperature | 98 |
| IDENTITY | true by construction in the present code | 84 |
| NUMERICAL | residuals, convergence, approximation error | 72 |
| FAULT | an injected fault | 41 |
| LEDGER | a balance that closes algebraically; responds to code edits | 23 |
| COHERENCE | registry structure or agreement between modules | 16 |
| DUPLICATE | repeats an earlier check with the same inputs | 3 |
| **Total** |  | 454 |

These classes are our reading of the code. They are provisional, and S2 tests them. An IDENTITY or LEDGER check has a use, since it guards the code against later edits; it adds no evidence about the physical claim.

### Faults by static class

| Static class | Meaning | Faults |
|---|---|---|
| PRODUCTION_PREDICATE | the test that the ordinary checks use, or a stricter form of it, rejects the fault | 23 |
| OWN_PREDICATE | a test written only in the fault block rejects it | 7 |
| ARITHMETIC | detection follows from signs or constants | 9 |
| RESTATEMENT | the unfaulted state is evaluated again | 2 |
| **Total** |  | 41 |

### Registry

| Kind | Entries | Task |
|---|---|---|
| LAW | 19 | source check, or definition |
| BENCH | 71 | check the value at its stated location in its source |
| DERIVED | 19 | recompute independently |
| DESIGN | 37 | review the justification and range |
| CLAIM | 9 | audit every use |
| **Total** | **155** | 43 derivation edges, 24 swept ranges |

`inventory/registry.json` gives each entry its expression, recorded value, unit, source key, dependencies, range, readers, task and priority.

## 5. Claims under test

| ID | Claim, paraphrased | Protocols | Source |
|---|---|---|---|
| CL-01 | All electricity drawn by the chips leaves as heat | E1, E3 | `README.md:27` |
| CL-02 | One computation of the deepest tier costs US$360M at the energy site; each developer alone, US$461M; 92% saved at ten developers, 98% at fifty | E9 | `README.md:33` |
| CL-03 | Certifiable precision improves at second order, 10.3% to 0.17% | E9 | `README.md:35` |
| CL-04 | Shared-basis fits have 2.4 to 11 times lower error in 24 of 24 comparisons | E9 | `README.md:35` |
| CL-05 | Covariant solves take 228 times fewer iterations than gradient descent and 18 times fewer than conjugate gradients | E9 | `README.md:35` |
| CL-06 | SiC chips carry full power to a coolant at 300 to 465 degC | E1, E4 | `README.md:37` |
| CL-07 | 24.0 to 35.0% of the heat returns as electricity; 21.3% at the least favourable corner | E3, E7 | `README.md:37` |
| CL-08 | The remainder of that heat serves every steam band and solvent regeneration | E6, E8 | `README.md:37` |
| CL-09 | Desalination yields up to 23,841 cubic metres a day per 100 MW | E3 | `README.md:37` |
| CL-10 | The silicon junction limit holds recovery to 3.0% | E3, E4 | `README.md:37` |
| CL-11 | 1,380 TBtu a year of US refinery process heat (62%) lies within reach | E8 | `README.md:39` |
| CL-12 | Supplying it frees at least 41% of refinery fuel and avoids at least 73 Mt of CO2; it is the heat of 46 GW | E8 | `README.md:39` |
| CL-13 | For the same computation and process heat, 52 to 54% less purchased energy | E8 | `README.md:39` |
| CL-14 | 1.6 to 1.9 Mt of CO2 avoided per gigawatt-year | E8 | `README.md:39` |
| CL-15 | CLAIM entries are tested and never used as inputs | D | `README.md:43` |
| CL-16 | Dataset checksums are verified before any check runs | E2 | `README.md:77` |
| CL-17 | Every range has its least favourable end as nominal and is exercised in full | D, E7 | `README.md:75` |
| CL-18 | All 41 injected faults are caught | E1 to E9 | `README.md:139` |
| CL-19 | The consequences are measured rather than asserted | all | `README.md:31` |

## 6. Evidence classes

| Class | Meaning | What it can establish |
|---|---|---|
| ALGEBRAIC | a closed-form consequence of stated formulas and inputs | the formulas, for the stated range |
| NUMERIC | a computation on discrete geometry or on the archive's code | the registered cases, on the named machine where relevant |
| MODEL | an output of a thermodynamic or economic model | the model under its assumptions |
| SOURCE | agreement or disagreement with a cited document | what the document says |
| PHYSICAL | an instrument reading on real hardware | that hardware in that test; this study plans none |

Every finding carries exactly one class. A published measurement cited by the archive is SOURCE evidence here. The verdicts are CONFIRMED, REFUTED, INCOMPLETE, NOT_TESTABLE_HERE and RECLASSIFIED. A timeout, a missing source or partial coverage gives INCOMPLETE.

## 7. Priority hypotheses

In this section `e` is the computation SiC chips deliver per joule of IT electricity, relative to the silicon baseline. The archive's integrated comparison sets e = 1. `g` is the emission intensity of grid electricity in tonnes of CO2 per MWh.

### Energy conservation

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-09 | NUMERIC | READ | The facility closure is independent of the desalination internals, and the negative-loss fault is caught by the GOR bound alone | holds: MED and facility closure rows stay PASS, the GOR row fails | a closure row fails under med_loss = -0.5 |
| H-10 | MODEL | READ | An independent implementation of the cycles reproduces the recovery figures | 3.0, 24.0, 35.0 and 21.3% within 0.1 point | a difference above 0.1 point after both state points are reconciled |
| H-11 | MODEL | BLIND | The least favourable corner is the minimum over the whole swept box | a 10,000-point low-discrepancy search with local refinement finds no recovery below 21.30% | a valid point below 21.29% |
| H-12 | ALGEBRAIC | READ | The recorded ledger covers IT heat only; the 9 MW overhead and the desalination electricity lie outside its closure | a full-boundary ledger closes once both are entered as electricity in and heat out, leaving net electricity unchanged | the full-boundary ledger leaves a residual above 1e-6 of input, or net electricity changes |

### Temperature compatibility

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-13 | MODEL | READ | In the configurations that return 24.0% and 35.0%, rejected heat is too cool for solvent regeneration or steam | zero heat is available at or above 130 degC (120 degC plus the 10 K approach); the cycle sink is 35 degC and the gas-cooler inlet is below 130 degC | any rejected heat at or above 130 degC in SiC-300 A or SiC-max A |
| H-14 | MODEL | READ | Electricity falls steeply once the remainder must serve a process | at 300 degC supply: 12.1% with 120 degC regeneration, 8.9% with 150 degC steam, 4.0% with 200 degC, 0.5% with 250 degC, against 23.7% with an ambient sink | an independent frontier differing by more than 0.3 point at any band |
| H-15 | ALGEBRAIC | READ | The headline maxima (35.0% electricity, all steam bands, 23,841 cubic metres a day) belong to mutually exclusive configurations | no single configuration attains two of the three; the water maximum has zero cycle power and net electricity of -2.15 MW | one valid configuration attaining two of them |
| H-16 | ALGEBRAIC | READ | The 300 degC class supplies process heat to 280 degC, short of the 300 degC band edge | CK-E8-021 compares with the highest steam band (250 degC); compared with the band edge it fails for SiC-300 and holds for SiC-max | SiC-300 reaches 300 degC under the registered loop drop and approach |

### Matched computation and process heat

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-17 | ALGEBRAIC | READ | With heat demand set to whatever the integrated system emits, the purchased-energy comparison favours it at every relative computing efficiency e > 0 | integrated/today = 1.09/(1.09e + 1/0.857), below 1 for all e > 0 and tending to 0.934 as e tends to 0, where the facility is a resistive heater | an e > 0 with a ratio of 1 or more |
| H-18 | ALGEBRAIC | READ | With computation and heat demand both fixed, the comparison has a finite break-even efficiency | direct heat: e* = 1.09/(1.09 + 1/0.857) = 0.483 | a different closed form or value |
| H-19 | MODEL | READ | The 52 to 54% figure is conditional on e = 1, an assumption that has no registry entry | the saving varies with e under fixed demand and equals 51.7% (direct) and 54.2% (cascade) only at e = 1 | the saving is independent of e under fixed demand |
| H-20 | ALGEBRAIC | READ | The percentage depends on counting a unit of electricity and a unit of gas as equal | direct saving = (1/0.857)/(1.09x + 1/0.857) for a source-energy factor x: 51.7% at x = 1 and 30.0% at x = 2.5 | a different dependence on x |

### Shared-dataset amortization

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-21 | ALGEBRAIC | READ | The 92% and 98% figures come almost entirely from sharing, which any facility can do | a hyperscale facility computing once and sharing saves 90% and 98.0%; the energy site adds 2.2 and 0.4 points, a constant US$101M | a decomposition differing by more than 0.1 point |
| H-22 | NUMERIC | READ | On the registered sparse operator, conjugate gradients costs fewer FLOP per solve than the dataset methods at every level | covariant PCG costs 1.8, 2.8, 3.9 and 4.9 times the FLOP of CG at levels 2 to 5 (5% share), so the stored spectrum has no break-even against CG; the archive itself reports the operator cost above which this reverses | a level where the dataset method costs fewer FLOP than CG |
| H-23 | ALGEBRAIC | READ | The corpus price and the break-even count use different computations | E9.1 prices 9n^3 full spectra; E9.5 repays a Lanczos partial spectrum; at n = 1e6 and a 5% share the ratio is 450 | a ratio outside 440 to 460 |
| H-24 | ALGEBRAIC | READ | Stored eigenvectors dominate the published volume of the deepest tier | a 5% share at n = 1e6 needs about 50 EB against the 1.01 PB counted for eigenvalues | a volume below 1 EB under the archive's stated share and precision |

### Carbon accounting

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-28 | SOURCE | READ | The registry holds no emission factor for electricity; every CO2 figure counts gas alone | zero such entries among 155 | an electricity emission factor used by any protocol |
| H-29 | ALGEBRAIC | READ | At e = 1 with matched computation, gas-only accounting is exact for direct heat and conservative for the cascade | grid terms cancel for direct heat; the cascade also avoids 0.1211g t per MWh of IT electricity at grid intensity g | a residual grid term in the direct case at e = 1 |
| H-30 | ALGEBRAIC | READ | If the computation is additional, the refinery case lowers emissions only on a sufficiently clean grid | break-even grid intensity 0.166 t/MWh on the archive's 73 Mt basis and 0.194 t/MWh with boiler efficiency applied | a break-even outside 0.16 to 0.20 t/MWh |
| H-31 | ALGEBRAIC | READ | With heat matched to supply, the carbon comparison has a break-even computing efficiency | e* = 1 - 0.1938/g for grid intensity g in t/MWh | a different closed form |
| H-32 | MODEL | READ | The 73 Mt figure depends on the fate of refinery still gas | 65% of refinery fuel is recorded as Other, mainly still gas; avoided CO2 ranges from the full figure (displaced gas stays unburned) to that of purchased fuel alone (displaced still gas is burned elsewhere) | the figure is invariant to that fate |
### Rules for these five topics

1. **Energy.** Every ledger names its boundary. Overhead, pumping and desalination electricity enter as inputs and leave as heat.
2. **Temperature.** Heat is recorded with its supply and return temperatures. A process is served only by heat above its requirement plus the registered approach.
3. **Matching.** Computation is matched before energy is compared. Results are reported under both rules: heat demand equal to the integrated system's supply, and heat demand fixed in advance.
4. **Comparators.** Heat: gas boiler (the archive's), gas combined heat and power, electric boiler, industrial heat pump where the temperature allows. Solvers: gradient descent, conjugate gradients, conjugate gradients with incomplete Cholesky, and multigrid. Corpus: hyperscale computed once and shared.
5. **Carbon.** Every figure states its counterfactual (computation displaced or additional), its grid intensity and the fate of displaced fuel. Grid intensities are taken from a cited source at S7 before use.

## 8. Further hypotheses

### Replay

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-01 | NUMERIC | READ | A replay in the frozen environment produces the same 454 check names with 454 PASS | holds | a missing, extra, renamed or failing check |
| H-02 | NUMERIC | BLIND | Printed values, elapsed and local-rate fields excepted, match the recorded logs | E3 to E8 and D match exactly as printed; E1, E2 and E9 differ only in residual-size digits (magnitude below 1e-9) | any other printed difference |
| H-03 | NUMERIC | BLIND | Regenerated dataset files are numerically equivalent to the committed files and differ in bytes | bytes differ on a second machine; eigenvalues agree to 1e-9 relative; eigenspaces agree as mass-weighted projectors to 1e-6 | a larger eigenvalue or projector difference, or byte equality |
| H-04 | NUMERIC | READ | E2 hashes files that the same run has just written, so its 12 checksum checks are independent of the committed slice | with one committed entry altered beforehand, E2 still reports 75/75 | E2 reports the altered committed entry |

### Check audit

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-05 | NUMERIC | READ | The checks statically classed IDENTITY keep their verdict across every admissible input | PASS under every registered admissible perturbation of the registry | an admissible perturbation that turns one of them to FAIL (the check is then reclassified and the miss kept) |

### Fault audit

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-06 | NUMERIC | READ | The 41 faults divide as registered in inventory/faults.json | 23 PRODUCTION_PREDICATE, 7 OWN_PREDICATE, 9 ARITHMETIC, 2 RESTATEMENT | any fault whose traced path contradicts its class |
| H-07 | NUMERIC | READ | The non-convergence sentinel (-1) satisfies the E9.3 production comparisons | with the singular preconditioner given to PCG alone at every level, CK-E9-009, -010, -014, -015, -019 and -020 stay PASS | any of the six turns to FAIL |
| H-08 | NUMERIC | READ | With leakage switched off, the production check CK-E4-001 passes and CK-E4-003 fails | holds | either verdict differs |

### Dataset claims

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-25 | NUMERIC | BLIND | The fitting advantage depends on the target | for targets in the span of the degree-6 monomials, raw features give the lower error in every registered cell | the dataset basis wins any such cell |
| H-26 | NUMERIC | BLIND | The 0.17% precision covers the lowest 25 modes; accuracy degrades up the spectrum | on the level-4 sphere, the median relative error of the top quarter of modes exceeds 10% | a median at or below 10% |
| H-27 | NUMERIC | READ | The learned filter costs less per query than the stored-basis model | 1.844e6 against 2.050e6 FLOP at 2,562 vertices | a recount reversing the order |

### Benchmark provenance

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-33 | SOURCE | BLIND | Each of the 71 BENCH values appears at its stated location in its source, to stated rounding | 71 of 71 SOURCE_MATCH | any SOURCE_MISMATCH; unreachable sources are reported apart as SOURCE_UNAVAILABLE |
| H-34 | SOURCE | BLIND | The refinery 1,380 TBtu entry has one basis, heat demand or fuel input | the source settles it; E8 uses the value as heat (46 GW) and as fuel freed (41%) | the source supports both uses for the same number |
| H-35 | SOURCE | READ | Two proposal values enter calculations | post_t_low is read by E1 as a scan temperature; the 300 degC design point equals post_t_high under a DESIGN label | neither value affects any protocol output |

### Dimensional consistency

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-36 | ALGEBRAIC | BLIND | All registered conversions are dimensionally consistent | DM-01 to DM-14 hold in an independent units calculation | any inconsistent conversion |

### Models and physical measurements

| ID | Class | Basis | Hypothesis | Prediction | Refuted if |
|---|---|---|---|---|---|
| H-37 | SOURCE | READ | The archive contains computations and cited measurements, and no physical measurement made by the study | zero records of a chip, cycle, exchanger, tower, desalination unit or facility measured by the study | one such record |
| H-38 | SOURCE | BLIND | The SiC evidence supports survival at 500 degC and leaves accelerator-class computing efficiency open | the cited demonstration reports circuits far below accelerator scale and gives no FLOP per joule comparable with e* | the source supports e at or above 0.483 for accelerator-class logic |

## 9. Dimensional checks

| ID | Quantity | Conversion | Where |
|---|---|---|---|
| DM-01 | MMBtu to MWh | 1e6 x J/Btu / 3.6e9 | registry |
| DM-02 | gas CO2 per MWh | kg/MMBtu to t/MWh, HHV basis | registry |
| DM-03 | gas price per MWh | USD/MMBtu to USD/MWh | registry |
| DM-04 | FLOP per joule | (FLOP/s) / W with the sustained fraction | registry |
| DM-05 | area resistance to chip resistance | K cm2/W / cm2 to K/W | registry |
| DM-06 | coolant limit | degC - (K/W x W) | registry |
| DM-07 | ideal tower efficiency | (m/s2 x m) / (J/kg/K x K), absolute temperature required | E3, E5 |
| DM-08 | water output | kg/s to m3/day | E3 |
| DM-09 | desalination power | kWh/m3 x m3/day to W | E3 |
| DM-10 | site water use | L/kWh x MW to m3/day | E3, E7 |
| DM-11 | value added per MWh | kBtu/USD to USD/MWh | E8 |
| DM-12 | ethylene total | Btu/lb x million lb to TBtu | E8 |
| DM-13 | refinery heat to continuous power | TBtu/yr to GW | E8 |
| DM-14 | corpus energy and cost | FLOP to J to MWh to USD | E1, E9 |

## 10. Controls

### Adversarial

| ID | Fault | Predicted result |
|---|---|---|
| N-1 | one committed dataset entry altered before E2 runs | missed by E2; caught by a pre-run checksum against the committed manifest |
| N-2 | singular preconditioner given to PCG at every level of E9.3 | missed by six production checks; caught by a convergence gate |
| N-3 | leakage switched off | missed by CK-E4-001; caught by CK-E4-003 |
| N-4 | relative computing efficiency e = 0.01 in E8.3 | missed by CK-E8-024 and CK-E8-028; caught by the fixed-demand comparison |
| N-5 | full 24.0% electricity and full process heat credited together | caught by the temperature-resolved ledger |
| N-6 | process heat credited at 300 degC from the 300 degC class | caught by the supply-return-approach test |
| N-7 | desalination electricity set to zero | missed by the recorded closure; caught by the full-boundary ledger |
| N-8 | grid intensity omitted from an additional-computation carbon case | caught by the carbon ledger schema, which requires g and a counterfactual |
| N-9 | corpus shared at the energy site and recomputed at hyperscale, reported as an effect of the energy site | caught by the decomposition into sharing and siting |
| N-10 | break-even reported against gradient descent alone | caught by the comparator rule, which requires the strongest registered method |
| N-11 | a BENCH value altered by 10% with its citation kept | missed by the dependency protocol D; caught by source checking |
| N-12 | kBtu and MMBtu exchanged in the value-added conversion | caught by the units calculation |
| N-13 | a MODEL figure labelled PHYSICAL | caught by the evidence-class schema |
| N-14 | a check removed from a replay log, total line kept | caught by the 454-name roster |
| N-15 | the independent cycle model given expander efficiency 1.6 | caught by its own Carnot and entropy tests |
| N-16 | an earlier sealed file or an upstream file altered | caught by P-1 |

A control that behaves differently from its prediction is kept as a finding.

### Positive

| ID | Control |
|---|---|
| P-1 | every path outside RLT-DC-001A/ equals the pinned base |
| P-2 | the 12 committed dataset files match the committed manifest |
| P-3 | the independent cycle model reproduces a published reference cycle before use |
| P-4 | the amortization calculator reproduces the sign cases proved in RLT-RL-004B (H-25, H-25', H-25'') |
| P-5 | the units calculation accepts a set of known-correct conversions |
| P-6 | an unmodified replay yields 454 of 454 before any mutated run |

## 11. Connection to RLT-RL-004A and 004B

| ID | Accepted result | Source and class | Use here | Boundary |
|---|---|---|---|---|
| RL-1 | accounting identity T_a(R) - T_b(R) = dC - R ds, with its sign cases | 004B, PROOF (H-25, H-25', H-25'') | R is the number of developers in E9.1 or solves in E9.5; the identity holds for any additive cost | dollars and FLOP take the place of model charges; each is analysed in its own unit |
| RL-2 | construction, storage and instantiation are charged separately | 004A and 004B, method | spectrum computation, eigenvector storage and per-solve cost are charged separately | the accepted cost values stay with their finite exchange |
| RL-3 | the cheapest method changes with the comparator and with reuse | 004A findings; 004B H-16, INSTRUMENTED | every break-even names the strongest registered comparator | the accepted crossover counts (9 and 15) stay with their cells |
| RL-4 | output agreement is certified before costs are compared | 004A condition | solution error is matched before FLOP are compared, and computation is matched before energy is compared | exact equality is replaced by a registered tolerance, since the arithmetic is floating point |
| RL-5 | smallest, fastest to read and cheapest overall can be three different representations | 004B H-13, INSTRUMENTED | the stored share is examined separately for storage, per-solve cost and total | no prediction about the eigenbasis is taken from the finite result |

These links are about accounting method. The accepted studies concern a finite exchange on a ring, evaluated exactly under registered cost models. They supply no evidence about chips, heat, electricity or carbon, and no DataCenter result changes their accepted scope. A physical correspondence would need its own registration and its own measurements.

## 12. Acceptance criteria

1. All 454 checks, 41 faults, 155 entries and ten protocols have a final status.
2. The unmodified replay finishes before any mutated run is read.
3. All 38 hypotheses have a verdict with evidence, and the original wording is kept.
4. All 16 adversarial and six positive controls have a recorded result beside the prediction.
5. Each of the 71 benchmarks is SOURCE_MATCH, SOURCE_MISMATCH or SOURCE_UNAVAILABLE.
6. Each of the 19 claims has an evidence class and, where it is physical, the measurement that would test it.
7. A fresh clone verifies the seal, and every file outside `RLT-DC-001A/` equals the pinned base.

Acceptance of this study would cover its registered scope. It would leave physical performance, economics and deployment open.

## 13. Preservation and scope

- Upstream files stay unchanged. `run_all.sh` overwrites `Experiment Logs/` and `dataset_slice/`, so every replay runs in a separate copy.
- RLT, RLT-RV and all accepted folders stay unchanged.
- The author's work is paraphrased and attributed. Private correspondence is neither quoted nor relied on.
- Questions for the author are listed below and have not been sent.

| ID | Question |
|---|---|
| AQ-1 | The manuscript file and its version, for claim locators |
| AQ-2 | The intended meaning of the sentence joining 24.0 to 35.0% electricity with the remainder serving every steam band: one facility, or alternatives |
| AQ-3 | The expected computing efficiency e of SiC logic relative to silicon, with its basis |
| AQ-4 | Whether the 46 GW of refinery computation replaces existing computation or is additional |
| AQ-5 | The number of developers expected to need the deepest tier, and the use of its full spectrum |
| AQ-6 | The storage plan for eigenvectors of the stored share |
| AQ-7 | The heat-or-fuel basis of the 1,380 TBtu figure and the intended fate of displaced still gas |
| AQ-8 | The transport distance and heat-exchange losses expected between chip coolant and process |

## 14. Approval requested

1. The pinned candidate, the hypotheses and the controls above.
2. The manuscript file, or approval to proceed from the README claims with locators pending.
3. Stages S0 to S9 under the limits in the roadmap, or a subset.
