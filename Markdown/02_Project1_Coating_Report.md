---
name: "ves-report-project1-coating"
title: "Project 1 Technical Report – Coating Thickness Variation in Thrust Bearing MG Material"
type: "text/markdown"
---

# Project 1 Technical Report
## Coating Thickness Variation in Thrust Bearing MG Material

**Remote Industrial Engineering Collaboration – 2026**
**Virrudheeswara Engineering Services (VES Groups), Tamil Nadu, India**

Document status: DRAFT FOR COMPANY VERIFICATION – [REQUIRES CONFIRMATION FROM VES GROUPS]
Prepared by: Vimal Shingala, MSc Automotive Engineering (Distinction), AMIMechE, Six Sigma Green Belt
Report reference: VES-P1-2026-01 (proposed) | Revision: A1 (draft)

---

## Contents

1. Engineering problem statement
2. Manufacturing process overview
3. Potential root-cause investigation framework
4. Fishbone (Ishikawa) analysis
5. 5-Why analysis template
6. Process parameter monitoring sheet
7. Coating thickness measurement template
8. Corrective and preventive action (CAPA) framework
9. Process validation plan
10. Before-and-after comparison template
11. Contribution statement and evidence gaps

---

## 1. Engineering Problem Statement

The company reported coating irregularities and thickness variation on thrust bearing MG material. Coating thickness variation on bearing surfaces is a significant quality concern because:

- Coating thickness directly influences bearing clearance, load capacity, wear behaviour and fatigue life.
- Insufficient coating can expose the substrate, accelerating wear and seizure risk.
- Excessive coating can alter assembly clearances, increase finishing losses and, in some overlay systems, reduce fatigue strength.
- Non-uniform thickness across a single component or across a batch suggests an unstable process rather than an isolated part defect.

**Problem statement (draft, to be confirmed by VES Groups):**

> Coating thickness measurements on thrust bearing MG material show variation [ACTUAL COMPANY DATA REQUIRED – magnitude, location and frequency of variation to be confirmed] that affects conformance to the specified thickness requirement [ACTUAL COMPANY DATA REQUIRED – specification range to be confirmed], resulting in [ACTUAL COMPANY DATA REQUIRED – rejection, rework or concession rates].

**Scope of this investigation:** the coating application and inspection process for thrust bearing MG material as described by company personnel. The substrate metallurgy, surface preparation method and coating chemistry used at VES Groups have not been independently verified and are treated as open points throughout this report: [REQUIRES CONFIRMATION FROM VES GROUPS].

### Evidence available / not available

| Item | Status |
|---|---|
| Problem reported by company | Company-reported observation – [REQUIRES CONFIRMATION FROM VES GROUPS] |
| Written problem statement or complaint record | [ACTUAL COMPANY DATA REQUIRED] |
| Historical coating thickness measurement data | [ACTUAL COMPANY DATA REQUIRED] |
| Specification / drawing tolerance for coating thickness | [ACTUAL COMPANY DATA REQUIRED] |
| Measurement method and equipment used | [REQUIRES CONFIRMATION FROM VES GROUPS] |
| Rejection / rework statistics | [ACTUAL COMPANY DATA REQUIRED] |
| Date range of the issue | [ACTUAL COMPANY DATA REQUIRED] |

---

## 2. Manufacturing Process Overview

The following generic process flow represents a typical bearing overlay/coating process as understood from technical discussion. It is an illustrative reconstruction for technical explanation, not a verified record of the VES Groups line layout.

**Figure 1.1 – Illustrative coating process flow (generated for technical explanation; not an original company drawing or process map).**

```mermaid
flowchart LR
  A["Incoming MG material / substrate"] --> B["Surface preparation (cleaning / degreasing)"]
  B --> C["Surface conditioning / roughening [REQUIRES CONFIRMATION]"]
  C --> D["Coating application"]
  D --> E["Curing / drying / bonding [REQUIRES CONFIRMATION]"]
  E --> F["Finishing (if applicable)"]
  F --> G["Coating thickness measurement"]
  G --> H{"Conforms to specification?"}
  H -- "Yes" --> I["Release to next operation"]
  H -- "No" --> J["Rejection / rework / concession"]
  J --> K["Defect data capture"]
```

**Typical causes of coating thickness non-uniformity in processes of this type** (engineering considerations proposed during discussion; not confirmed root causes):

- **Surface preparation:** residual oil, oxide, or inadequate surface activation produces poor wetting or bonding, which can show up as thin, patchy or blistered areas.
- **Application parameters:** application time, temperature, solution/gel concentration, bath age, agitation and dwell/withdrawal rate all influence deposited thickness and its distribution.
- **Component geometry and fixturing:** thrust faces, oil grooves and edges produce locally different mass-transfer and drainage conditions; edge-thickness buildup is a classic geometry-driven effect.
- **Substrate condition:** substrate porosity, composition variation, pre-machining condition or prior treatments can change local deposition behaviour.
- **Process repeatability:** lack of standardised work (parameter sheets, timed operations) allows operator-to-operator and batch-to-batch drift.
- **Inspection method:** if thickness measurement locations, instrument calibration, and measurement technique are not defined, apparent variation may partly be measurement variation rather than process variation. This is why a Measurement System Analysis (MSA) is recommended before drawing process conclusions.

**Important:** the relative importance of these factors at VES Groups is unknown. They form the *candidate cause list* for the investigation framework in Section 3, not confirmed findings.

---

## 3. Potential Root-Cause Investigation Framework

A DMAIC-based framework **was used** to structure this investigation (applied during the technical discussions with company personnel):

**Figure 1.2 – Recommended DMAIC investigation workflow for coating thickness variation.**

```mermaid
flowchart TD
  subgraph Define["DEFINE"]
    D1["Confirm problem with data:
    where, when, how much"] --> D2["Define specification
    and CTQ: coating thickness"]
    D2 --> D3["Agree scope, team, timeline"]
  end
  subgraph Measure["MEASURE"]
    M1["Verify measurement method
    and calibration"] --> M2["MSA / gauge R&R
    (recommended)"]
    M2 --> M3["Collect baseline thickness
    by location and batch"]
  end
  subgraph Analyse["ANALYSE"]
    A1["Pareto of defect types /
    locations"] --> A2["Fishbone + 5-Why on
    dominant causes"]
    A2 --> A3["Compare good vs bad
    batches / parameter records"]
  end
  subgraph Improve["IMPROVE"]
    I1["Prioritise causes by
    evidence and feasibility"] --> I2["Trial corrective actions
    on controlled runs"]
    I2 --> I3["Verify by repeat
    measurement"]
  end
  subgraph Control["CONTROL"]
    C1["Update parameter sheet
    and standard work"] --> C2["Define SPC / monitoring
    plan"]
    C2 --> C3["CAPA closure and
    periodic audit"]
  end
  D3 --> M1
  M3 --> A1
  A3 --> I1
  I3 --> C1
```

Key points agreed in principle during technical discussion (subject to confirmation):

1. Any conclusions about the coating process must be separated from conclusions about the *measurement system*. A gauge repeatability and reproducibility (Gauge R&R) study on the thickness measurement method is the recommended first step.
2. Thickness should be recorded at defined, numbered locations on each component (see Figure 1.3), not at arbitrary points, so that location-dependent patterns become visible.
3. Batch, shift, operator, bath/batch of coating media and substrate lot should be logged alongside each measurement to enable stratification.

---

## 4. Fishbone (Ishikawa) Analysis

**Figure 1.3 – Fishbone diagram: potential causes of coating thickness variation (applied analysis, prepared jointly with company personnel; illustrative rendering – not an original company record).**

```mermaid
flowchart LR
  E["Coating thickness variation
  on thrust bearing MG material"]
  M1["Man / Method"]
  M2["Machine / Equipment"]
  M3["Material / Substrate"]
  M4["Measurement"]
  M5["Environment"]
  P1["Parameter not standardised
  [REQUIRES CONFIRMATION]"] --> M1
  P2["Operator technique variation"] --> M1
  P3["Dwell / withdrawal time
  not timed"] --> M1
  P4["Application equipment worn /
  unmaintained [REQUIRES CONFIRMATION]"] --> M2
  P5["Bath agitation /
  circulation insufficient"] --> M2
  P6["Temperature control
  deviation"] --> M2
  P7["Substrate surface condition
  (oil, oxide, roughness)"] --> M3
  P8["Coating media concentration /
  bath age / contamination"] --> M3
  P9["Geometry: edges, grooves,
  thrust face drainage"] --> M3
  P10["Instrument calibration
  status"] --> M4
  P11["Non-defined measurement
  locations"] --> M4
  P12["Technique: probe angle,
  pressure, substrate effect"] --> M4
  P13["Ambient humidity /
  temperature during
  application or curing"] --> M5
  M1 --> E
  M2 --> E
  M3 --> E
  M4 --> E
  M5 --> E
```

Each branch should be verified or eliminated by evidence (measurement study, parameter records, controlled trials) before a root cause is declared. No cause in this diagram should be presented to a customer or auditor as a confirmed finding: [REQUIRES CONFIRMATION FROM VES GROUPS].

**Figure 1.4 – Recommended coating thickness measurement-location illustration (illustrative engineering visual – generated for technical explanation).**

```svg
<svg viewBox="0 0 640 300" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="640" height="300" fill="#ffffff"/>
  <text x="320" y="22" text-anchor="middle" font-family="Helvetica, Arial, sans-serif" font-size="13" fill="#333">Thrust bearing MG material – suggested thickness measurement locations (schematic, not to scale)</text>
  <circle cx="180" cy="170" r="95" fill="none" stroke="#8a8f98" stroke-width="3"/>
  <circle cx="180" cy="170" r="55" fill="none" stroke="#8a8f98" stroke-width="2" stroke-dasharray="6 4"/>
  <circle cx="180" cy="170" r="4" fill="#333"/>
  <text x="180" y="152" text-anchor="middle" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#333">Centre bore</text>
  <g font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#0b5394">
    <circle cx="180" cy="88" r="5" fill="#0b5394"/><text x="196" y="85">L1 (12 o'clock)</text>
    <circle cx="252" cy="128" r="5" fill="#0b5394"/><text x="264" y="126">L2 (2 o'clock)</text>
    <circle cx="252" cy="212" r="5" fill="#0b5394"/><text x="264" y="216">L3 (4 o'clock)</text>
    <circle cx="180" cy="252" r="5" fill="#0b5394"/><text x="196" y="258">L4 (6 o'clock)</text>
    <circle cx="108" cy="212" r="5" fill="#0b5394"/><text x="40" y="230">L5 (8 o'clock)</text>
    <circle cx="108" cy="128" r="5" fill="#0b5394"/><text x="40" y="120">L6 (10 o'clock)</text>
  </g>
  <rect x="430" y="90" width="180" height="160" fill="#f5f6f8" stroke="#8a8f98"/>
  <g font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#333">
    <text x="440" y="112">Notes</text>
    <text x="440" y="134">• Fixed, numbered locations</text>
    <text x="440" y="152">• Same locations each part</text>
    <text x="440" y="170">• Record location ID with</text>
    <text x="448" y="188">each reading</text>
    <text x="440" y="210">• Verify instrument calibration</text>
    <text x="440" y="232">• Gauge R&R recommended</text>
  </g>
</svg>
```

---

## 5. 5-Why Analysis Template

To be completed **with company records and personnel**. One template per confirmed defect mode.

| Field | Entry |
|---|---|
| Component / part number | [ACTUAL COMPANY DATA REQUIRED] |
| Defect mode (e.g. coating thin at location L3) | [ACTUAL COMPANY DATA REQUIRED] |
| Date / batch affected | [ACTUAL COMPANY DATA REQUIRED] |
| Why 1 – Why did the non-conformance occur? | [ACTUAL COMPANY DATA REQUIRED] |
| Why 2 – Why did that condition arise? | [ACTUAL COMPANY DATA REQUIRED] |
| Why 3 – Why was it not detected? | [ACTUAL COMPANY DATA REQUIRED] |
| Why 4 – Why was the process not controlled? | [ACTUAL COMPANY DATA REQUIRED] |
| Why 5 – Why did the system allow it? | [ACTUAL COMPANY DATA REQUIRED] |
| Root cause (system-level) | [ACTUAL COMPANY DATA REQUIRED] |
| Corrective action owner / date | [ACTUAL COMPANY DATA REQUIRED] |
| Verification evidence reference | [ACTUAL COMPANY DATA REQUIRED] |

---

## 6. Process Parameter Monitoring Sheet

Editable sheet; actual parameter names and target values must come from the company process sheet: [ACTUAL COMPANY DATA REQUIRED].

| # | Parameter | Unit | Target / Range | Recorded value (Batch A) | Recorded value (Batch B) | Recorded by | Date |
|---|---|---|---|---|---|---|---|
| 1 | Surface cleaning method / time | – | [ACTUAL COMPANY DATA REQUIRED] | | | | |
| 2 | Coating media concentration | – | [ACTUAL COMPANY DATA REQUIRED] | | | | |
| 3 | Coating media temperature | °C | [ACTUAL COMPANY DATA REQUIRED] | | | | |
| 4 | Application dwell / exposure time | s or min | [ACTUAL COMPANY DATA REQUIRED] | | | | |
| 5 | Withdrawal / application rate | – | [ACTUAL COMPANY DATA REQUIRED] | | | | |
| 6 | Curing temperature / time | °C / min | [ACTUAL COMPANY DATA REQUIRED] | | | | |
| 7 | Bath age / number of parts processed | parts | [ACTUAL COMPANY DATA REQUIRED] | | | | |
| 8 | Ambient temperature / humidity | °C / %RH | [ACTUAL COMPANY DATA REQUIRED] | | | | |
| 9 | Operator / shift | – | – | | | | |
| 10 | Substrate lot number | – | – | | | | |

---

## 7. Coating Thickness Measurement Template

| Measurement date | Location ID (see Fig. 1.4) | Required specification | Actual thickness | Inspection method (instrument) | Instrument calibration ref | Inspector | Pass / fail |
|---|---|---|---|---|---|---|---|
| [ACTUAL COMPANY DATA REQUIRED] | L1 | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] |
| | L2 | | | | | | |
| | L3 | | | | | | |
| | L4 | | | | | | |
| | L5 | | | | | | |
| | L6 | | | | | | |

**SIMULATED EXAMPLE – NOT VES GROUPS DATA.** The following row set demonstrates how the sheet is completed and how a location-dependent pattern is interpreted. It is fictitious and must not be used or cited as project data.

| Measurement date | Location ID | Required spec (µm) | Actual (µm) | Method | Pass/fail |
|---|---|---|---|---|---|
| Example: 2026-04-01 | L1 | 20–30 | 26 | Eddy current, calibrated | Pass |
| Example: 2026-04-01 | L2 | 20–30 | 24 | Eddy current | Pass |
| Example: 2026-04-01 | L3 | 20–30 | 17 | Eddy current | Fail (low) |
| Example: 2026-04-01 | L4 | 20–30 | 25 | Eddy current | Pass |
| Example: 2026-04-01 | L5 | 20–30 | 24 | Eddy current | Pass |
| Example: 2026-04-01 | L6 | 20–30 | 26 | Eddy current | Pass |

Interpretation in the simulated example: a repeated low reading at one angular position would direct attention toward application/fixturing orientation effects rather than random variation. No such pattern is claimed for VES Groups without data.

---

## 8. Corrective and Preventive Action (CAPA) Framework

| Step | Action | Responsible (proposed) | Evidence required to close | Status |
|---|---|---|---|---|
| C1 | Contain: segregate and 100% inspect affected stock | VES production/QC – [REQUIRES CONFIRMATION FROM VES GROUPS] | Containment record, inspection results | [REQUIRES CONFIRMATION FROM VES GROUPS] |
| C2 | Verify measurement system (Gauge R&R) before drawing process conclusions | Proposed joint activity | MSA study report | Proposed |
| C3 | Stratify data by location, batch, shift, substrate lot | Proposed joint activity | Stratified data set | Proposed |
| C4 | Root cause confirmed by evidence (5-Why supported by trial data) | Joint | Trial records, revised 5-Why | Proposed |
| C5 | Corrective action: parameter standardisation and operator instruction update | VES production | Updated process sheet / standard work | Proposed |
| C6 | Preventive action: add parameters to monitoring sheet; define reaction plan | Joint | Monitoring sheet in use, audit record | Proposed |
| C7 | Effectiveness check after agreed number of production runs | VES QC | Post-action measurement data vs baseline | Proposed |

No step above should be reported as completed without company evidence.

---

## 9. Process Validation Plan

Proposed validation sequence (recommended analysis framework; not claimed as completed):

1. **Pre-condition:** measurement system verified (MSA acceptable per agreed criteria, e.g. GRR below the threshold agreed with the company).
2. **Baseline run:** minimum sample size agreed in advance (proposed: statistically justified, not fewer than 30 readings across locations and parts); record all parameters of Section 6.
3. **Trial run:** one parameter changed at a time (classical one-factor-at-a-time trials), or a small designed experiment if more than two significant factors remain.
4. **Confirmation run:** repeat baseline sampling under the revised parameters.
5. **Acceptance criteria:** pre-agreed, e.g. all location means within specification and location-to-location spread reduced versus baseline. Criteria must be defined before the runs: [ACTUAL COMPANY DATA REQUIRED – specification and acceptance criteria].
6. **Control plan:** parameters added to routine monitoring; measurement locations fixed; audit frequency defined.

---

## 10. Before-and-After Comparison Template

To be populated only with genuine baseline and post-implementation records. **No improvement percentages may be calculated without this data.**

| Metric | Before (baseline) | After (post-action) | Change | Data source |
|---|---|---|---|---|
| Mean coating thickness (all locations) | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | Inspection records |
| Thickness spread (max–min across locations) | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | Inspection records |
| Proportion of readings out of specification | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | QC records |
| Rejection / rework quantity | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | Production records |
| Gauge R&R result | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | MSA study |

---

## 11. Contribution Statement and Evidence Gaps

**My contribution (individual):** participation in remote video-call technical discussions; preparation of the problem-structuring documents in this report (investigation framework, fishbone candidate-cause analysis, measurement template design, CAPA structure, validation plan logic); recommendations on measurement location definition and stratification of data. Prepared from the UK; not an employee of VES Groups.

**Collaboration with company personnel:** process knowledge, process parameter values, historical measurements, implementation of any corrective actions, and all verification runs are the responsibility of, and were performed (where performed) by, VES Groups personnel: [REQUIRES CONFIRMATION FROM VES GROUPS – to be detailed in the project contribution confirmation].

**Remaining evidence gaps:**
- Historical thickness data, specification and rejection records: [ACTUAL COMPANY DATA REQUIRED].
- Confirmation of which recommended actions were actually implemented, by whom, and when: [REQUIRES CONFIRMATION FROM VES GROUPS].
- Any post-implementation measurement data demonstrating a change: [ACTUAL COMPANY DATA REQUIRED].
- Independent verification of the process flow in Figure 1.1: [REQUIRES CONFIRMATION FROM VES GROUPS].