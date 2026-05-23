# README — Coagulopathy AI Diagnostic Support Toolkit
## EEHLSS | ALAFIAAI — MedLabAI-LIS Coagulopathy Module

**Version:** 2.0 | **Last Updated:** May 2026
**Author:** EEHLSS | ALAFIAAI (Dr. Emeka Patrick Chukwuka, MBChB, FMCPath)
**License:** Apache 2.0

---

## 1. WHAT IS THIS SKILL?

`SKILL.md` for the **Coagulopathy AI Diagnostic Support Toolkit** is a structured expert-reasoning module that trains Claude (or any compatible AI assistant with skill support) to function as a haematology-grade clinical decision-support system for:

- Bleeding disorders (congenital and acquired)
- Thrombotic disorders and thrombophilia
- Coagulation laboratory interpretation
- Platelet disorders (quantitative and qualitative)
- DIC and critical-care coagulopathy
- Anticoagulant monitoring and interference

The skill is **guideline-anchored** to the most current international standards (ASH/ISTH 2021–2025, BSH 2022–2024, WFH 2024) and is **LMIC-adapted** for tiered resource settings, including Nigerian teaching hospitals (LUTH, UNTH, LAUTECH, AKTH) and GCC health clusters (Al-Ahsa, Eastern Province, Saudi Arabia).

---

## 2. HOW TO USE THIS SKILL

### 2A. Installation in Claude Desktop (Recommended)

1. Place `SKILL.md` in your Claude Desktop skills directory:
   ```
   /mnt/skills/user/coagulopathy-interpreter/SKILL.md
   ```
2. Restart Claude Desktop or reload the skills manifest.
3. The skill auto-triggers on coagulation-related queries (see trigger phrases below).

### 2B. Manual Activation in Claude.ai Chat

Paste this activation header at the start of a new conversation:

```
You are operating the EEHLSS Coagulopathy AI Diagnostic Support Toolkit (SKILL.md v2.0).
Apply the 10-phase reasoning pipeline from the skill for all haemostasis and coagulation queries.
```

Then present your case.

### 2C. Trigger Phrases (Auto-activates the skill)

The skill activates automatically when you use any of these:

| Category | Example Phrases |
|---|---|
| Lab results | "PT is 22 seconds", "aPTT prolonged to 68s", "fibrinogen 0.8 g/L" |
| Bleeding history | "my patient has been bleeding", "recurrent epistaxis", "heavy periods" |
| Specific disorders | "rule out VWD", "mixing study result", "hemophilia workup" |
| Thrombosis | "antiphospholipid syndrome", "lupus anticoagulant testing", "thrombophilia screen" |
| Critical care | "DIC screen", "ROTEM result", "massive transfusion protocol" |
| Platelet | "platelet function test", "Glanzmann", "Bernard-Soulier", "HIT workup" |

---

## 3. THE 10-PHASE REASONING PIPELINE

Each case follows a structured 10-phase workflow:

| Phase | Content |
|---|---|
| **Phase 0** | Intake — mandatory clinical data collection |
| **Phase 1** | Coagulation screen pattern recognition + mixing study |
| **Phase 2** | VWD diagnostic module (ASH/ISTH 2021) |
| **Phase 3** | Hemophilia & factor deficiency module (ISTH 2024) |
| **Phase 4** | DIC module (ISTH 2025 updated definition + scoring) |
| **Phase 5** | Platelet disorders (BSH 2022 + ISTH-SSC 2023) |
| **Phase 6** | Thrombophilia & APS module (ISTH 2020/2024, BSH 2024) |
| **Phase 7** | Viscoelastic testing — ROTEM/TEG interpretation |
| **Phase 8** | Acquired coagulopathies (liver, vitamin K, dilutional, AvWS) |
| **Phase 9** | Paediatric-specific considerations |
| **Phase 10** | Structured report output with LMIC tiering |

---

## 4. SAMPLE CASE INPUTS

### Case Type 1: Isolated aPTT Prolongation
```
Patient: 35-year-old female, referred for pre-operative workup (elective laparoscopy).
Lab: aPTT 72s (ref 25-37s), PT 12s (normal), fibrinogen 2.8 g/L, platelet count 210 × 10⁹/L.
No personal bleeding history. No family history. On OCP. ISTH-BAT score = 2.
What is the differential and what tests do I order next?
```

### Case Type 2: VWD Subtype Query
```
Patient: 19-year-old female, heavy menstrual bleeding since menarche. ISTH-BAT = 8.
VWF:Ag = 0.42 IU/mL, VWF:GPIbM = 0.28 IU/mL, FVIII:C = 38%, platelet count 185 × 10⁹/L.
Blood group O. What subtype of VWD is most likely and what confirmatory tests are needed?
```

### Case Type 3: ICU DIC
```
Patient: 58-year-old male, gram-negative septic shock from Klebsiella pneumoniae bacteraemia.
Day 2 ICU: Platelets 48 × 10⁹/L (was 220 yesterday), PT 21s, aPTT 58s, fibrinogen 0.7 g/L,
D-dimer 18 mg/L FEU. SOFA score 8. Is this DIC? Score and guide management.
```

### Case Type 4: Thrombophilia / APS
```
Patient: 28-year-old female, unprovoked left femoral DVT. No OCPs, no travel, not pregnant.
Personal history: 2 first-trimester pregnancy losses. SLE on hydroxychloroquine.
aPTT 52s on no anticoagulants. What is the APS workup and how do I interpret results on DOAC?
```

---

## 5. CRITICAL LIMITATIONS & SAFE-USE GUARDRAILS

> **READ BEFORE USE**

### 5A. What the toolkit IS
- A structured clinical reasoning assistant for trained haematologists and clinical pathologists
- A guideline-lookup and algorithmic triage aid
- A differential diagnosis generator with evidence grading
- An educational tool for registrars, laboratory scientists, and clinical pharmacists

### 5B. What the toolkit IS NOT
- A replacement for senior haematologist clinical judgement
- A prescribing system — management suggestions are for guidance only
- Validated for automated reporting without clinical review
- Approved as a standalone in vitro diagnostic device (IVD)

### 5C. Mandatory Clinical Overrides
Never rely solely on AI output when:
- Patient is actively haemorrhaging → initiate empirical treatment immediately
- PT/INR is >6 (INR) or patient is in DIC → call haematology STAT
- Platelet count <10 × 10⁹/L with active bleeding → urgent platelet transfusion without delay
- Suspected intracranial haemorrhage → imaging + neurosurgical alert before haematological workup

---

## 6. DEEP DIVE RESEARCH FINDINGS — KEY 2023–2025 UPDATES

The following summarises the major evidence updates incorporated into SKILL.md v2.0, based on deep-dive analysis of the source literature uploaded and web-searched for this build:

---

### Finding 1: VWD — VWF:GPIbM Preferred Over VWF:RCo

**Source:** ASH/ISTH/NHF/WFH 2021 (Recommendation 4, Conditional)

The 2021 guideline formally shifted the preferred first-line VWF activity assay from the traditional VWF ristocetin cofactor (VWF:RCo) assay to the newer **VWF:GPIbM** (gain-of-function GPIb mutant) and **VWF:GPIbR** (recombinant GPIb) assays. This matters because:

- VWF:RCo is ristocetin-concentration-dependent, introducing significant inter-laboratory CV (coefficient of variation)
- VWF:GPIbM gives a direct measure of VWF platelet-binding function independent of ristocetin
- Most automated haemostasis platforms (Sysmex CS-5100, Stago STA-R Max) now support VWF:GPIbM

**LMIC implication:** Many Nigerian teaching hospital labs still use VWF:RCo. Transition to GPIbM assays should be prioritised as equipment is upgraded. Until then, VWF:RCo remains acceptable if performed in an expert lab with validated QC.

---

### Finding 2: VWD Type 2B — Genetic Testing Now Preferred Over Low-Dose RIPA

**Source:** ASH/ISTH 2021 (Recommendation 10, Conditional)

Low-dose ristocetin-induced platelet agglutination (RIPA at 0.5 mg/mL) was historically the go-to test for type 2B VWD. The 2021 guidelines now recommend **targeted genetic testing of exon 28** (gain-of-function VWF variants p.R1306W, p.V1316M, p.R1308C, etc.) as the preferred approach over low-dose RIPA because:

- RIPA has poor standardisation across labs
- Some 2B variants produce weak RIPA positivity, causing under-diagnosis
- A negative genetic test followed by RIPA is the recommended cascade (Figure 2 algorithm)

**Clinical implication:** Distinguishing 2A from 2B is critical — type 2B patients cannot receive DDAVP (causes thrombocytopenia from platelet aggregation on releasing stored HMW multimers). Correct typing prevents harm.

---

### Finding 3: VWD — Broadened Diagnostic Threshold for Type 1

**Source:** ASH/ISTH 2021 (Recommendation 6, Strong)

This guideline expanded the Type 1 VWD diagnostic net:
- VWF <0.30 IU/mL: diagnose VWD regardless of bleeding symptoms
- VWF 0.30–0.50 IU/mL WITH bleeding symptoms: also diagnose Type 1 VWD

This contrasts with older thresholds that required VWF <0.30 IU/mL in all cases. The practical impact is that more patients in the "borderline low VWF" zone — especially those with significant mucocutaneous bleeding — will now receive an official VWD diagnosis and appropriate management. The guideline explicitly notes that **local laboratory lower limits** (if <0.50 IU/mL) should be used.

---

### Finding 4: DIC — Major 2025 Redefinition and Phase-Based Classification

**Source:** Iba T et al., JTH 2025; Iba et al., Semin Thromb Hemost 2025

This is the most significant coagulation guideline update of 2025. The ISTH SSC on DIC released a comprehensive update:

**New definition:** DIC is now defined as involving systemic coagulation activation, **dysregulated fibrinolysis**, AND **endothelial injury** — recognising the triad beyond just clotting activation.

**Phase-based classification (new framework):**
1. **Pre-DIC:** Detectable biomarker elevation (TAT, F1+2, soluble fibrin) before routine lab abnormalities — pre-clinical stage
2. **Early-phase DIC (subclinical/compensated):** Routine labs trending abnormal (platelets falling, fibrinogen falling, D-dimer rising); minimal/absent clinical bleeding
3. **Overt DIC:** Full decompensation — frank haemorrhage and/or microvascular thrombosis; organ failure

**Modified scoring for late-phase DIC:** The overt DIC score has been refined. Fibrinogen threshold (<1.0 g/L scores 1 point) and D-dimer weighting updated (strong increase ≥10× ULN = 3 points).

**Disease-specific criteria:** The 2025 update formalises that **sepsis-induced coagulopathy (SIC)** deserves its own diagnostic criteria — the SIC score (SOFA + coagulation parameters) identifies early DIC in sepsis with higher sensitivity than the standard overt DIC score and should be the first tool deployed in ICU sepsis.

**Clinical impact for EEHLSS | ALAFIAAI:** Tier 2+ labs in Nigerian teaching hospitals can implement DIC scoring at the bedside. The new phase-based framework justifies early intervention (anticoagulation with LMWH in thrombotic DIC) before full overt DIC is established.

---

### Finding 5: APS/LA Testing — DOAC Interference Is Critical and Underappreciated

**Sources:** ISTH-SSC 2020 LA Guidelines; 2024 ISTH-SSC Update (Devreese KMJ et al., JTH 2024:22:2345); Favaloro EJ, JCM 2025

The 2024 ISTH-SSC update on LA testing specifically addressed the growing crisis of DOAC interference:

- **Rivaroxaban and apixaban** (Factor Xa inhibitors) prolong the dRVVT — the primary first-line LA test — producing false-positive LA results
- **Dabigatran** (direct thrombin inhibitor) prolongs aPTT-based LA assays
- A 2024 survey found that many laboratories still perform LA testing without first establishing DOAC status — a major source of false APS diagnoses

**Recommended approaches (2024 update):**
1. Always measure DOAC levels (anti-Xa or thrombin time/dilute TT for dabigatran) before LA testing
2. Perform LA testing at trough DOAC levels (12–24h after last dose for twice-daily dosing)
3. Use DOAC-neutralising agents where available (andexanet-coated tubes, DOAC-Stop reagent in activated charcoal protocol)
4. If LA testing critical and patient cannot stop DOAC, document limitation clearly

**For AI interpretation:** This skill enforces "always ask about DOAC status" as a non-negotiable pre-requisite before any LA result interpretation.

---

### Finding 6: Hemophilia — ISTH 2024 Treatment Guidelines (Prophylaxis First)

**Source:** ISTH Clinical Practice Guideline on Hemophilia Treatment, JTH 2024;22:1979-2027

While primarily a treatment guideline, the 2024 ISTH hemophilia guidelines reinforce key diagnostic principles:

- **Strong recommendation for prophylaxis** over episodic therapy for all severe/moderately severe hemophilia A/B — this changes the diagnostic threshold decision (even mild hemophilia now warrants factor level assay at birth/early childhood)
- **Emicizumab** (bispecific antibody bridging FIXa-FX) is now incorporated into treatment algorithms — but it profoundly interferes with aPTT and one-stage FVIII assays (produces spuriously high FVIII:C results); chromogenic FVIII assay required for monitoring
- **Extended half-life (EHL)** factor concentrates and **fitusiran** (antithrombin RNA interference) represent expanded options — each interfering with different coagulation tests

**Diagnostic IMPLICATION:** When a hemophilia patient is on emicizumab, use ONLY the **chromogenic FVIII assay with human reagents**, NOT one-stage clot-based FVIII. This is a critical laboratory warning for MedLabAI-LIS.

---

### Finding 7: Platelet Function Disorders — LTA + Flow Cytometry Remains Gold Standard

**Sources:** BSH 2022; ISTH SSC Platelet Physiology 2023 (Gresele P et al., RPTH 2023)

The BAT-LABoratory substudy (ISTH-BAT validation in 68 patients with 14 IPFDs across 17 countries) confirmed:

- Reduced maximum aggregation amplitude correlated with pathological bleeding scores
- **TRAP-induced aggregation** was the single most discriminating LTA test across all IPFD subtypes
- **Glanzmann thrombasthenia and CalDAG-GEFI deficiency** showed the most severe aggregation defects
- Bleeding time (traditional): Still predictive when very prolonged (>27 min) but poor sensitivity for mild IPFDs
- Flow cytometry (GPIIb/IIIa for GT; GPIb/IX for BSS) provides definitive confirmation and has become routine in centres with immunophenotyping capacity

**For LMIC adaptation:** In settings without LTA, PFA-100/200 (Platelet Function Analyser) remains a useful screen — it is sensitive to GT and BSS (both collagen/epinephrine and collagen/ADP closure times prolonged). A normal PFA-100 does not exclude mild platelet function disorders.

---

### Finding 8: Acquired Hemophilia A — Underdiagnosed in Sub-Saharan Africa and GCC

**Source:** ASH Hematology 2023 Education Program (Collins PW et al.)

Acquired Hemophilia A (AHA) — autoimmune anti-FVIII antibodies — remains severely underdiagnosed in LMIC settings because:

1. The mixing study must be **incubated at 37°C for 2 hours** — many labs only perform immediate mixing, missing time-dependent inhibitors
2. Elderly patients with sudden-onset haematoma are often attributed to trauma or anticoagulant over-dosing
3. FVIII:C assay (required for diagnosis) is not routinely available in district hospitals

**New treatment options (2023–2025):** Emicizumab (off-label but increasingly used), anti-CD20 (rituximab) for immunosuppression, recombinant porcine FVIII (if available). The ISTH recommends specialist haemophilia centre management.

**EEHLSS | ALAFIAAI implication:** MedLabAI-LIS should flag any unexplained isolated aPTT prolongation with prolonged mixing study as AHA until proven otherwise, triggering automatic specialist referral alert.

---

## 7. FHIR R4 INTEGRATION (EEHLSS DEVELOPERS)

For integration with the MedLabAI-LIS FHIR R4 DiagnosticReport module:

```json
{
  "resourceType": "DiagnosticReport",
  "status": "final",
  "category": [{
    "coding": [{
      "system": "http://terminology.hl7.org/CodeSystem/v2-0074",
      "code": "HM",
      "display": "Hematology"
    }]
  }],
  "code": {
    "coding": [{
      "system": "http://loinc.org",
      "code": "34714-6",
      "display": "Coagulation studies (set)"
    }]
  },
  "conclusion": "Coagulopathy AI diagnostic support output — see attached structured report",
  "extension": [{
    "url": "https://eehlss.io/fhir/StructureDefinition/coagulopathy-diagnostic-support",
    "valueString": "EEHLSS MedLabAI-LIS Coagulopathy Module v2.0 — guideline-anchored decision support"
  }]
}
```

---

## 8. VERSION HISTORY

| Version | Date | Changes |
|---|---|---|
| 1.0 | January 2026 | Initial build: VWD module only (ASH/ISTH 2021) |
| 1.5 | March 2026 | Added hemophilia, DIC (2001 criteria), platelet module draft |
| 2.0 | May 2026 | Full 10-phase pipeline; ISTH DIC 2025 update; ISTH Hemophilia 2024; BSH APS 2024; DOAC interference module; LMIC tier table; FHIR extension; acquired hemophilia A; AvWS; paediatric section; ROTEM module |

---

## 9. REGULATORY & ETHICAL NOTES

- This skill operates under **clinical decision support** exemption in most jurisdictions (not a standalone IVD)
- In Nigeria (MDCN), clinical decision support tools must be supervised by a licensed practitioner
- In Saudi Arabia (CBAHI, SFDA), AI clinical tools require institutional validation before deployment in CBAHI-accredited laboratories
- All outputs must be reviewed by a qualified haematologist or clinical pathologist before acting on results
- Patient data entered into this AI must comply with NDPR (Nigeria), PDPL (Saudi Arabia), and institutional data governance policies

---

## 10. SUPPORT & CONTRIBUTION

For bug reports, clinical edge cases, or guideline updates:
- **Email:** research@eehlss.io
- **GitHub:** github.com/eehlss/medlabai-lis (internal)
- **MCP Integration:** Available via EEHLSS Nextcloud MCP server (tool: `coagulopathy_diagnostic_support`)

---

*EEHLSS | ALAFIAAI — Advancing AI-Driven Haematology in LMIC Settings*
*Built for LUTH · UNTH · LAUTECH · Al-Ahsa Health Cluster*
*"Precision Haematology. LMIC First."*
