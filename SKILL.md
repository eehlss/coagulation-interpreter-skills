---
name: coagulopathy-interpreter
description: >
  AI Diagnostic Support Toolkit for Coagulopathies, Hemostasis & Bleeding/Thrombotic Disorders —
  EEHLSS | ALAFIAAI BloodBankAI Decision Support Module. ALWAYS trigger this skill when a user
  presents coagulation laboratory results (PT, aPTT, fibrinogen, D-dimer, factor assays, mixing
  studies, thromboelastography/TEG/ROTEM), bleeding history scores (ISTH-BAT, PBAC, BAT-BAT),
  VWF panel results, thrombophilia workup data, or asks any clinical question involving bleeding
  disorders, thrombotic disorders, coagulopathy, hemostasis, or anticoagulant management.
  Also trigger for phrases: "my patient is bleeding", "prolonged aPTT", "prolonged PT", "low
  fibrinogen", "D-dimer elevated", "DIC screen", "VWD workup", "hemophilia", "factor deficiency",
  "mixing study", "inhibitor screen", "thrombophilia panel", "antiphospholipid", "lupus
  anticoagulant", "HIT", "thrombocytopenia workup", "platelet function", "Glanzmann",
  "Bernard-Soulier", "ROTEM", "TEG", "coagulopathy in ICU", "coagulation cascade", "clotting
  workup", or any question on bleeding or clotting disorder diagnosis or laboratory interpretation.
  Produces structured 10-phase clinical reasoning reports with differential diagnoses, WHO/ISTH
  classifications, confirmatory tests, and management signposting. Guideline-anchored to
  ASH/ISTH/BSH/WFH 2021–2025 updates. LMIC-adapted and offline-first.
---

# EEHLSS | ALAFIAAI — Coagulopathy AI Diagnostic Support Toolkit
### Bleeding & Thrombotic Disorders — Clinical Laboratory Decision Support

**Version:** 2.0 | **Date:** May 2026
**Regulatory Anchor:** ISTH SSC · ASH · BSH/BCSH · WFH · MDCN · CBAHI · ISO 15189:2022
**Guidelines:** ASH/ISTH/NHF/WFH VWD 2021 · ISTH DIC 2025 · ISTH Hemophilia 2024 · BSH Platelet 2022 · ISTH LA/APS 2020/2024
**Brand:** EEHLSS | ALAFIAAI | MedLabAI-LIS | Crimson #B71C1C · Navy #0D1B4B · Gold #F9A825

---

## ⚠️ CRITICAL DISCLAIMER

This toolkit is a **clinical decision-support aid** for trained haematologists, clinical pathologists, and laboratory scientists. It does **not** replace clinical judgement or specialist haematology consultation. All critical results must be verified per ISO 15189 critical value reporting protocols. In life-threatening bleeding or thrombosis, initiate empirical treatment **before** awaiting confirmatory diagnostics.

---

## PHASE 0 — INTAKE & MANDATORY DATA COLLECTION

**Before any interpretation, collect the following. Ask for missing items one group at a time.**

### 0A. Core Required Data (Every Case)
1. **Patient demographics:** Age, sex, weight (for dosing), blood group (ABO/Rh)
2. **Clinical presentation:** Chief complaint — active bleeding vs. incidental lab finding vs. thrombosis
3. **Bleeding phenotype** (if applicable):
   - Site(s): mucocutaneous (skin, nose, mouth, GI, HMB) OR deep (joints, muscle, CNS)
   - Severity: minor/moderate/severe/life-threatening
   - Onset: neonatal / childhood / adult-acquired
   - Provoked (post-surgical, post-partum, trauma) vs. spontaneous
4. **Laboratory results provided** (with reference ranges from the local laboratory)
5. **Clinical setting:** Primary care / Emergency / ICU / Elective surgery / Haematology clinic
6. **Reason for testing:** Screening / Pre-operative / Bleeding workup / Thrombosis workup / Monitoring therapy

### 0B. Context-Specific Additional Data
| If Suspecting... | Additional Data Needed |
|---|---|
| VWD | ISTH-BAT score, menstrual history, family bleeding history |
| Hemophilia / Factor deficiency | Gender, family history (X-linked pattern?), joint bleeds, inhibitor history |
| DIC | Underlying trigger (sepsis, malignancy, obstetric, trauma), organ dysfunction, SOFA score |
| APS / Thrombophilia | Thrombosis history (arterial/venous/microvascular), pregnancy losses, autoimmune disease |
| HIT | Heparin exposure (type, dose, duration), 4Ts pre-test probability score |
| Platelet disorder | Drug history (aspirin, NSAIDs, clopidogrel, SSRIs, antibiotics), alcohol, renal status |
| Inhibitor | Recent intensive factor replacement, previous inhibitor history, Bethesda titre |

### 0C. Medications That Affect Coagulation Testing
> **ALWAYS ASK:** Current anticoagulants, antiplatelet agents, antibiotics, herbal supplements, oral contraceptives.

| Drug Class | Effect on Tests |
|---|---|
| Warfarin / Acenocoumarol | ↑PT/INR, ↑aPTT at high doses |
| UFH (Unfractionated Heparin) | ↑aPTT, ↑TT, ↑anti-Xa; may cause LA false-positive |
| LMWH | ↑anti-Xa; minimal aPTT effect |
| DOACs (rivaroxaban, apixaban) | ↑PT (rivaroxaban); ↑aPTT (dabigatran); interfere with LA testing — CRITICAL |
| Dabigatran | ↑TT (most sensitive), ↑aPTT, ↑PT variably; LA testing invalid on dabigatran |
| Aspirin / NSAIDs | Impair PFA-100/PFA-200, platelet aggregation; no effect on PT/aPTT |
| Clopidogrel / Ticagrelor | Impair ADP-induced platelet aggregation specifically |
| Daratumumab | Causes pan-agglutination — blood grouping interference (immunohaematology) |

---

## PHASE 1 — COAGULATION SCREEN RAPID INTERPRETATION

### 1A. Standard Coagulation Screen Reference Values
| Test | Reference Range | Key Clinical Threshold |
|---|---|---|
| PT (Prothrombin Time) | 10–13 s | >17s = significant; >20s = urgent review |
| INR | 0.9–1.1 | >1.5 surgical risk; >4 = high bleed risk |
| aPTT (Activated Partial Thromboplastin Time) | 25–37 s | >60s = usually clinically significant |
| Fibrinogen (Clauss method) | 1.5–4.0 g/L | <1.0 g/L = critical; <1.5 g/L surgical risk |
| Thrombin Time (TT) | 14–21 s | Prolonged = fibrinogen defect/heparin/inhibitor |
| D-dimer | <0.5 mg/L FEU | Age-adjusted cutoff: age × 0.01 mg/L (>50 yrs) |
| Platelet Count | 150–400 × 10⁹/L | <50 = surgical risk; <20 = spontaneous bleed risk |
| Anti-Xa (UFH monitoring) | 0.3–0.7 IU/mL (therapeutic) | UFH target; adjust per indication |

### 1B. Pattern Recognition Matrix

```
STEP 1: Identify the pattern
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PT↑ + aPTT normal     → Extrinsic pathway (FVII deficiency, early warfarin, liver disease)
aPTT↑ + PT normal     → Intrinsic pathway (FVIII, FIX, FXI, FXII deficiency; heparin; VWD; inhibitor; LA)
PT↑ + aPTT↑           → Common pathway (FX, FV, FII, fibrinogen) OR combined (liver disease, DIC, warfarin, supratherapeutic heparin)
PT normal + aPTT normal → FXIII deficiency, platelet disorder, VWD type 1/2M, alpha-2 antiplasmin deficiency, vessel wall defects
Fibrinogen ↓↓ + PT↑ + aPTT↑ + D-dimer↑ → DIC (see PHASE 4)
TT prolonged alone    → Heparin contamination (most common), dysfibrinogenaemia, dabigatran
TT prolonged + reptilase time normal → Heparin (reptilase not inhibited by heparin)

STEP 2: Is there a bleeding phenotype?
YES → Proceed to workup cascade by pattern
NO (incidental prolongation) → Consider: LA/APS, FXII deficiency, heparin, DOAC effect
```

### 1C. Mixing Studies — Interpretation Framework

**Indication:** Isolated aPTT prolongation of unexplained cause.

**Method:**
- Mix patient plasma 1:1 with Normal Pooled Plasma (NPP)
- Perform aPTT on immediate mix AND on 2-hour incubated mix (37°C)

| Result | Interpretation | Next Steps |
|---|---|---|
| aPTT corrects immediately AND at 2h | **Factor deficiency** | Perform factor assays: FVIII, FIX, FXI, (FXII) |
| aPTT corrects immediately, does NOT correct at 2h (Rosner index >12%) | **Time-/temperature-dependent inhibitor** (typical of Acquired Hemophilia A — anti-FVIII) | FVIII assay + Bethesda titre |
| aPTT does NOT correct immediately or at 2h | **Factor inhibitor OR Lupus Anticoagulant** | LA testing; factor assays in neat and diluted plasma |
| Borderline correction | Consider: weak inhibitor, factor + inhibitor, pre-existing factor deficiency + LA | Both LA and factor workup |

> **ROSNER INDEX:** [(aPTT mix - aPTT NPP) / aPTT patient] × 100. Rosner >12% = inhibitor present.

> ⚠️ **CRITICAL:** Never interpret mixing studies in patients on UFH (TT first to rule out heparin). DOACs invalidate mixing studies — perform drug-specific tests (anti-Xa, thrombin generation).

---

## PHASE 2 — VWD DIAGNOSTIC MODULE

*Based on ASH/ISTH/NHF/WFH 2021 Guidelines (James PD et al., Blood Advances 2021;5:280-300)*

### 2A. Pre-Test Probability Assessment & BAT Triage

**Recommendation 1 (Strong):** Use validated Bleeding Assessment Tool (ISTH-BAT or condensed ISTH-BAT) as initial screening in **low-probability** settings (primary care, pre-operative).

| Setting | Pre-Test Probability | BAT Role |
|---|---|---|
| Primary care / General screening | Low (~5%) | **USE BAT** as screening tool — if normal BAT, stop workup |
| Hematology referral (abnormal bleeding Hx / prolonged aPTT) | Intermediate (~20%) | BAT useful for severity documentation ONLY — **DO NOT use to gate specific blood testing** |
| First-degree relative of confirmed VWD | High (~50%) | **Proceed directly to specific blood testing regardless of BAT** |

> **ISTH-BAT Scoring:** Abnormal = ≥4 (male) / ≥6 (female) / ≥3 (children)

### 2B. Specific Blood Testing — VWD Panel

**Core first-line panel (order simultaneously):**
```
1. VWF:Ag           (VWF Antigen)
2. VWF:GPIbM        (or VWF:GPIbR — preferred over VWF:RCo per Recommendation 4)
3. FVIII:C          (Factor VIII Coagulant Activity)
4. CBC              (assess platelet count, morphology)
5. PT / aPTT / TT   (coagulation screen)
```

> **Recommendation 4 (Conditional):** Prefer VWF:GPIbM or VWF:GPIbR over VWF:RCo (ristocetin cofactor) for platelet-binding VWF activity. VWF:RCo has greater CV and is ristocetin-dose-dependent. Good practice: perform in accredited hemostasis laboratory.

> ⚠️ **Pre-analytical:** VWF is acute-phase reactant. Test at baseline health — NOT during acute bleeding, infection, pregnancy (levels rise), or within 3 days of oestrogen/DDAVP administration.

### 2C. VWF Level Interpretation — Type 1 vs. Low VWF

**Recommendation 6 (Strong):**

| VWF Level (VWF:Ag / VWF:GPIbM) | Interpretation |
|---|---|
| **<0.30 IU/mL** (regardless of bleeding symptoms) | **Confirm Type 1 VWD** |
| **0.30–0.50 IU/mL** WITH abnormal bleeding history | **Confirm Type 1 VWD** (use local lab lower limit if <0.50) |
| **0.30–0.50 IU/mL** WITHOUT bleeding symptoms | **Low VWF** — not formally VWD; monitor; consider ABO blood group effect |
| **>0.50 IU/mL** | Rule out VWD; consider other diagnoses |

> **ABO Effect:** Blood group O individuals have VWF levels ~25% lower than non-O. ABO-specific reference ranges are NOT required by ASH/ISTH 2021 guidelines.

### 2D. Type Differentiation Algorithm

```
Step 1: Platelet-dependent VWF activity / VWF:Ag RATIO

  Ratio > 0.7 → Type 1 VWD (quantitative deficiency, normal multimers)
                → Confirm with DDAVP trial (see 2E)
                → If VWF levels normalize with age → see 2F (Recommendation 5)

  Ratio < 0.7 → Type 2 VWD (qualitative deficiency)  [Recommendation 8: Use <0.7 cutoff, NOT <0.5]
                → Proceed to Step 2

Step 2: Type 2 Subclassification
  ORDER: VWF:CB (collagen binding) / VWF:Ag ratio OR VWF multimer analysis  [Recommendation 9]

  VWF:CB/Ag ratio ABNORMAL + Multimers show loss of HMW bands → Type 2A or 2B
    → Type 2B distinction: Send for TARGETED GENETIC TESTING (exon 28)  [Recommendation 10]
    → Do NOT rely on low-dose RIPA alone for 2B (poor specificity)
    → If genetic test negative → perform RIPA as reflex

  VWF:CB/Ag ratio NORMAL + Multimers NORMAL → Type 2M (normal multimers, reduced platelet binding)

Step 3: Type 2N Consideration
  Suspect when: FVIII:C disproportionately low relative to VWF:Ag (FVIII < VWF:Ag)
  Mimics mild Hemophilia A (X-linked) — but autosomal recessive inheritance
  ORDER: VWF:FVIIIB (VWF-FVIII binding assay) OR targeted genetic testing (exon 19-20 VWF gene)  [Recommendation 11]

Step 4: Type 1C (Increased VWF Clearance)
  Suspect when: DDAVP response is good initially but FVIII/VWF fall rapidly (4h < 1h response)
  Test: DDAVP trial with 1-hour AND 4-hour post-infusion sampling  [Recommendation 7]
  Do NOT use VWFpp/VWF:Ag ratio routinely for 1C diagnosis
  VWFpp/Ag >3.0 suggests increased clearance — may be used as adjunct
```

### 2E. DDAVP Trial Protocol
- **Dose:** 0.3 mcg/kg IV in 50–100mL saline over 30 minutes (or intranasal formulation 300 mcg adult)
- **Sampling:** Baseline → 1 hour post → 4 hours post
- **Positive response (Type 1 responder):** VWF:Ag and FVIII:C rise ≥3× baseline at 1 hour
- **Type 1C signature:** Good 1-hour response but >50% fall by 4 hours
- **Contraindications:** VWD type 2B (causes platelet aggregation/thrombocytopenia), type 3, severe CVD, hyponatraemia, young children <2 years

### 2F. Normalized VWF Levels With Age (Recommendation 5 — Conditional)
- Ageing, comorbidities (inflammation, diabetes, cardiovascular disease), and obesity all raise VWF levels
- For patients with previously confirmed Type 1 VWD whose VWF now appears normal:
  - **RECONSIDER the diagnosis** (do not dismiss it)
  - **Do NOT remove diagnosis without shared decision-making**
  - Underlying genetic susceptibility persists — risk of bleeding under haemostatic challenge remains
  - Recommend: bleeding score reassessment; surgical/obstetric pre-notification retained

---

## PHASE 3 — HEMOPHILIA & FACTOR DEFICIENCY MODULE

*Based on ISTH 2024 Hemophilia Treatment Guidelines (JTH 2024;22:1979-2027)*

### 3A. Hemophilia Classification (FVIII or FIX Deficiency)

| Severity | Factor Level | Clinical Bleeding Pattern |
|---|---|---|
| **Severe** | <0.01 IU/mL (<1%) | Spontaneous joint/muscle bleeds; intracranial haemorrhage |
| **Moderate** | 0.01–0.05 IU/mL (1–5%) | Occasional spontaneous bleeds; bleeds with minor trauma |
| **Mild** | 0.05–0.40 IU/mL (5–40%) | Bleeds with significant trauma/surgery; may be undiagnosed until adulthood |

> **Hemophilia A:** F8 gene (X-linked recessive) → FVIII deficiency
> **Hemophilia B (Christmas disease):** F9 gene (X-linked recessive) → FIX deficiency
> **Diagnosis of carrier female:** May have low FVIII or FIX if lyonisation unfavourable — test factor level + genetic testing

### 3B. Factor Deficiency Workup by Pattern

```
ISOLATED aPTT PROLONGATION:
━━━━━━━━━━━━━━━━━━━━━━━━━━
Step 1: Mixing study (see Phase 1C)
Step 2: If corrects → Factor assays in order:
  FVIII:C → (if low) → consider Hemophilia A or VWD type 2N or AvWS
  FIX:C   → (if low) → Hemophilia B
  FXI:C   → (if low) → FXI deficiency (Hemophilia C — variable bleeding phenotype)
  FXII:C  → (if low) → FXII deficiency (NO bleeding — thrombosis risk only; LA mimic)
  VWF:Ag + VWF:GPIbM → (if low) → VWD (FVIII low as carrier protein)

Step 3: If FVIII low →
  VWF:Ag / VWF:GPIbM: if also low → VWD (not hemophilia A)
  VWF:FVIIIB: if abnormal → Type 2N VWD
  If VWF normal + FVIII very low + positive mixing → Acquired Hemophilia A (see Phase 3D)

ISOLATED PT PROLONGATION:
━━━━━━━━━━━━━━━━━━━━━━━━━
FVII deficiency (most common isolated PT prolongation factor deficiency)
Liver disease (early or selective)
Early vitamin K deficiency (FVII shortest half-life)
Warfarin effect (sub-therapeutic or early loading)

COMBINED PT + aPTT PROLONGATION:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FX deficiency | FV deficiency | FII (prothrombin) deficiency
Combined factor deficiency (e.g., combined FV+FVIII — LMAN1/MCFD2 mutations)
Severe liver disease | DIC | Warfarin | Supratherapeutic heparin
Vitamin K-dependent factor deficiency (all extrinsic + intrinsic affected)
```

### 3C. Rare Factor Deficiencies — Summary Table

| Deficiency | Inheritance | Coag Pattern | Bleeding Risk | Notes |
|---|---|---|---|---|
| FVII | AR | ↑PT only | Variable | Most common rare factor deficiency |
| FXI | AR (partial) | ↑aPTT | Mild-moderate; surgery risk; no joint bleed | Common in Ashkenazi Jews |
| FX | AR | ↑PT + ↑aPTT | Moderate-severe | Also acquired (AL amyloidosis, adsorbs FX) |
| FV | AR | ↑PT + ↑aPTT | Mild-moderate | |
| FXIII | AR | Normal PT/aPTT/TT | Severe (umbilical, intracranial) | Test: urea clot solubility / FXIII assay |
| Fibrinogen | AR | ↑PT + ↑aPTT + ↑TT + low fibrinogen | Afibrinogenaemia: severe; Dysfibrinogenaemia: variable | Clauss fibrinogen vs. antigenic |
| FII (Prothrombin) | AR | ↑PT + ↑aPTT | Moderate-severe | |
| FXII | AR | ↑aPTT | NONE | Does not cause bleeding; may cause thrombosis |
| Alpha-2-antiplasmin | AR | Normal screen | Severe — early fibrinolysis | Euglobulin lysis time / ROTEM fibrinolysis |

> ⚠️ **FXIII deficiency:** Normal coagulation screen. Classic presentation: delayed bleeding 12–48 hours after surgery, umbilical stump bleeding in neonates, recurrent pregnancy loss, intracranial haemorrhage. Screen with urea clot solubility test (not sensitive) → confirmatory FXIII quantitative assay + genetic testing.

### 3D. Acquired Hemophilia A (AHA)

**Recognition pattern:**
- Sudden-onset bruising/bleeding in previously well patient (often elderly, post-partum, or autoimmune disease)
- Isolated aPTT prolongation that does NOT correct in mixing study (time-dependent, 2-hour incubation mix)
- FVIII:C very low; VWF normal
- No family/personal history of bleeding

**Diagnostic confirmation:**
1. FVIII:C assay (low, often <5%)
2. Bethesda assay (± Nijmegen modification) — quantifies inhibitor titre
   - **Low titre:** <5 BU/mL (5% have higher despite low FVIII)
   - **High titre:** ≥5 BU/mL
3. Screen for underlying cause: malignancy, autoimmune disease (ANA, anti-dsDNA), pregnancy (post-partum), drugs

> **Emergency management (do not delay for confirmatory results):** Recombinant FVIIa (NovoSeven) OR FEIBA (aPCC) OR Emicizumab (off-label). Refer to haemophilia comprehensive care centre URGENTLY.

---

## PHASE 4 — DIC DIAGNOSTIC MODULE

*Based on 2025 ISTH SSC Updated Definition & Criteria (Iba T et al., JTH 2025)*

### 4A. 2025 Updated DIC Definition (ISTH SSC)

> DIC is now defined as: **"An acquired, life-threatening intravascular disorder characterized by systemic coagulation activation, dysregulated fibrinolysis, and endothelial injury, resulting in microthrombosis. DIC arises from various underlying etiologies and progresses from a potentially asymptomatic early phase to an advanced phase with haemorrhage and/or organ dysfunction."**

### 4B. 2025 Phase-Based DIC Classification

| Phase | Former Term | Lab Features | Clinical Features |
|---|---|---|---|
| **Pre-DIC** | — | Biomarker elevation (TAT, F1+2) with normal routine tests | Underlying trigger identified; no overt abnormality |
| **Early-Phase DIC** | Non-overt / Subclinical DIC | Platelet trending down; fibrinogen trending down; D-dimer rising; PT borderline ↑ | Minimal/absent bleeding; organ dysfunction emerging |
| **Overt DIC** | Late/Decompensated DIC | Platelets ↓↓, fibrinogen ↓↓, PT ↑↑, aPTT ↑↑, D-dimer ↑↑↑ | Frank bleeding AND/OR microvascular thrombosis with organ failure |

### 4C. ISTH Overt DIC Scoring System (Updated 2025)

**Prerequisites:** Patient must have an underlying condition known to be associated with DIC.

| Parameter | Score |
|---|---|
| **Platelet Count** | |
| ≥100 × 10⁹/L | 0 |
| 50–99 × 10⁹/L | 1 |
| <50 × 10⁹/L | 2 |
| **Fibrin-Related Marker (D-dimer or FDP)** | |
| No increase | 0 |
| Moderate increase (<10× ULN) | 2 |
| Strong increase (≥10× ULN) | 3 |
| **Prolonged PT** | |
| <3 s prolonged | 0 |
| 3–6 s prolonged | 1 |
| >6 s prolonged | 2 |
| **Fibrinogen Level** | |
| ≥1.0 g/L | 0 |
| <1.0 g/L | 1 |

**Score ≥5 = Overt DIC** (compatible with DIC; treat)
**Score <5 = Suggestive of non-overt DIC** (repeat scoring in 24h; treat trigger)

> ⚠️ **2025 Update:** The ISTH now recognises disease-specific DIC criteria. In **sepsis-induced coagulopathy (SIC)**, use the SIC score (SOFA score + coagulation parameters) as an earlier diagnostic tool with higher sensitivity for sepsis.

### 4D. DIC Phenotype Differentiation

| Feature | Haemorrhagic DIC | Thrombotic DIC |
|---|---|---|
| Dominant mechanism | Factor/platelet consumption + hyperfibrinolysis | Excess coagulation + suppressed fibrinolysis |
| D-dimer | Very high | Very high |
| PAI-1 | Low/normal | High (fibrinolysis shutdown) |
| Common triggers | Obstetric (APH, abruption, amniotic fluid embolism), acute promyelocytic leukaemia (APL), snake venom | Sepsis, solid malignancy, COVID-19, HIT |
| Clinical dominance | Bleeding | Organ dysfunction (AKI, ARDS, hepatic) |
| ROTEM/TEG signature | Fibrinolytic pattern (CLOTs dissolve early) | Hypercoagulable then hypocoagulable |

### 4E. DIC Trigger-Specific Considerations

| Trigger | Priority Actions |
|---|---|
| **APL (APML)** | Extreme fibrinolytic DIC — start ATRA + arsenic urgently; tranexamic acid cautiously |
| **Obstetric** | Replace fibrinogen first (target >2 g/L); FFP + cryoprecipitate; massive haemorrhage protocol |
| **Sepsis** | SIC score early; treat source; anticoagulation with LMWH if thrombotic DIC predominates |
| **Trauma** | Viscoelastic testing (ROTEM/TEG)-guided; damage control resuscitation; tranexamic acid within 3h |
| **Malignancy** | Chronic low-grade DIC — anticoagulation with LMWH for cancer-associated thrombosis |

---

## PHASE 5 — PLATELET DISORDERS MODULE

*Based on BSH 2022 Heritable Platelet Disorders Guideline + ISTH-SSC Platelet Physiology 2023*

### 5A. Classification Framework

```
THROMBOCYTOPENIA (Low platelet COUNT)
├── Immune: ITP, HIT, Drug-induced immune thrombocytopenia
├── Non-immune consumption: TTP, HUS, DIC, HELLP
├── Hereditary: MYH9-related disorders (May-Hegglin, Sebastian), Wiskott-Aldrich
├── Production defect: Aplastic anaemia, B12/folate, chemotherapy
└── Hypersplenism / Distribution: Splenomegaly, hypothermia

PLATELET FUNCTION DISORDERS (NORMAL or near-normal count)
├── Adhesion: VWD (see Phase 2), Bernard-Soulier Syndrome (GPIb/IX/V deficiency)
├── Aggregation: Glanzmann Thrombasthenia (GPIIb/IIIa deficiency)
├── Secretion: Dense granule deficiency (δ-SPD), Alpha granule (GPS), Hermansky-Pudlak
├── Signal transduction: CalDAG-GEFI deficiency, P2Y12 deficiency, TXA2 receptor defects
└── Acquired: Aspirin/NSAID, uremia, liver disease, paraproteinaemia, cardiopulmonary bypass
```

### 5B. Platelet Function Workup Algorithm

```
Initial screen:
CBC + peripheral blood film (platelet morphology, size, granularity, satellitism)
├── Giant platelets → BSS, MYH9 (macrothrombocytopenia), VPS13B, GPS
├── Small platelets → Wiskott-Aldrich
├── Platelet aggregates → EDTA-induced pseudothrombocytopenia → recheck citrate tube
└── Normal morphology → proceed to function testing

PFA-100/PFA-200 (Platelet Function Analyser):
├── Collagen/Epinephrine (CEPI) closure time: prolonged → VWD type 1/2, aspirin, Glanzmann
├── Collagen/ADP (CADP) closure time: prolonged → VWD, Glanzmann, BSS (both prolonged)
└── Both prolonged + VWF normal → Consider GPIb or GPIIb/IIIa defect

Light Transmission Aggregometry (LTA) — Gold Standard for IPFDs:
Agonists used (per ISTH SSC recommendation):
├── ADP (1, 5, 10 μM): P2Y1 and P2Y12 receptors — reduced in δ-SPD, P2Y12 defect, clopidogrel
├── Collagen (1, 5 μg/mL): GPVI and α2β1 — absent/reduced in Glanzmann, some secretion defects
├── Epinephrine (5, 10 μM): α2A receptor — often absent in normal population; primary defect rare
├── Arachidonic acid (AA 1mM): COX-1 pathway — absent/reduced with aspirin; thrombopathia
├── Ristocetin (0.5, 1.5 mg/mL): VWF-GPIb interaction
│   ├── Low-dose (0.5) → RIPA: enhanced in type 2B VWD; absent/reduced in BSS
│   └── High-dose (1.5) → absent in BSS; normal/reduced in VWD
└── TRAP (thrombin receptor agonist peptide): PAR1 receptor — absent/reduced in GPS, Glanzmann

Glanzmann Thrombasthenia (GT) pattern:
→ Absent aggregation to ALL agonists except ristocetin (VWF-GPIb pathway intact)
→ Confirm: Flow cytometry — absent/reduced GPIIb (CD41) and GPIIIa (CD61)
→ Platelet clot retraction: absent in GT

Bernard-Soulier Syndrome (BSS) pattern:
→ Absent aggregation to low-dose ristocetin; normal to other agonists
→ Giant platelets; thrombocytopenia (variable)
→ Confirm: Flow cytometry — absent/reduced GPIb (CD42b), GPIX (CD42a), GPV (CD42d)
```

### 5C. Heparin-Induced Thrombocytopenia (HIT)

**4Ts Pre-test Probability Score (MANDATORY before confirmatory testing):**

| Parameter | 2 points | 1 point | 0 points |
|---|---|---|---|
| **Thrombocytopenia** | >50% fall; nadir ≥20 | 30–50% fall; nadir 10–19 | <30% fall; nadir <10 |
| **Timing** | Days 5–10; or ≤1d if prior heparin within 30d | >10d; or timing unclear | ≤4d (no prior heparin) |
| **Thrombosis** | New proven thrombosis; skin necrosis; anaphylaxis to heparin | Progressive/recurrent thrombosis | None |
| **Other causes** | None apparent | Possible | Definite other cause |

**Score Interpretation:**
- 6–8: **High pre-test probability** → STOP HEPARIN; start alternative anticoagulation; send HIT antibody
- 4–5: **Intermediate** → Send HIT antibody; consider stopping heparin pending result
- 0–3: **Low** → HIT unlikely; consider alternative causes of thrombocytopenia

**Confirmatory testing:**
1. **Immunoassay** (ELISA for anti-PF4/heparin IgG): High sensitivity (~95%); many false positives — use OD cut-off >1.0 for higher specificity
2. **Functional assay** (SRA — Serotonin Release Assay, or HIPA): Gold standard; high specificity; reference lab
3. If immunoassay positive + high 4Ts score → HIT confirmed; start argatroban/fondaparinux/direct thrombin inhibitor

---

## PHASE 6 — THROMBOPHILIA & APS MODULE

*Based on ASH VTE Guidelines, BSH APS Guidelines 2024, ISTH SSC LA/APS 2020/2024*

### 6A. Thrombophilia Testing — Indications

**TEST when:**
- Unprovoked VTE (no major transient risk factor)
- VTE in young patient (<50 years)
- Arterial thrombosis without conventional risk factors (<50 years)
- Recurrent pregnancy loss (≥3 first trimester / ≥1 second-third trimester)
- Thrombosis at unusual site (mesenteric, cerebral sinus, hepatic, portal)
- Strong family history of VTE (first-degree relative at young age)

**DO NOT TEST when (ASH 2023):**
- Provoked VTE with major transient risk factor (surgery, immobilisation, trauma) — results won't change management
- During acute thrombosis (protein C/S, antithrombin transiently consumed; wait ≥3 months)
- On warfarin (protein C/S reduced; antithrombin unreliable on UFH; wait ≥2 weeks off warfarin for PC/PS)
- On DOACs without drug washout (many assays affected)

### 6B. Thrombophilia Panel

| Analyte | Inherited or Acquired | Notes |
|---|---|---|
| **Factor V Leiden** (APC resistance / FV:Q506 PCR) | Inherited | Most common hereditary thrombophilia in Caucasians; NOT the same as acquired APC resistance |
| **Prothrombin G20210A** | Inherited | Second most common; PCR |
| **Antithrombin activity** | Inherited or acquired | Test off heparin (heparin lowers AT); type 1 vs type 2 — activity assay first, then antigen |
| **Protein C activity** | Inherited or acquired | Low in warfarin, liver disease, DIC, sepsis — retest off anticoagulants |
| **Protein S activity + free antigen** | Inherited or acquired | Low in OCP, pregnancy, warfarin; retest as for PC |
| **Lupus Anticoagulant (LA)** | Acquired (APS) | See Phase 6C |
| **Anticardiolipin IgG/IgM** | Acquired (APS) | Must be ≥40 GPL/MPL or >99th percentile; confirm ≥12 weeks later |
| **Anti-β2-glycoprotein I IgG/IgM** | Acquired (APS) | As above |
| **MTHFR C677T/A1298C** | Inherited | Low clinical significance — NOT recommended for routine thrombophilia workup (ASH) |

### 6C. Lupus Anticoagulant Testing

*Based on ISTH SSC 2020 Guidelines + 2024 Update (Devreese KMJ et al., JTH 2020;18:3171-3195; 2024 Update)*

**Step 1 — Pre-test appropriateness:**
- **High probability → TEST:** Unprovoked VTE, arterial thrombosis <50yr, recurrent pregnancy loss, thrombosis in autoimmune disease (SLE, RA), incidental isolated aPTT prolongation with no bleeding
- **Low probability → DO NOT TEST:** Provoked VTE with clear cause, routine pre-operative screening, anticoagulation planned regardless

**Step 2 — Screening tests (perform TWO with different principles):**
1. **dRVVT (Dilute Russell Viper Venom Time)** — Screen + Confirm + Ratio (preferred)
2. **Lupus-sensitive aPTT (LA-aPTT)** — silica/ellagic acid-based
   - Alternative: Dilute prothrombin time (dPT), Kaolin clotting time (KCT)

**Step 3 — Interpretation ladder:**
```
Both dRVVT and LA-aPTT negative → LA not detected
At least ONE positive → proceed to mixing test

Mixing test with pooled normal plasma:
├── Does NOT correct → Inhibitor confirmed → proceed to phospholipid neutralisation
└── Corrects → Likely factor deficiency, not LA (but consider weak LA)

Phospholipid-dependent confirmation:
├── dRVVT ratio (screen/confirm) ≥1.2 → LA detected
└── Normalises with excess phospholipid → confirms phospholipid-dependence → LA POSITIVE

Repeat testing ≥12 weeks later:
├── Still positive → PERSISTENT LA → satisfies APS laboratory criteria
└── Negative → Transient LA (drug, infection, post-thrombotic) → not APS
```

> ⚠️ **DOAC CRITICAL INTERFERENCE:** DOACs invalidate LA testing. Rivaroxaban, apixaban prolong dRVVT; dabigatran prolongs aPTT-based assays. Options: (a) test at DOAC trough; (b) use DOAC-neutralising agents (andexanet-coated tubes, activated charcoal in some labs); (c) perform drug-specific levels first.

> ⚠️ **UFH:** Invalidates dRVVT-based tests. Use heparinase-treated plasma or confirm heparin via TT/reptilase time before LA testing.

**Step 4 — APS Diagnosis (Sydney Criteria revised):**
- Positive LA and/or aCL ≥40 GPL/MPL IgG or IgM and/or aβ2GPI >99th percentile
- **Confirmed on ≥2 occasions, ≥12 weeks apart**
- Plus: clinical criterion (thrombosis OR pregnancy morbidity)

**APS Risk Stratification (Triple positivity = highest risk):**
- Triple positive (LA + aCL + aβ2GPI): High risk — long-term anticoagulation
- Double positive: Intermediate risk
- Single positive (aCL or aβ2GPI only, low titre): Low risk — consider repeat; may not require anticoagulation

---

## PHASE 7 — VISCOELASTIC TESTING (ROTEM/TEG) MODULE

### 7A. ROTEM Parameters Reference

| Parameter | Assay | Clinical Meaning |
|---|---|---|
| **CT (Clotting Time)** | EXTEM/INTEM | Initiation phase — factor deficiency (prolonged if low FVII/FVIII/FIX/FX) |
| **CFT (Clot Formation Time)** | EXTEM/INTEM | Fibrin polymerisation — prolonged with low fibrinogen; inhibited by heparin (HEPTEM) |
| **Alpha angle (α)** | All | Rate of clot strengthening — decreased in hypofibrinogenaemia, anticoagulants |
| **MCF (Maximum Clot Firmness)** | All | Platelet + fibrin contribution to clot strength |
| **EXTEM MCF** | EXTEM | Combined fibrin + platelets |
| **FIBTEM MCF** | FIBTEM | Fibrin contribution only (cytochalasin D blocks platelets) |
| **MCF difference (EXTEM-FIBTEM)** | Calculated | Platelet contribution to clot strength; <15mm = significant platelet dysfunction |
| **LI30/ML (Lysis Index/Maximum Lysis)** | EXTEM | Fibrinolysis; LI30 <85% = hyperfibrinolysis |
| **HEPTEM** | HEPTEM | Heparinase-neutralised — compare to INTEM; if normalises, heparin effect confirmed |

### 7B. ROTEM Pattern Interpretation

| Pattern | Diagnosis |
|---|---|
| EXTEM CT ↑ + INTEM CT ↑ | Factor deficiency (common pathway or combined) |
| INTEM CT ↑ + EXTEM CT normal | Intrinsic pathway deficiency or heparin |
| HEPTEM CT same as INTEM | Factor deficiency; no heparin effect |
| HEPTEM CT normalises vs INTEM | Heparin present |
| FIBTEM MCF <7mm | Fibrinogen deficiency (<1.5 g/L) — give cryoprecipitate/fibrinogen concentrate |
| EXTEM-FIBTEM MCF <15mm | Platelet dysfunction / thrombocytopenia — consider platelet transfusion |
| LI30 <85% (EXTEM) | Hyperfibrinolysis — tranexamic acid |
| Flat trace (all assays) | Severe hyperfibrinolysis, afibrinogenaemia, severe coagulopathy |

---

## PHASE 8 — ACQUIRED COAGULOPATHIES MODULE

### 8A. Liver Disease Coagulopathy
- **Pattern:** ↑PT/INR + ↑aPTT; ↓fibrinogen; thrombocytopenia (hypersplenism); ↓protein C/S/antithrombin; ↓FVII (shortest half-life, first to fall)
- **Rebalanced haemostasis:** Factor VIII is elevated (acute-phase; made by endothelium/liver); Factor VIII/PC ratio is a guide to procoagulant vs. anticoagulant imbalance
- ⚠️ **INR does NOT predict bleeding in liver disease** — ROTEM/TEG or thrombin generation assay preferable
- Management: Treat cause; peri-procedural vitamin K + FFP ± cryoprecipitate; ROTEM-guided

### 8B. Vitamin K Deficiency / Warfarin Coagulopathy
- **Pattern:** ↑PT/INR (FVII first), then ↑aPTT; normal TT; normal fibrinogen; normal platelet count
- VKD factors: II, VII, IX, X (all reduced); Protein C and S also reduced
- Management: Vitamin K (IV for urgent reversal); prothrombin complex concentrate (PCC) for emergency reversal; FFP if PCC unavailable

### 8C. Massive Transfusion Coagulopathy (Dilutional + Consumptive)
- **Pattern:** All parameters worsen with high-volume resuscitation with crystalloid or PRBCs
- Fibrinogen falls first (most sensitive indicator of coagulopathy progression)
- **ROTEM-guided ratio approach:** 1:1:1 (RBC:FFP:Platelets) vs. fibrinogen-first strategy
- Fibrinogen target: ≥2 g/L in massive haemorrhage; give cryoprecipitate or fibrinogen concentrate

### 8D. Acquired von Willebrand Syndrome (AvWS)
- **Suspect when:** Adult-onset bleeding with VWD phenotype but no family history; associated with:
  - Cardiac defects (high-shear stress — aortic stenosis, LVAD, HOCM, congenital)
  - Haematological malignancy (ET, PV, MDS, lymphoma)
  - Autoimmune: SLE, MGUS
  - Medications: Valproic acid, ciprofloxacin, hydroxyethyl starch
- **Pattern:** Low VWF:Ag/VWF activity ratio; loss of HMW multimers; may have FVIII low
- **Distinguish from hereditary VWD:** Age of onset; acquired context; SHEAR stress markers (HMWM loss)
- Management: Treat underlying cause; DDAVP (less effective); IV immunoglobulin (lymphoma-related); VWF concentrate if active bleeding

---

## PHASE 9 — PAEDIATRIC CONSIDERATIONS

### 9A. Neonatal / Perinatal Haemostasis
- All vitamin K-dependent factors (II, VII, IX, X) are physiologically low at birth → prolong PT/aPTT
- Premature neonates have even lower factor levels (risk for IVH)
- FVIII and VWF are at adult levels even in premature neonates — any low level is abnormal
- Diagnosis of neonatal alloimmune thrombocytopenia (NAIT): maternal anti-HPA-1a (most common); urgent neonatal platelet transfusion (maternal/random HPA-compatible)
- **Vitamin K deficiency bleeding (VKDB):** Prevent with prophylactic vitamin K at birth

### 9B. Normal Ranges vs Adult (Approximate)
| Age | PT | aPTT | Fibrinogen |
|---|---|---|---|
| Neonate (term) | 13–20s | 35–52s | 1.5–3.0 g/L |
| 1–6 months | 11–15s | 33–45s | 1.5–3.5 g/L |
| Child (>1 year) | 10–14s | 28–38s | 1.7–4.0 g/L |
| Adult | 10–13s | 25–37s | 1.5–4.0 g/L |

---

## PHASE 10 — REPORT GENERATION

### 10A. Mandatory Report Structure

All AI-generated diagnostic support outputs for coagulopathy cases must follow this format:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EEHLSS | ALAFIAAI — COAGULOPATHY DIAGNOSTIC SUPPORT
Version 2.0 | MedLabAI-LIS Module
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CASE SUMMARY
Patient: [Age] / [Sex] / [Setting]
Presentation: [Chief complaint + key clinical context]
Key Lab Results: [Summarise abnormal values]

COAGULATION PATTERN ANALYSIS
[Identify pattern per Phase 1B matrix]

DIFFERENTIAL DIAGNOSIS (ranked by probability)
1. [Most likely diagnosis] — [Supporting evidence]
2. [Second diagnosis] — [Supporting evidence]
3. [Third diagnosis] — [Supporting evidence]

CRITICAL DISTINGUISHING TESTS REQUIRED
Priority 1 (within 1 hour): [Urgent tests]
Priority 2 (within 24 hours): [Confirmatory tests]
Priority 3 (elective): [Additional characterisation]

GUIDELINE-BASED INTERPRETATION
[Reference the specific recommendation applied, e.g., "Per ASH/ISTH 2021 Recommendation 6..."]

PROVISIONAL DIAGNOSIS
[State diagnosis or "requires further testing"]

HAEMOSTATIC RISK ASSESSMENT
Bleeding risk: [Low / Moderate / High / Critical]
Thrombotic risk: [Low / Moderate / High / Critical]

IMMEDIATE MANAGEMENT SIGNPOSTING
[If life-threatening: flag urgency; empirical treatment note]
[Specialist referral indication]

LMIC ADAPTATION NOTE
[Flag if tests unavailable; suggest pragmatic alternatives]

DISCLAIMER: AI decision support — verify with clinical expert
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 10B. LMIC-Adapted Testing Tiers

| Tier | Resource Level | Available Tests | Pragmatic Approach |
|---|---|---|---|
| **Tier 1** | Basic lab (most Nigerian district hospitals) | PT, aPTT, platelet count, fibrinogen (Clauss), FBC | DIC score; pattern-based diagnosis; refer for factor assays |
| **Tier 2** | Teaching hospital lab (LUTH, UNTH, LAUTECH) | All Tier 1 + factor assays (FVIII, FIX, VWF:Ag), D-dimer, TT | Full VWD/hemophilia workup; mixing studies; DIC monitoring |
| **Tier 3** | Reference / Regional centre (AKTH, Al-Ahsa) | All Tier 2 + VWF:GPIbM, LTA, PFA, ROTEM/TEG, flow cytometry, genetic testing | Full platelet disorder workup; APS confirmation; rare factor deficiencies |
| **GCC Tier** | Saudi referral centres | All Tier 3 + next-gen sequencing, thrombin generation, mass spectrometry VWF | FXIII assay, comprehensive thrombophilia, HIT functional assay (SRA) |

---

## CRITICAL RULES FOR THIS SKILL

```
RULE 1: Never diagnose without clinical context.
  Always ask for the clinical reason for testing before interpreting isolated lab values.

RULE 2: Pre-analytical variables are the most common cause of abnormal coagulation results.
  Always ask about: sample type (citrate vs EDTA vs heparin), fill volume, centrifugation,
  transport time, temperature, and lipemia/haemolysis/jaundice.

RULE 3: D-dimer is not specific. Elevated D-dimer is seen in infection, malignancy, pregnancy,
  post-surgery, age, immobility. Only use as rule-OUT test with clinical pre-test probability
  (Wells score, Geneva score).

RULE 4: INR/PT does NOT predict procedural bleeding risk in liver disease.
  Use ROTEM/TEG or thrombin generation assay instead.

RULE 5: DOAC interference.
  Always ask about DOAC use before interpreting PT, aPTT, TT, or LA testing.
  Rivaroxaban and apixaban prolong dRVVT. Dabigatran prolongs TT and aPTT.
  This invalidates LA testing and most mixing studies.

RULE 6: Empirical treatment before diagnosis in critical bleeding.
  In major active bleeding with coagulopathy: do not delay treatment for diagnostic completion.
  Treat with FFP/cryoprecipitate/TXA while workup continues.

RULE 7: Genetic testing is complementary, not a substitute for phenotypic assays.
  Exception: Type 2B VWD (genetic testing preferred per ASH/ISTH Recommendation 10).

RULE 8: Repeat testing for APS.
  A single positive APS antibody does NOT diagnose APS. Confirm after ≥12 weeks.

RULE 9: Platelet function tests are highly pre-analytically sensitive.
  Poor phlebotomy, delayed processing, wrong temperature, and medications (aspirin, clopidogrel)
  all invalidate results. Must stop NSAIDs/aspirin ≥10 days before testing.

RULE 10: Always issue a safety net.
  Flag when the result is critically abnormal. State the critical reporting threshold.
  ALWAYS recommend specialist haematology review for complex or unexpected findings.
```

---

## APPENDIX A — ISTH-BAT QUICK REFERENCE

| Bleeding Symptom | Pathological Score Threshold |
|---|---|
| Haematomas | ≥3 (post-minor trauma) |
| Epistaxis | Bilateral; >10 min; medical attention |
| Minor wound bleeding | >5 min; requires wound closure |
| Oral cavity bleeding | Without identifiable lesion |
| GI bleeding | Without identifiable cause |
| Haematuria | Without identifiable cause |
| Heavy menstrual bleeding (HMB) | PBAC ≥100; flooding; passage of clots; interferes with daily life |
| Post-surgical bleeding | Unexpected transfusion or re-operation |
| Post-dental extraction bleeding | Suture or packing needed |
| Post-partum haemorrhage | Transfusion or curettage or uterine packing |

**Total ISTH-BAT abnormal cutoff:**
- Males: ≥4
- Females: ≥6
- Children: ≥3

---

## APPENDIX B — QUICK DRUG INTERFERENCE LOOKUP

| Drug | PT Effect | aPTT Effect | TT Effect | Platelet Aggregation | LA Testing |
|---|---|---|---|---|---|
| Warfarin | ↑↑ | ↑ at high dose | Normal | None | May prolong dRVVT non-specifically |
| UFH | Variable | ↑↑ | ↑↑ | None | Invalidates (use heparinase) |
| LMWH | Minimal | Minimal | Minimal | None | Use heparinase |
| Rivaroxaban | ↑ (moderate) | ↑ (mild) | Normal | None | Invalidates dRVVT — CRITICAL |
| Apixaban | ↑ (mild) | ↑ (mild) | Normal | None | Invalidates dRVVT — CRITICAL |
| Dabigatran | ↑ (variable) | ↑↑ | ↑↑↑ (very sensitive) | None | Invalidates LA-aPTT — CRITICAL |
| Aspirin | None | None | None | ↓ AA aggregation | None |
| Clopidogrel | None | None | None | ↓ ADP aggregation specifically | None |
| Ticagrelor | None | None | None | ↓ ADP aggregation; reversible | None |

---

## REFERENCES & GUIDELINE BASIS

1. James PD, Connell NT, Ameer B, et al. ASH ISTH NHF WFH 2021 guidelines on the diagnosis of von Willebrand disease. *Blood Adv.* 2021;5(1):280-300. DOI:10.1182/bloodadvances.2020003265

2. Iba T, Levy JH, Maier CL, et al. Updated definition and scoring of disseminated intravascular coagulation in 2025: communication from the ISTH SSC Subcommittee on Disseminated Intravascular Coagulation. *J Thromb Haemost.* 2025. DOI:10.1016/j.jtha.2025.02.022

3. Iba T, Maier CL, Scarlatescu E, et al. Introducing the New Definition and Diagnostic Criteria of Disseminated Intravascular Coagulation Released by the ISTH in 2025. *Semin Thromb Hemost.* 2025.

4. ISTH Clinical Practice Guideline for Treatment of Congenital Hemophilia A and B. *J Thromb Haemost.* 2024;22(9):1979-2027. DOI:10.1016/j.jtha.2024.06.001

5. Devreese KMJ, de Groot PG, de Laat B, et al. Guidance from the SSC of the ISTH for lupus anticoagulant detection and interpretation. *J Thromb Haemost.* 2020;18(11):3171-3195.

6. Devreese KMJ, et al. An update on laboratory detection and interpretation of antiphospholipid antibodies for diagnosis of antiphospholipid syndrome: guidance from the ISTH-SSC. *J Thromb Haemost.* 2024;22:2345-2362.

7. Arachchillage DRJ, Laffan MA, et al. Guidelines on the investigation and management of antiphospholipid syndrome. *Br J Haematol.* 2024. DOI:10.1111/bjh.19635

8. BSH. Clinical and laboratory diagnosis of heritable platelet disorders in adults and children. BSH Guidelines, 2022.

9. Gresele P, et al. Association of laboratory test results with bleeding history in IPFDs (BAT-LABoratory tests substudy): ISTH-SSC Communication. *Res Pract Thromb Haemost.* 2023;8:102305.

10. ASH VTE Guidelines — Thrombophilia Testing. American Society of Hematology, 2023.

---

*EEHLSS | ALAFIAAI — MedLabAI-LIS Coagulopathy Decision Support Module*
*Designed for LMIC-first deployment | MDCN + CBAHI + ISO 15189 aligned*
*For haematologist/clinical pathologist use only | Not for direct patient distribution*
