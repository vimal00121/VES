---
name: "ves-report-project2-fixture"
title: "Project 2 Technical Report – Pneumatic Jack and Guide Pin Fixture for Drilling Accuracy"
type: "text/markdown"
---

# Project 2 Technical Report
## Pneumatic Jack and Guide Pin Fixture for Drilling Accuracy

**Remote Industrial Engineering Collaboration – 2026**
**Virrudheeswara Engineering Services (VES Groups), Tamil Nadu, India**

Document status: DRAFT FOR COMPANY VERIFICATION – [REQUIRES CONFIRMATION FROM VES GROUPS]
Prepared by: Vimal Shingala, MSc Automotive Engineering (Distinction), AMIMechE, Six Sigma Green Belt
Report reference: VES-P2-2026-01 (proposed) | Revision: A1 (draft)

---

## Contents

1. Original problem description
2. Existing process and possible failure mechanism
3. Fixture design concept
4. Pneumatic clamping principle
5. Guide pin positioning principle
6. Engineering design considerations
7. Risk assessment and safety considerations
8. Implementation methodology
9. Repeatability and positional accuracy validation plan
10. Before-and-after comparison template
11. Contribution statement and evidence gaps

---

## 1. Original Problem Description

The company reported that component movement during drilling could cause drill-position offset and inaccurate hole positioning. Component movement during drilling is a well-understood machining failure mode: cutting torque and axial thrust react on the workpiece, and if the workpiece is not fully constrained (located and clamped), it can translate, rotate or lift, producing hole-position error, poor perpendicularity, tool breakage risk and operator safety risk.

**Problem statement (draft, to be confirmed):**

> During drilling of [COMPONENT – ACTUAL COMPANY DATA REQUIRED], insufficient restraint of the component allowed movement under cutting forces, contributing to hole-position deviation [ACTUAL COMPANY DATA REQUIRED – measured deviation, frequency and rejection data].

## 2. Existing Process and Possible Failure Mechanism

**Figure 2.1 – Failure mechanism chain (illustrative engineering visual – generated for technical explanation; not a verified FMEA record).**

```mermaid
flowchart LR
  A["Cutting forces:
  torque + axial thrust"] --> B["Component not fully
  constrained (before fixture)"]
  B --> C{"Movement occurs?
  translation / rotation / lift"}
  C -- "Yes" --> D["Drill enters off-position"]
  D --> E["Hole position / perpendicularity
  deviation [ACTUAL COMPANY DATA REQUIRED]"]
  E --> F["Rejection / rework
  [ACTUAL COMPANY DATA REQUIRED]"]
  C -- "No" --> G["Hole within tolerance"]
```

Possible contributing factors, proposed for structured evaluation (not confirmed causes): absence or inadequacy of dedicated clamping; reliance on hand holding or manual restraint; undefined locating datums; drill-point geometry and feed rate producing high thrust; fixture wear; operator technique variation. Relative contribution at VES Groups is unknown: [REQUIRES CONFIRMATION FROM VES GROUPS].

## 3. Fixture Design Concept

The engineering solution discussed was to introduce a **pneumatic jack** to hold the component securely during drilling, with **guide pins** to improve component location and alignment, supported by a fixture structure. The four functional elements and their engineering roles are deliberately separated:

| Element | Primary function | Engineering role |
|---|---|---|
| Pneumatic jack (cylinder) | Controlled clamping force | Constrains the component against cutting forces; repeatable force application |
| Guide pins | Repeatable location and alignment | Define the component position relative to the fixture datums; eliminate set-up judgement |
| Fixture structure / base | Support and stability | Carries clamping and cutting loads to the machine table without deflection |
| Drill set-up | Maintain tool–component relationship | Jig/bush or setup control maintains drill position relative to the located component |

**Figure 2.2 – AI-GENERATED CONCEPTUAL ILLUSTRATION – NOT THE ORIGINAL VES GROUPS ENGINEERING DRAWING.**

```svg
<svg viewBox="0 0 760 460" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="760" height="460" fill="#ffffff"/>
  <text x="380" y="24" text-anchor="middle" font-family="Helvetica, Arial, sans-serif" font-size="14" font-weight="bold" fill="#1a1a1a">AI-GENERATED CONCEPTUAL ILLUSTRATION – NOT THE ORIGINAL VES GROUPS ENGINEERING DRAWING</text>
  <text x="380" y="44" text-anchor="middle" font-family="Helvetica, Arial, sans-serif" font-size="12" fill="#555">Pneumatic jack + guide pin drilling fixture – principle only, not to scale, not the installed fixture</text>

  <!-- machine table -->
  <rect x="60" y="380" width="640" height="26" fill="#d8d8d8" stroke="#666"/>
  <text x="70" y="422" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#333">Machine table</text>

  <!-- fixture base -->
  <rect x="120" y="330" width="520" height="50" fill="#9aa5b1" stroke="#333"/>
  <text x="132" y="322" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#0b5394" font-weight="bold">Fixture base / structure</text>

  <!-- component -->
  <rect x="260" y="240" width="240" height="90" fill="#cfe2f3" stroke="#1a1a1a" stroke-width="2"/>
  <text x="305" y="270" font-family="Helvetica, Arial, sans-serif" font-size="12" fill="#0b5394" font-weight="bold">Component</text>

  <!-- pneumatic cylinder -->
  <rect x="140" y="270" width="110" height="46" fill="#f6b26b" stroke="#333"/>
  <rect x="250" y="283" width="20" height="20" fill="#f6b26b" stroke="#333"/>
  <text x="142" y="264" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#b45f06" font-weight="bold">Pneumatic cylinder / jack</text>
  <text x="146" y="298" font-family="Helvetica, Arial, sans-serif" font-size="10" fill="#333">Pressurised air in</text>

  <!-- clamping force arrow -->
  <line x1="272" y1="293" x2="330" y2="293" stroke="#cc0000" stroke-width="3"/>
  <polygon points="330,287 344,293 330,299" fill="#cc0000"/>
  <text x="290" y="316" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#cc0000" font-weight="bold">Clamping force Fc</text>

  <!-- guide pins -->
  <rect x="236" y="300" width="14" height="40" fill="#6aa84f" stroke="#333"/>
  <rect x="510" y="300" width="14" height="40" fill="#6aa84f" stroke="#333"/>
  <text x="196" y="336" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#38761d" font-weight="bold">Guide pin (left)</text>
  <text x="470" y="336" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#38761d" font-weight="bold">Guide pin (right)</text>

  <!-- drill -->
  <rect x="372" y="70" width="16" height="120" fill="#999999" stroke="#333"/>
  <polygon points="372,190 388,190 380,225" fill="#555555"/>
  <rect x="360" y="52" width="40" height="22" fill="#777777" stroke="#333"/>
  <text x="330" y="46" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#333" font-weight="bold">Drill / tool position</text>
  <line x1="380" y1="240" x2="380" y2="215" stroke="#333" stroke-width="1" stroke-dasharray="4 3"/>

  <!-- rotation arrow -->
  <path d="M 410 120 A 14 14 0 1 1 410 140" fill="none" stroke="#333" stroke-width="1.5"/>
  <polygon points="410,140 404,132 416,132" fill="#333"/>
  <text x="422" y="134" font-family="Helvetica, Arial, sans-serif" font-size="10" fill="#333">Tool rotation</text>

  <!-- axial thrust arrow on component -->
  <line x1="380" y1="235" x2="380" y2="258" stroke="#cc0000" stroke-width="2"/>
  <polygon points="374,258 380,270 386,258" fill="#cc0000"/>
  <text x="392" y="252" font-family="Helvetica, Arial, sans-serif" font-size="10" fill="#cc0000">Axial thrust Ft</text>
</svg>
```

The illustration shows the principle only. It does not represent the geometry, materials, cylinder size, pin layout or drawing standards of the actual fixture: [REQUIRES CONFIRMATION FROM VES GROUPS].

## 4. Pneumatic Clamping Principle

A pneumatic jack provides clamping force from compressed air acting on a piston:

$$F_c = p \cdot A - F_{friction}$$

where $F_c$ is the available clamping force, $p$ the regulated air pressure, and $A$ the effective piston area. Key engineering properties relevant here:

- **Repeatable force:** for a set regulator pressure, clamping force is approximately constant, unlike manual clamping, which varies with operator effort. This reduces clamping-induced variation between components.
- **Fast, consistent engagement:** rapid clamp/unclamp supports cycle time and encourages consistent use by operators.
- **Force control and safety:** a pressure regulator, and where appropriate a pressure switch or check valve, bound the applied force. Clamping force must exceed the maximum cutting reaction with a defined margin, while not deforming the component: [ACTUAL COMPANY DATA REQUIRED – component material, section thickness, cutting parameters needed for the force calculation].
- **Fail-safe consideration:** on air loss, the clamp must not release while the drill is cutting. A non-return/check valve on the supply side, or a spring-return or self-locking arrangement, should be evaluated: [REQUIRES CONFIRMATION FROM VES GROUPS – to be agreed with the fixture designer].

Clamp point placement should react against a locator (not free span), apply force on supported material, and avoid clamping across thin sections that could distort the component and move the hole position.

## 5. Guide Pin Positioning Principle

Guide pins provide deterministic location. Correctly designed, they constrain the component's degrees of freedom relative to the fixture, following classical locating principles:

- A pin-and-hole (or diamond-pin) arrangement controls translational and rotational position so that each component presented to the drill occupies the same position, batch after batch.
- Location should use the component's design datums (the datum system specified on the drawing) so that hole position is measured from the same references used for inspection: [REQUIRES CONFIRMATION FROM VES GROUPS – datum scheme of the component].
- One cylindrical pin plus one diamond (relieved) pin prevents over-constraint while still controlling rotation.
- Guide pins also serve as visual and physical set-up aids: the operator cannot load the component in an ambiguous orientation.

**Figure 2.3 – Guide pin positioning and drill alignment principle (illustrative engineering visual – generated for technical explanation).**

```svg
<svg viewBox="0 0 720 300" xmlns="http://www.w3.org/2000/svg">
  <rect x="0" y="0" width="720" height="300" fill="#ffffff"/>
  <text x="360" y="22" text-anchor="middle" font-family="Helvetica, Arial, sans-serif" font-size="13" font-weight="bold" fill="#1a1a1a">AI-GENERATED CONCEPTUAL ILLUSTRATION – NOT THE ORIGINAL VES GROUPS ENGINEERING DRAWING</text>
  <!-- plate -->
  <rect x="110" y="70" width="300" height="160" fill="#cfe2f3" stroke="#1a1a1a" stroke-width="2"/>
  <text x="215" y="92" font-family="Helvetica, Arial, sans-serif" font-size="12" fill="#0b5394" font-weight="bold">Component (plan view)</text>
  <!-- holes -->
  <circle cx="180" cy="150" r="14" fill="#fff2cc" stroke="#333"/>
  <text x="152" y="126" font-family="Helvetica, Arial, sans-serif" font-size="10" fill="#333">Location hole 1</text>
  <circle cx="360" cy="150" r="14" fill="#fff2cc" stroke="#333"/>
  <text x="330" y="126" font-family="Helvetica, Arial, sans-serif" font-size="10" fill="#333">Location hole 2</text>
  <circle cx="270" cy="110" r="10" fill="#f4cccc" stroke="#333" stroke-dasharray="3 2"/>
  <text x="240" y="98" font-family="Helvetica, Arial, sans-serif" font-size="10" fill="#cc0000">Drilled hole (datum-derived position)</text>
  <!-- pins -->
  <circle cx="500" cy="150" r="14" fill="#6aa84f" stroke="#333"/>
  <circle cx="640" cy="150" r="14" fill="#6aa84f" stroke="#333"/>
  <rect x="596" y="144" width="18" height="12" fill="#6aa84f" stroke="#333"/>
  <text x="470" y="120" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#38761d" font-weight="bold">Cylindrical guide pin</text>
  <text x="590" y="190" font-family="Helvetica, Arial, sans-serif" font-size="11" fill="#38761d" font-weight="bold">Diamond pin</text>
  <text x="480" y="240" font-family="Helvetica, Arial, sans-serif" font-size="10" fill="#333">Pins engage the location holes to fix</text>
  <text x="480" y="256" font-family="Helvetica, Arial, sans-serif" font-size="10" fill="#333">X, Y position and rotation of the component.</text>
  <!-- alignment arrow -->
  <line x1="420" y1="150" x2="450" y2="150" stroke="#cc0000" stroke-width="2"/>
  <polygon points="450,146 462,150 450,154" fill="#cc0000"/>
</svg>
```

## 6. Engineering Design Considerations

Considerations raised during technical discussion, for the fixture designer to finalise: [REQUIRES CONFIRMATION FROM VES GROUPS].

1. **Clamping force sizing:** from cutting torque and thrust at the maximum intended feed; apply a safety factor (commonly ≥ 2 for dynamic cutting loads); confirm no component distortion.
2. **Locator scheme:** datums, pin diameters and wear allowance; pin hardness or replaceable bushings for wear life.
3. **Structure stiffness:** base and supports must carry clamp and cutting loads without visible deflection; resonance avoided.
4. **Ergonomics and cycle time:** single-action load/clamp/unclamp; part weight; operator reach; swarf clearance.
5. **Compressed air quality:** filtration/regulation/lubrication (FRL) unit; line pressure stability.
6. **Maintainability:** replaceable wear elements; documented periodic checks of pressure setting and pin condition.
7. **Standardisation:** fixture drawing, parts list and maintenance schedule so the design is repeatable if duplicated.

## 7. Risk Assessment and Safety Considerations

| # | Hazard | Potential harm | Proposed control | Status |
|---|---|---|---|---|
| 1 | Clamp release on air failure while tool rotating | Part ejection, tool breakage, injury | Check valve / self-locking design; interlock drill with clamp-pressure switch | Proposed – [REQUIRES CONFIRMATION FROM VES GROUPS] |
| 2 | Insufficient clamping force | Component movement (original failure mode) | Force calculation with safety factor; regulator locked at set pressure | Proposed |
| 3 | Excessive clamping force | Component distortion, hole-position error | Force sizing vs component stiffness; contact pads | Proposed |
| 4 | Entrapment / crush point at clamp | Hand injury | Guarding, two-hand or anti-tie-down consideration per local risk assessment | Proposed |
| 5 | Compressed air line failure | Whipping hose | FRL unit, secured lines, hose condition checks | Proposed |
| 6 | Swarf and coolant at fixture | Slips, cleaning hazards | Swarf clearance features, cleaning in standard work | Proposed |

A formal machine-level risk assessment by the company is required before operation: [REQUIRES CONFIRMATION FROM VES GROUPS].

## 8. Implementation Methodology

Proposed sequence (recommended analysis framework; actual implementation history is a company matter):

1. Confirm component geometry, cutting parameters and measured position deviations (baseline).
2. Size clamping force; select cylinder and pin scheme; agree datum scheme.
3. Produce fixture drawing and parts list; fabricate.
4. Prove-out: trial components, check clamp force, check hole position on first articles.
5. Standard work: operating instruction, pressure setting, maintenance and calibration schedule.
6. Training and supervision of operators.
7. Validation per Section 9.

Implementation steps actually completed, by whom and when: [REQUIRES CONFIRMATION FROM VES GROUPS].

## 9. Repeatability and Positional Accuracy Validation Plan

Proposed validation (not claimed as completed):

- **Baseline:** measure hole-position deviation on a defined sample of components produced *without* the fixture, using the agreed measurement method (e.g. CMM or calibrated gauges): [ACTUAL COMPANY DATA REQUIRED].
- **Post-implementation:** measure the same characteristics on components produced *with* the fixture, same method, same features.
- **Repeatability study:** same operator clamps and unclamps repeatedly; variation in hole position across re-clamps indicates location repeatability. Optionally extend to multiple operators (reproducibility).
- **Acceptance criteria:** defined before testing, from drawing tolerance and capability targets (e.g. position deviation capability vs tolerance): [ACTUAL COMPANY DATA REQUIRED – drawing tolerance].
- **Results table:** see the comparison template below; populated only with genuine records.

## 10. Before-and-After Comparison Template

| Metric | Before fixture | After fixture | Change | Data source |
|---|---|---|---|---|
| Hole-position requirement (from drawing) | [ACTUAL COMPANY DATA REQUIRED] | (same) | – | Drawing |
| Mean hole-position deviation | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | Inspection records |
| Number of inspected components | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | – | Inspection records |
| Rejection quantity | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | QC records |
| Rework quantity | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | Production records |
| Set-up time per component | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | Time study |
| Repeatability observation (spread over re-clamps) | [ACTUAL COMPANY DATA REQUIRED] | [ACTUAL COMPANY DATA REQUIRED] | Not calculated | Re-clamp study |

**No improvement claims are made in this report.** Percentages may only be computed from the completed table.

## 11. Contribution Statement and Evidence Gaps

**My contribution (individual):** participation in remote technical discussions identifying the failure mechanism; preparation of the failure-mode chain, the functional breakdown of the fixture concept (clamping / location / support / tool relationship), the pneumatic force and fail-safe considerations, the risk-assessment structure and the validation methodology. The conceptual diagrams in this report are original explanatory illustrations prepared by me and are labelled as such.

**Collaboration with company personnel:** fixture design detailing, fabrication, installation, operation and all measurements were performed by VES Groups personnel: [REQUIRES CONFIRMATION FROM VES GROUPS].

**Remaining evidence gaps:**
- Baseline and post-implementation deviation, rejection, rework and time data: [ACTUAL COMPANY DATA REQUIRED].
- Fixture drawing or photographs released by the company for the record: [REQUIRES CONFIRMATION FROM VES GROUPS].
- Confirmation of implementation dates and responsible personnel: [REQUIRES CONFIRMATION FROM VES GROUPS].
- Completed risk assessment and validation results: [ACTUAL COMPANY DATA REQUIRED].