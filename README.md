# Nordic-32 2045 EP PowerFactory Model

This project provides a DIgSILENT PowerFactory 2026 model of a constructed 2045 Swedish operating point based on the IEEE PES TR-19 Nordic-32 benchmark and Svenska kraftnät’s *Elektrifiering planerbart* (EP) scenario. It compares frequency, rotor-angle and short-term voltage responses, N-1 security, and short-circuit levels as planned nuclear projects are removed and their output is replaced with wind generation.

**Start here:** Get the project export from the [v1.0 release archive](https://github.com/SimranMandal-15/Nordic-32_2045_EP_PowerFactory/releases/tag/v1.0), then follow the [PowerFactory workflow](#powerfactory-workflow). The [model assumptions](#operating-point), [case mapping](#cases), and [changes from the base model](#change-log-relative-to-haighs-model) are documented below.

## Credit and origin

This model is a further development of existing, published work:

- **Original test system:** IEEE PES Task Force on Test Systems for Voltage Stability Analysis and
  Security Assessment, *Test Systems for Voltage Stability Analysis and Security Assessment*,
  Technical Report PES-TR19, 2015.
- **Base model:** P. Haigh, C. Wallmark and M. Bollen, "Reproducible method for modifying a published
  electricity network model for transmission expansion planning," *Energies*, vol. 18, no. 16,
  p. 4446, 2025. https://doi.org/10.3390/en18164446
- **SMR modelling approach:** D. A. Malau, S. Mandal, J. K. Nøland and L. Bertling Tjernberg,
  "Grid stability impacts of small modular reactor placement strategies in the Nordic-32 test
  system," IEEE PES ISGT Europe, 2026.

<!-- TODO: confirm Peter Haigh's permission to publish and the licence of his model -->

All changes relative to Haigh's model are listed in the [change log](#change-log-relative-to-haighs-model).

---

## Requirements

- DIgSILENT PowerFactory **2026** (older versions may not import the `.pfd` file)

## Files

| File | Content |
|---|---|
| [`Nordic_Mandal 2045 Swedish EP Scenario.pfd`](Nordic_Mandal%202045%20Swedish%20EP%20Scenario.pfd) | PowerFactory project (exported without results) |
| `README.md` | this description |
| `CITATION.cff` | citation information |
| `LICENSE` | licence |

## PowerFactory workflow

1. Import the project in PowerFactory 2026 using **File → Import → Data (*.pfd)**. Activate the imported project and its study case.
2. Select the operation scenario for the desired case using the [C1–C6 mapping](#cases). Start with C1 (`Z100`) to check the base operating point.
3. Run the AC load flow with generator reactive-power limits enabled. Check transmission bus voltages, branch loading and the slack exchange against the [C1 validation notes](#validation-case-c1).
4. Initialise the RMS simulation and run the 200 s disturbance-free check. Then select the E1, E2 or E3 event folder and follow the timing in [Disturbances and analyses](#disturbances-and-analyses).
5. Export the recorded signals and document the active scenario and event settings. Run the branch-outage screening and IEC 60909 short-circuit calculation separately from the RMS simulations.

---

## Operating point

A constructed **windy winter night in 2045**, based on the scenario *Elektrifiering planerbart* (EP)
of Svenska kraftnät's long-term market analysis 2024 (LMA 2024). EP is the 2045 scenario with the
most nuclear power (14.7 GW).

| Quantity | Value |
|---|---|
| Total load | 39 GW (EP annual consumption of about 343 TWh averaged over the year) |
| Solar | 0 (night) |
| Installed wind | 32.6 GW (onshore + offshore, EP 2045) |
| Wind dispatch (C1) | 17.0 GW, 52 % of installed capacity for all units |
| Wind distribution | by 2023 installed shares per bidding zone: SE1 19 %, SE2 42 %, SE3+SE4 39 % |
| Nuclear dispatch | 90 % of rating (SvK maximum winter availability), governor limit 95 % |
| CHP dispatch | 14 % of installed capacity |
| Hydro dispatch | 76 % of installed capacity (balancing, with governor headroom) |
| Slack | G20 at bus 4072 (external equivalent), absorbs the net export |

**Load and generation by area (case C1):**

| Area | Load (GW) | Generation (GW) |
|---|---|---|
| North | 15.2 | 21.8 |
| Central | 15.2 | 10.3 |
| South | 8.6 | 10.9 |
| Equiv. | 0.0 | −2.6 |

Areas as defined in TR-19 (bus 4031 belongs to North). Negative generation: net export absorbed
by the slack G20. The difference between generation and load corresponds to network losses and
the voltage dependence of the loads. Note that the TR-19 areas differ from the Swedish bidding
zones SE1–SE4.

---

## Nuclear units

Plants are assigned to the Nordic-32 bus closest to their location in the corresponding part of
the network; the site names are used for readability. Total installed nuclear capacity: **14,340 MW**.

| Plant | Bus | Unit (model) | Technology | Units × MW | Installed (MW) | Status in the cases |
|---|---|---|---|---|---|---|
| Forsmark 1–3 | 4047 | G15 4047 Nuclear | existing BWR | 3 units | 3280 | kept |
| Oskarshamn 3 | 4051 | G16 4051 Nuclear | existing BWR | 1 × 1400 | 1400 | kept (tripped in E1) |
| Ringhals 3–4 | 4062 | G17 4062 Nuclear | existing PWR | 2 units | 2200 | kept |
| Ringhals | 4062 | G17 4062 SMR | Rolls-Royce SMR | 3 × 470 | 1410 | kept (supplier selected) |
| Nyköping | 1043 | G7 1043 SMR | GE BWRX-300 | 4 × 300 | 1200 | kept (supplier selected) |
| Malmö | 4063 | G18 4063 SMR | GE BWRX-300 | 3 × 300 | 900 | removed in C2 |
| Valdemarsvik | 1042 | G6 1042 SMR | GE BWRX-300 | 5 × 300 | 1500 | removed in C3 |
| Oskarshamn | 4051 | G16 4051 New Nuclear | EPR | 1 × 1680 | 1680 | removed in C4 |
| Norrsundet | 4031 | G12 4031 SMR | SEALER-55 | 14 × 55 | 770 | removed in C5 |

<!-- TODO: check the unit names (G15 4047 Nuclear etc.) against the .pfd -->

## Cases

The existing reactors and the two projects that have already selected a reactor supplier
(Ringhals and Nyköping) are kept in all cases. The other planned projects are removed
**successively**, so each case includes the removals of all previous cases.

The lost output is replaced by higher wind dispatch; the **installed wind capacity is unchanged**.
The replacement goes first to the wind unit at the same bus (up to 95 % of its rating); any
remainder goes to other wind units in the same bidding zone. Hydro, CHP, load and network are
the same in all cases.

| Case | Scenario | Additional project removed | Cumulative removed (GW) | Lost output (GW) | Wind dispatch (GW / % of installed) | E_kin (GWs) |
|---|---|---|---|---|---|---|
| C1 | Z100 | none (all nuclear) | 0 | – | 17.0 / 52 % | 179 |
| C2 | Z1 | Malmö, G18 4063 SMR | 0.90 | 0.81 | 17.8 / 55 % | 173 |
| C3 | Z2 | + Valdemarsvik, G6 1042 SMR | 2.40 | 1.35 | 19.1 / 59 % | 163 |
| C4 | Z3 | + Oskarshamn EPR, G16 4051 New Nuclear | 4.08 | 1.51 | 20.7 / 63 % | 152 |
| C5 | Z4 | + Norrsundet, G12 4031 SMR | 4.85 | 0.69 | 21.3 / 65 % | 147 |
| C6* | Z5 | + Ringhals SMR, Nyköping SMR (no new nuclear) | 7.46 | 2.35 | 23.7 / 73 % | 129 |

E_kin = kinetic energy of all online synchronous machines. Lost output = 90 % of the removed rating.

\* C6 is an additional sensitivity case beyond the C1–C5 comparison. In C6 the SE3+SE4 wind
units are full (95 %), so 0.57 GW of the replacement goes to SE2.

<!-- TODO: if the "northern replacement" variant (scenarios N100, N2–N5) is also published, describe it here -->

---

## Dynamic models

| Component | Model |
|---|---|
| Synchronous machines | TR-19 data, ratings scaled to installed capacity (S_n = P_inst / cos φ_n, TR-19 per-unit data kept) |
| Excitation, PSS, OEL | SEXS, PSS2A, MAXEX2 (TR-19 settings) |
| Hydro governors | HYGOV |
| Nuclear / thermal / SMR governors | IEEEG1 (TR-19 settings) |
| Large nuclear | H = 6 s (G17 Nuclear: x_d = 2.2 pu) |
| SMRs | round-rotor TR-19 nuclear data with H = 6.5 s, x_d = 2.0 pu, rated power factor 0.95; same per-unit data for all SMR technologies |
| Hydro / thermal | H = 3 s |
| Synchronous condensers | H = 2 s, no PSS |
| Wind | WECC Type 4: REGC_A + REEC_A with local voltage control, Q priority, Q limits ±0.436 pu. Plant controller REPC_A not included, so wind runs at constant active power and provides no inertia or frequency response |
| Loads | voltage-dependent: P exponent 1, Q exponent 2, no frequency dependence (as TR-19) |
| Tap changers | 22 distribution transformers (TR-19 settings); all at their limits in this operating point |

**Initialisation check:** a 200 s simulation without disturbance stays flat (frequency deviation below 10⁻⁶ Hz).

## Disturbances and analyses

| ID | Event | Run length |
|---|---|---|
| E1 | Trip of Oskarshamn 3 (G16 4051 Nuclear, 1260 MW) at t = 1.0 s | 200 s |
| E2 | Three-phase fault on L4045-4062, 1 % of the line length from Ringhals (bus 4062), at t = 1.0 s, cleared after 100 ms by opening the line; CCT found with 1 ms resolution | 60 s (CCT runs 10–15 s) |
| E3 | TR-19 reference fault: three-phase fault on L4032-4044, 1 % from bus 4032, at t = 1.0 s, cleared after 100 ms | 60 s |
| N-1 | All 93 single branch outages (AC load flow); loading ≤ 150 % short-term limit; outages of elements that model several parallel circuits treated as exceptional contingencies (SO GL) | – |
| SCL | IEC 60909 maximum three-phase short-circuit power (c = 1.1) at the nuclear buses | – |

**Metrics for comparing the cases:** frequency nadir and steady-state frequency (exponential fit for
t ≥ 60 s) at the central bus 4044; RoCoF averaged over 500 ms at bus 4044 and at bus 4051 of the
tripped unit; CCT for E2; rotor angle of Ringhals relative to Forsmark; SCL at the nuclear buses.

---

## Change log relative to Haigh's model

### Part A – 2045 EP network and dispatch

<!-- TODO: paste the detailed per-element tables (old → new) from the previous README version here -->

| Change | Count |
|---|---|
| Added circuits | 28 on 8 corridors (20 at 130 kV, 8 at 400 kV) |
| Uprated transformers | 28 (7 generator step-up, 19 distribution, 2 at 400/130 kV) |
| Shunt changes | 4012-Ind connected (100 Mvar); 4071-Ind reconnected and uprated 400 → 700 Mvar; 4021-Cap −200 Mvar; 4022-Cap −400 Mvar |
| New generation | new-build nuclear units (see above), wind units at all generator buses |
| Inertia correction | G17 Nuclear: H 6.5 → 6 s, x_d 2.0 → 2.2 pu |

### Part B – 2023 wind distribution and local replacement

**Wind ratings** (App.Pow., MVA; total installed 32.6 GW unchanged; rating factor = 1 for all units):

| Unit | Zone | Old | New |
|---|---|---|---|
| G1 1012 Wind | SE1 | 1411.3 | 886.8 |
| G2 1013 Wind | SE1 | 1270.1 | 798.1 |
| G3 1014 Wind | SE1 | 1129.0 | 709.5 |
| G9 4011 Wind | SE1 | 2399.1 | 1507.6 |
| G10 4012 Wind | SE1 | 3951.5 | 2483.1 |
| G4 1021 Wind | SE2 | 2054.4 | 2986.7 |
| G5 1022 Wind | SE2 | 1896.3 | 2757.0 |
| G8 2032 Wind | SE2 | 2212.4 | 3216.5 |
| G11 4021 Wind | SE2 | 1817.3 | 2642.1 |
| G12 4031 Wind | SE2 | 2054.4 | 2986.7 |
| G6 1042 Wind | SE3+SE4 | 1669.1 | 1577.2 |
| G7 1043 Wind | SE3+SE4 | 2002.9 | 1892.6 |
| G14 4042 Wind | SE3+SE4 | 2336.7 | 2208.0 |
| G15 4047 Wind | SE3+SE4 | 1780.4 | 1682.3 |
| G16 4051 Wind | SE3+SE4 | 667.6 | 630.9 |
| G17 4062 Wind | SE3+SE4 | 1669.1 | 1577.2 |
| G18 4063 Wind | SE3+SE4 | 4005.8 | 3785.2 |

**Wind dispatch per bus and case (MW):**

| Unit | C1 | C2 | C3 | C4 | C5 |
|---|---|---|---|---|---|
| G1 1012 | 438.7 | 438.7 | 438.7 | 438.7 | 438.7 |
| G2 1013 | 394.8 | 394.8 | 394.8 | 394.8 | 394.8 |
| G3 1014 | 350.9 | 350.9 | 350.9 | 350.9 | 350.9 |
| G4 1021 | 1477.4 | 1477.4 | 1477.4 | 1477.4 | 1477.4 |
| G5 1022 | 1363.7 | 1363.7 | 1363.7 | 1363.7 | 1363.7 |
| G6 1042 | 780.1 | 780.1 | 1423.4 | 1423.4 | 1423.4 |
| G7 1043 | 936.2 | 936.2 | 1072.8 | 1341.5 | 1341.5 |
| G8 2032 | 1591.0 | 1591.0 | 1591.0 | 1591.0 | 1591.0 |
| G9 4011 | 745.7 | 745.7 | 745.7 | 745.7 | 745.7 |
| G10 4012 | 1228.3 | 1228.3 | 1228.3 | 1228.3 | 1228.3 |
| G11 4021 | 1306.9 | 1306.9 | 1306.9 | 1306.9 | 1306.9 |
| G12 4031 | 1477.4 | 1477.4 | 1477.4 | 1477.4 | 2170.4 |
| G14 4042 | 1092.2 | 1092.2 | 1251.6 | 1565.0 | 1565.0 |
| G15 4047 | 832.1 | 832.1 | 953.6 | 1192.4 | 1192.4 |
| G16 4051 | 312.1 | 312.1 | 357.6 | 569.4 | 569.4 |
| G17 4062 | 780.1 | 780.1 | 894.0 | 1117.9 | 1117.9 |
| G18 4063 | 1872.3 | 2682.3 | 2812.2 | 3067.6 | 3067.6 |
| G19 4071, G20 4072 | 0 | 0 | 0 | 0 | 0 |
| **Total** | **16 979.9** | **17 789.9** | **19 139.9** | **20 651.9** | **21 344.9** |

**Transformers uprated:**

| Transformer | Old (MVA) | New (MVA) |
|---|---|---|
| Tr1022-4022 | 1800 | 2900 |
| Tr4031-g12 | 3053 | 4000 |
| Tr1022-g5 | 2828 | 3300 |

**Voltage control (base-case transmission voltages within 0.95–1.05 pu):**

| Element | Change |
|---|---|
| 4031-Cap, 4041-Cap, 4042-Cap, 4043-Cap, 4061-Cap | switched off (−200 Mvar each) |
| 4046-Cap | switched off (−400 Mvar) |
| 4031 St.Cn. | voltage setpoint <!-- TODO: old --> → <!-- TODO: new --> pu |
| 4032-Ind | new shunt reactor, <!-- TODO --> Mvar |
| L4043-4047 | <!-- TODO: extra circuit removed / kept and added to contingency list --> |

---

## Validation (case C1)

- Load flow converges with all generator reactive-power limits respected.
- All base-case transmission voltages within 0.95–1.05 pu.
- N-1: all ordinary contingencies converge without voltage violations; maximum loading 139.8 %
  (corridor 1021-1022, 97 % in the base case because of the high northern wind output), below the
  150 % short-term limit.
- Flat run stable (200 s, frequency deviation below 10⁻⁶ Hz).

## Limitations

- RMS simulations of a reduced model at a single, constructed operating point.
- All hydro units remain online at part load, which gives an upper bound on inertia.
- TR-19 governor settings; simplified unit-commitment and control assumptions.
- Wind provides no synthetic inertia or fast frequency reserve; plant controllers (REPC_A) not modelled.
- Distribution tap changers are at their limits, so voltage is assessed at transmission level in the
  short term only, without load restoration.
- The slack G20 (external equivalent) absorbs the net export and has fixed mechanical power.

---

## Citation

If you use this model, please cite the repository (see `CITATION.cff`):

```bibtex
@misc{mandal2026nordic32,
  author       = {Mandal, Simran},
  title        = {{Nordic-32 2045 EP dynamic model in DIgSILENT PowerFactory}},
  year         = {2026},
  version      = {1.0},
  howpublished = {GitHub repository},
  url          = {https://github.com/SimranMandal-15/Nordic-32_2045_EP_PowerFactory/releases/tag/v1.0}
}
```

<!-- TODO: replace the url with the Zenodo DOI once the release is archived -->

## Acknowledgements

This work is funded by the Swedish Radiation Safety Authority (SSM) <!-- TODO: grant number --> and
carried out at KTH Royal Institute of Technology. The base model was developed by Peter Haigh and
co-authors. The SMR modelling builds on the master's thesis of Dielita Anggitria Malau.

Claude (Anthropic) was used to assist with drafting this README and the plotting scripts; all
content was checked by the authors.

## Licence

<!-- TODO: confirm; CC BY 4.0 suggested if compatible with Haigh's model -->
See `LICENSE`.
