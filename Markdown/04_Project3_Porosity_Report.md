---
name: "ves-report-project3-porosity"
title: "Project 3 Technical Report – Cast-Iron Casting Porosity Investigation (VR Foundries, Dies 11–14)"
type: "text/markdown"
---

# Project 3 Technical Report
## Cast-Iron Casting Porosity Investigation – VR Foundries (Dies 11–14)

**Remote Industrial Engineering Collaboration – 2026**
**Virrudheeswara Engineering Services (VES Groups), Tamil Nadu, India**
**Casting supplier: VR Foundries, Coimbatore, Tamil Nadu**

Document status: DRAFT FOR COMPANY VERIFICATION – [REQUIRES CONFIRMATION FROM VES GROUPS]
Prepared by: Vimal Shingala, MSc Automotive Engineering (Distinction), AMIMechE, Six Sigma Green Belt
Report reference: VES-P3-2026-01 (proposed) | Revision: A1 (draft)

---

## Contents

1. Supplier quality problem statement
2. Die-wise defect investigation
3. Defect classification
4. Fishbone analysis
5. 5-Why investigation template
6. Supplier corrective-action framework
7. Die-wise inspection and traceability matrix
8. 8D problem-solving report template
9. Corrective-action verification plan
10. Supplier process-control recommendations
11. Contribution statement and evidence gaps

---

## 1. Supplier Quality Problem Statement

Porosity defects were identified in cast-iron components supplied by VR Foundries, Coimbatore. The problem was reported to VES Groups, and the dies reported as most affected were Die 11, Die 12, Die 13 and Die 14. Each die is investigated independently because die-specific mould condition, venting and geometry can produce die-specific defect signatures.

**Problem statement (draft, to be confirmed):**

> Cast-iron components supplied by VR Foundries exhibited porosity at [LOCATION – ACTUAL COMPANY DATA REQUIRED] at a rate of [ACTUAL COMPANY DATA REQUIRED] across Dies 11, 12, 13 and 14 between [DATE RANGE – ACTUAL COMPANY DATA REQUIRED], affecting [CUSTOMER / ASSEMBLY IMPACT – ACTUAL COMPANY DATA REQUIRED].

**Evidence available / not available**

| Item | Status |
|---|---|
| Porosity problem reported by company | Company-reported observation – [REQUIRES CONFIRMATION FROM VES GROUPS] |
| Identification of affected dies (11–14) | Company-reported – [REQUIRES CONFIRMATION FROM VES GROUPS] |
| Defect quantities / percentages per die | [ACTUAL COMPANY DATA REQUIRED] |
| Defect photographs / sectioning records | [ACTUAL COMPANY DATA REQUIRED] |
| Supplier process data (pouring temperature, etc.) | [ACTUAL COMPANY DATA REQUIRED] |
| Supplier root-cause analysis | [ACTUAL COMPANY DATA REQUIRED] |

## 2. Die-Wise Defect Investigation

Technical background used in the discussion: porosity in cast iron arises mainly from **gas entrapment** (dissolved gases, moisture reacting to form gas, air aspiration) and from **shrinkage porosity** (inadequate feeding during solidification), plus **mould-related causes** (low permeability, excess moisture, poor venting). The factors listed below were evaluated *as candidate causes for structured investigation*, not as assumed root causes:

- Gas entrapment; mould permeability; mould moisture content; pouring temperature; pouring rate; venting; feeding and solidification; casting geometry; die condition and maintenance; process repeatability.

**Figure 3.1 – Casting defect investigation flowchart (illustrative engineering visual – generated for technical explanation; not an original company procedure).**

```mermaid
flowchart TD
  A["Porosity reported on
  supplied castings"] --> B["Confirm defect type:
  gas vs shrinkage vs mixed"]
  B --> C["Sort by die:
  11 / 12 / 13 / 14"]
  C --> D1["Die 11 data"]
  C --> D2["Die 12 data"]
  C --> D3["Die 13 data"]
  C --> D4["Die 14 data"]
  D1 --> E["Per-die Pareto:
  defect type, location, batch"]
  D2 --> E
  D3 --> E
  D4 --> E
  E --> F{"Common to all dies
  or die-specific?"}
  F -- "Common" --> G["Investigate shared inputs:
  melt, pouring practice, metal quality"]
  F -- "Die-specific" --> H["Investigate that die:
  vents, condition, geometry,
  maintenance history"]
  G --> I["Root cause confirmed
  by evidence + trial"]
  H --> I
  I --> J["Corrective action
  and verification"]
```

**Die-wise investigation table (structure – all entries require company evidence):**

| Die number | Total components inspected | Porosity defects | Defect % | Defect location | Root cause confirmed by supplier | Corrective action | Verification status |
|---|---|---|---|---|---|---|---|
| Die 11 | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] |
| Die 12 | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] |
| Die 13 | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] |
| Die 14 | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] |

**Interpretation logic proposed** (recommended analysis framework): if one die shows a clearly higher rate, attention goes to that die's vents, condition, maintenance and geometry; if all four dies behave alike, shared inputs (melt quality, moisture, pouring temperature practice) dominate. No such pattern is claimed without data.

## 3. Defect Classification

Proposed classification scheme for consistent reporting (recommended analysis framework):

| Code | Defect class | Typical appearance | Main physical mechanism |
|---|---|---|---|
| P-G | Gas porosity | Round/oval smooth-walled voids, often near surface or uniformly distributed | Gas evolved or entrapped during solidification |
| P-S | Shrinkage porosity | Irregular, angular internal voids, often at hot spots / junctions | Inadequate feeding of solidification shrinkage |
| P-B | Blowhole | Larger voids just under the casting skin | Moisture/organic matter in mould reacting |
| P-I | Inclusion-associated void | Voids associated with slag/sand inclusions | Entrained non-metallics obstructing feeding |
| P-U | Unclassified | – | Requires sectioning / metallurgical assessment |

Each rejected casting should be coded, photographed, and mapped to its die, batch and cavity position: [ACTUAL COMPANY DATA REQUIRED].

**Figure 3.2 – Porosity defect illustration (illustrative engineering visual – generated for technical explanation; not a photograph of the actual VES Groups / VR Foundries castings).**

```svg
<svg viewBox="0 0 700 320" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="700" height="320" fill="#ffffff"/>
  <text x="350" y="22" text-anchor="middle" font-family="Helvetica, Arial, sans-serif" font-size="13" font-weight="bold" fill="#1a1a1a">Illustrative engineering visual – generated for technical explanation.</text>
  <text x="350" y="40" text-anchor="middle" font-family="Helvetica, Arial, sans-serif" font-size="12" fill="#555">Not an original company photograph, drawing, or historical project record.</text>
  <!-- cross-sectioned casting -->
  <rect x="80" y="80" width="240" height="170" rx="18" fill="#b7b7b7" stroke="#333" stroke-width="2"/>
  <text x="200" y="70" text-anchor="middle" font-family="Helvetica, Arial, sans-serif" font-size="12" fill="#333">Cross-section of casting (schematic)</text>
  <!-- gas porosity -->
  <circle cx="140" cy="120" r="7" fill="#7f7f7f" stroke="#222"/>
  <circle cx="170" cy="150" r="5" fill="#7f7f7f" stroke="#222"/>
  <circle cx="130" cy="180" r="6" fill="#7f7f7f" stroke="#222"/>
  <line x1="120" y1="105" x2="100" y2="60" stroke="#cc0000" stroke-width="1.5"/>
  <text x="40" y="52" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#cc0000">Gas porosity</text>
  <text x="40" y="66" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#cc0000">(round, smooth)</text>
  <!-- shrinkage -->
  <path d="M 250 200 L 275 185 L 295 205 L 272 220 Z" fill="#5f5f5f" stroke="#222"/>
  <path d="M 270 130 L 292 120 L 300 142 L 282 150 Z" fill="#5f5f5f" stroke="#222"/>
  <line x1="285" y1="200" x2="330" y2="250" stroke="#7a3c00" stroke-width="1.5"/>
  <text x="335" y="266" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#7a3c00">Shrinkage porosity</text>
  <text x="335" y="280" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#7a3c00">(irregular, internal)</text>
  <!-- factors box -->
  <rect x="420" y="80" width="240" height="170" fill="#f5f6f8" stroke="#8a8f98"/>
  <g font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#333">
    <text x="432" y="102" font-weight="bold">Candidate factors to evaluate</text>
    <text x="432" y="124">• Gas entrapment / melt gas content</text>
    <text x="432" y="142">• Mould permeability and venting</text>
    <text x="432" y="160">• Mould moisture content</text>
    <text x="432" y="178">• Pouring temperature and rate</text>
    <text x="432" y="196">• Feeding / solidification path</text>
    <text x="432" y="214">• Casting geometry and hot spots</text>
    <text x="432" y="232">• Die condition and maintenance</text>
    <text x="432" y="250" fill="#cc0000">None confirmed as root cause here.</text>
  </g>
</svg>
```

## 4. Fishbone Analysis

**Figure 3.3 – Fishbone diagram: potential causes of casting porosity, Dies 11–14 (applied analysis, prepared jointly with company personnel; illustrative rendering – not an original company record).**

```mermaid
flowchart LR
  E["Porosity in cast-iron castings
  (Dies 11-14)"]
  M1["Material / Melt"]
  M2["Machine / Mould"]
  M3["Method"]
  M4["Man"]
  M5["Measurement"]
  C1["Melt gas content /
  inoculation practice"] --> M1
  C2["Charge material condition"] --> M1
  C3["Mould permeability"] --> M2
  C4["Mould moisture content"] --> M2
  C5["Die condition, vent
  blockage, maintenance"] --> M2
  C6["Pouring temperature"] --> M3
  C7["Pouring rate / turbulence
  / air aspiration"] --> M3
  C8["Feeding / riser design
  vs casting geometry"] --> M3
  C9["Mould handling and
  storage (moisture pick-up)"] --> M4
  C10["Adherence to pouring
  standard work"] --> M4
  C11["Defect classification
  consistency"] --> M5
  C12["Inspection method and
  sample coverage per die"] --> M5
  M1 --> E
  M2 --> E
  M3 --> E
  M4 --> E
  M5 --> E
```

## 5. 5-Why Investigation Template

One template per die, completed with supplier records and personnel. Template shown for Die 11; duplicate for Dies 12, 13, 14.

| Field | Entry |
|---|---|
| Die number | 11 |
| Defect classification code (P-G / P-S / etc.) | [ACTUAL COMPANY DATA REQUIRED] |
| Defect location on casting | [ACTUAL COMPANY DATA REQUIRED] |
| Why 1 – Why is porosity present in this die's castings? | [ACTUAL COMPANY DATA REQUIRED] |
| Why 2 – Why did that condition arise? | [ACTUAL COMPANY DATA REQUIRED] |
| Why 3 – Why was it not prevented by process design? | [ACTUAL COMPANY DATA REQUIRED] |
| Why 4 – Why was it not detected before supply? | [ACTUAL COMPANY DATA REQUIRED] |
| Why 5 – Why did the supplier system allow it? | [ACTUAL COMPANY DATA REQUIRED] |
| Root cause (system-level) | [ACTUAL COMPANY DATA REQUIRED] |
| Corrective action / owner / date | [ACTUAL COMPANY DATA REQUIRED] |
| Verification evidence reference | [ACTUAL COMPANY DATA REQUIRED] |

## 6. Supplier Corrective-Action Framework

| Step | Action | Owner (proposed) | Evidence to close | Status |
|---|---|---|---|---|
| S1 | Containment: 100% inspection of supplier stock / on-hand inventory | VES / VR Foundries – [REQUIRES CONFIRMATION FROM VES GROUPS] | Containment report | [REQUIRES CONFIRMATION FROM VES GROUPS] |
| S2 | Die-wise data capture and Pareto analysis | Joint | Data tables, Pareto charts | Proposed |
| S3 | Defect classification and sectioning of representative rejects | VR Foundries | Metallurgical assessment | Proposed |
| S4 | Die-specific investigation (vents, condition, maintenance history) | VR Foundries | Die audit records | Proposed |
| S5 | Supplier root-cause submission (8D per Section 8) | VR Foundries | Approved 8D report | Proposed |
| S6 | Corrective-action implementation at supplier | VR Foundries | Implementation records | Proposed |
| S7 | Verification runs and monitoring over agreed period | Joint | Verified defect data | Proposed |
| S8 | Reinstatement to normal inspection with defined control plan | VES | Updated control plan | Proposed |

## 7. Die-Wise Inspection and Traceability Matrix

Proposed structure enabling every rejection to be traced to die, batch and cavity:

| Trace field | Example entry format | Actual record |
|---|---|---|
| Casting ID / batch number | [format per supplier] | [ACTUAL COMPANY DATA REQUIRED] |
| Die number | 11 / 12 / 13 / 14 | [ACTUAL COMPANY DATA REQUIRED] |
| Cavity / mould position | [format per supplier] | [ACTUAL COMPANY DATA REQUIRED] |
| Pour date / shift | [format per supplier] | [ACTUAL COMPANY DATA REQUIRED] |
| Pouring temperature (recorded) | [°C] | [ACTUAL COMPANY DATA REQUIRED] |
| Defect classification code | P-G / P-S / P-B / P-I / P-U | [ACTUAL COMPANY DATA REQUIRED] |
| Defect location (sketch ref) | [location ID] | [ACTUAL COMPANY DATA REQUIRED] |
| Disposition (scrap / rework / concession) | [per company rule] | [ACTUAL COMPANY DATA REQUIRED] |

## 8. 8D Problem-Solving Report Template

Editable 8D skeleton issued to the supplier (recommended analysis framework; completion is a supplier obligation):

| 8D step | Content required | Actual entry |
|---|---|---|
| D0 | Plan / emergency response | [ACTUAL COMPANY DATA REQUIRED] |
| D1 | Team (names, roles, both organisations) | [ACTUAL COMPANY DATA REQUIRED] |
| D2 | Problem description (is / is not, die-wise data) | [ACTUAL COMPANY DATA REQUIRED] |
| D3 | Interim containment action and effectiveness | [ACTUAL COMPANY DATA REQUIRED] |
| D4 | Root cause (occurrence + escape) with evidence | [ACTUAL COMPANY DATA REQUIRED] |
| D5 | Permanent corrective actions selected | [ACTUAL COMPANY DATA REQUIRED] |
| D6 | Implementation and validation results | [ACTUAL COMPANY DATA REQUIRED] |
| D7 | Preventive actions (system, PFMEA/control plan updates) | [ACTUAL COMPANY DATA REQUIRED] |
| D8 | Team recognition and closure | [ACTUAL COMPANY DATA REQUIRED] |

## 9. Corrective-Action Verification Plan

Proposed verification logic (not claimed as completed): define minimum verification volume and period with the supplier; confirm defect rate per die against the pre-agreed acceptance level; repeat defect classification consistently; confirm process parameters (temperature, moisture, vents) are being recorded and stay within the revised limits; audit die maintenance records; only after sustained evidence, return to normal inspection frequency. All criteria and results: [ACTUAL COMPANY DATA REQUIRED].

## 10. Supplier Process-Control Recommendations

Recommendations proposed for supplier discussion (recommended analysis framework; adoption is a company/supplier decision):

1. Record pouring temperature per pour and react to a defined window.
2. Control and record mould moisture and permeability on a defined frequency.
3. Implement a die maintenance and vent-cleaning schedule per die, with records.
4. Standardise pouring rate / practice to reduce turbulence and air aspiration.
5. Include porosity-specific failure modes in the supplier PFMEA and control plan.
6. Provide die-wise defect data monthly so trends are visible per die.
7. Apply gating/feeding review for dies showing shrinkage-type signatures.

## 11. Contribution Statement and Evidence Gaps

**My contribution (individual):** participation in remote technical discussions; structuring of the die-wise investigation approach; preparation of the defect classification scheme, fishbone candidate-cause analysis, 8D template, traceability matrix structure and supplier process-control recommendations. Diagrams herein are original explanatory illustrations prepared by me.

**Collaboration with company personnel:** supplier relationship management, all foundry data, defect records, supplier corrective actions and verification runs are the responsibility of VES Groups and VR Foundries personnel: [REQUIRES CONFIRMATION FROM VES GROUPS].

**Remaining evidence gaps:**
- Die-wise defect quantities, percentages and locations: [ACTUAL COMPANY DATA REQUIRED].
- Supplier 8D and confirmed root causes: [ACTUAL COMPANY DATA REQUIRED].
- Confirmation of which recommendations were adopted and verified: [REQUIRES CONFIRMATION FROM VES GROUPS].
- Any verified reduction in porosity: [ACTUAL COMPANY DATA REQUIRED].