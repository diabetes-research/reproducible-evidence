# Introduction to CGM Metadata for Research Papers

## Why Metadata Matters in CGM Research

Continuous Glucose Monitoring (CGM) systems generate rich, minute-by-minute glucose data that are transforming diabetes research. However, without proper **metadata**—the structured description of *how* CGM data were collected, processed, and analyzed—study findings cannot be reliably reproduced, compared, or integrated into meta-analyses.

Metadata ensures that other researchers, clinicians, regulators, and AI/ML developers know the precise context and methods behind your CGM data. Think of metadata as the *methodological fingerprint* of your study: without it, your results cannot be trusted, reused, or validated.

The metadata standard we propose is organized into **six major categories**, each addressing a common gap in reporting. Below we introduce each category, describe its contents, and explain its importance.

## 1. Study Information

Every research paper begins with study-level descriptors, but these must be reported in **structured, machine-readable form**.

* **Title / Identifier**: Full title of the study and a persistent identifier (DOI, ClinicalTrials.gov number).
* **Version / Date**: Useful if datasets or analyses are updated over time.
* **Design**: Study type (e.g., RCT, cohort), number of sites, blinding, and primary outcomes.
* **Ethics**: IRB approval, consent, and compliance with frameworks like HIPAA or GDPR.

*Why it matters*: This ensures readers can unambiguously identify and cite your study, while reviewers and regulators can verify ethical and design integrity.

## 2. Device Information

The CGM device itself must be described in detail:

* **Manufacturer and Model**: Dexcom G6, Abbott FreeStyle Libre Pro, Medtronic iPro2, etc.
* **Firmware/Software Version**: Device updates can alter accuracy and performance.
* **Calibration Method**: Factory vs. capillary calibration.
* **Wear and Adherence**: Prescribed vs. actual wear days, percent time sensor active.
* **Adjunct Devices**: Insulin pumps, pens, accelerometers, or additional wearables used in the study.

*Why it matters*: Device characteristics directly affect accuracy, comparability, and interpretation of CGM results. Omitting firmware or calibration methods creates uncertainty.

## 3. Data Handling and Provenance

Perhaps the most underreported (yet most crucial) part of CGM studies.

* **Source**: Was the data exported directly from the device, pulled from a cloud dashboard, or purchased from a vendor?
* **Platform**: Name and version of cloud software (e.g., Dexcom Clarity v2025.06).
* **Extraction Method**: Manual download vs. automated API. Who performed the extraction (participant, clinician, automated system)?
* **Time Alignment**: Was the data aligned to UTC, site-local time, or participant’s local time? Were device clocks checked?
* **Preprocessing**: Sampling intervals, filtering methods (e.g., moving average, winsorization), interpolation rules for gaps, normalization techniques, and artifact removal thresholds.
* **Missingness**: Percent of missing data, imputation or exclusion strategies, and thresholds for removing participants or days.
* **Provenance Tracking**: Hashes of raw files, processing script IDs, and lineage notes.

*Why it matters*: Without this information, readers cannot reproduce your dataset, and AI/ML developers cannot train models on your results. “Data were cleaned” is no longer an acceptable statement.

## 4. Analytics

CGM data analysis varies widely, so explicit detail is essential.

* **Toolchain**: Programming languages (R, Python, SAS, SPSS, etc.), version numbers, and key packages.
* **Metrics**: Exact definitions (e.g., TIR defined as 70–180 mg/dL, MAGE per Service et al. formula). Specify time windows (daily, weekly, entire wear period).
* **Code Availability**: Links to code repositories (e.g., GitHub, Zenodo) and licenses.
* **Statistical Plan**: Pre-specified analysis plan, including sensitivity analyses.

*Why it matters*: Even small differences in metric definitions or software versions can alter findings. Transparent reporting ensures readers know exactly how outcomes were computed.

## 5. Population

Metadata about study participants provides essential context.

* **Sample Size**: Total number of participants.
* **Demographics**: Age (mean, SD, range), sex/gender distribution.
* **Diabetes Type and Duration**: T1D, T2D, gestational diabetes, years since diagnosis.
* **Glycemic Control**: Mean HbA1c at baseline.
* **Therapies**: Multiple daily injections (MDI), insulin pumps, AID systems, oral agents, GLP-1 RAs.
* **Comorbidities**: Hypertension, dyslipidemia, etc.

*Why it matters*: Population context affects generalizability and ensures that findings can be appropriately interpreted and compared across cohorts.

## 6. Transparency and FAIR Principles

To meet modern reproducibility standards, CGM metadata must align with FAIR data principles.

* **Data Dictionary**: Clear definitions of all reported variables.
* **Dataset Access**: Availability (public, controlled, on request) and location (repository URL).
* **FAIR Assessment**: Explicit statement of whether data are Findable, Accessible, Interoperable, and Reusable.

*Why it matters*: Transparent metadata and data sharing enable replication, secondary analysis, and integration into systematic reviews, guidelines, and AI models.

## Practical Examples

We provide:

* **JSON Schema**: A rulebook defining required fields and values.
* **Example JSON**: A filled instance for a hypothetical Dexcom G6 study.
* **CSV Template**: Spreadsheet headers for researchers who prefer Excel.
* **Example CSV**: A fully completed row, mirroring the JSON example.

Together, these resources show both the *rules* and the *practice* of reporting CGM metadata.

## Key Takeaway for Researchers

When writing a CGM paper:

1. Do not stop at reporting “Dexcom G6, TIR, SPSS.”
2. Report device firmware, data extraction pathway, preprocessing rules, missingness handling, and software versions.
3. Provide a **machine-readable supplement** (JSON or CSV) alongside your manuscript.

By embedding this metadata standard in CGM research papers, you make your work more reproducible, more trustworthy, and more useful for the next generation of clinical research, AI/ML development, and policy-making.

Great — here’s a **journal editor and peer reviewer–focused introduction**. It frames the CGM metadata standard as a tool for editorial policy, review efficiency, and scientific credibility.

# Editorial and Peer Review Introduction to CGM Metadata Standards

## Why Metadata Standards Matter for Journals

Continuous Glucose Monitoring (CGM) has become central to diabetes research and clinical trials, yet reporting practices remain inconsistent. Manuscripts often omit critical details about device versions, preprocessing pipelines, or handling of missing data. These omissions undermine **reproducibility**, weaken **meta-analysis quality**, and reduce the credibility of published findings.

Journals and reviewers are uniquely positioned to solve this problem by requiring structured metadata alongside manuscripts. By adopting the CGM metadata standard, editors can ensure that every accepted paper is transparent, reproducible, and aligned with FAIR principles.

## What Editors and Reviewers Should Expect

The CGM metadata standard provides a **checklist and machine-readable schema** that authors must complete. It covers six domains:

1. **Study Information**
   Identifiers, design type, outcomes, ethical approvals.
   → Ensures studies are uniquely citable and ethically transparent.

2. **Device Information**
   Manufacturer, model, firmware, calibration method, wear adherence, adjunct devices.
   → Prevents ambiguity that could compromise reproducibility or device comparisons.

3. **Data Handling and Provenance**
   Source of data (device vs. cloud), extraction method, preprocessing rules, missingness handling, and provenance tracking.
   → Clarifies exactly how raw CGM signals became the analysis dataset.

4. **Analytics**
   Tools, versions, packages, metric definitions, and code availability.
   → Ensures statistical and computational reproducibility.

5. **Population**
   Demographics, diabetes type/duration, HbA1c, therapies, comorbidities.
   → Provides context for generalizability and meta-analysis.

6. **Transparency / FAIR Principles**
   Data dictionary, dataset access, and explicit FAIR declaration.
   → Ensures compliance with modern open science and reproducibility standards.

## How Editors Can Enforce the Standard

* **Require metadata supplements**: Manuscripts should include either JSON or CSV metadata files, validated against the schema.
* **Integrate schema validation**: Editorial systems can automatically check whether metadata are complete before peer review.
* **Encourage machine-readable supplements**: Reviewers can focus on scientific merit rather than chasing missing methodological details.
* **Adopt as policy**: Position metadata requirements in author guidelines alongside CONSORT, PRISMA, or EQUATOR expectations.

## How Peer Reviewers Can Use the Standard

* **Quickly assess completeness**: A well-structured metadata supplement makes it immediately clear if critical methods are missing.
* **Check reproducibility**: Reviewers can verify preprocessing rules, missingness thresholds, and metric definitions.
* **Identify red flags**: Vague statements (“data were cleaned”) are no longer acceptable if metadata fields are empty or incomplete.
* **Provide consistent feedback**: Instead of ad hoc requests, reviewers can reference unmet metadata requirements.

## Benefits for Journals

* **Improved credibility**: Standardized metadata demonstrates a commitment to rigor and reproducibility.
* **Faster reviews**: Metadata files reduce time wasted asking authors for clarifications.
* **Enhanced impact**: Well-described datasets are more likely to be reused, cited, and included in meta-analyses.
* **Regulatory relevance**: Structured metadata aligns publications with standards used by regulators, increasing translational value.

## Next Steps for Editorial Boards

* Add CGM metadata schema compliance to your “Instructions for Authors.”
* Provide authors with the **JSON Schema**, **CSV template**, and **example files**.
* Require a machine-readable metadata file as part of submission.
* Train reviewers to use the metadata checklist as part of their evaluation.

**In summary**:
Editors and reviewers have an opportunity to raise the standard of CGM research reporting. By requiring structured metadata, journals can ensure that every CGM paper is reproducible, transparent, and future-proof. This is not an optional enhancement—it is a core investment in the credibility and long-term impact of diabetes research.

# Introduction to JSON, JSON Schema, and CGM Metadata Standards for Research Papers

## 1. What is JSON?

**JavaScript Object Notation (JSON)** is a lightweight, human-readable, machine-parseable data format widely used for data exchange across systems.

* It stores information as **key–value pairs**, similar to a dictionary or map.
* It is language-agnostic: although it comes from JavaScript, every modern programming language can parse and generate JSON.
* Example:

```json
{
  "name": "Dexcom G6",
  "firmware": "v1.8.3",
  "calibration": "factory"
}
```

This snippet describes a CGM device with three attributes: its model, firmware version, and calibration method.

In research, JSON is valuable because it provides **structured, machine-readable metadata** that can travel alongside datasets, ensuring clarity and reproducibility.

## 2. What is JSON Schema?

**JSON Schema** is a specification that defines the *rules* a JSON file must follow. Think of it as a **contract or blueprint** for data.

* It specifies required fields, allowed values, data types, and constraints.
* It ensures consistency across datasets and enforces a standard.
* For example, a JSON Schema can enforce that:

  * Every study must have a title, identifier, and date.
  * A CGM `calibration` field must be one of `"factory"`, `"fingerstick"`, or `"mixed"`.
  * Percent values must be between 0 and 100.

This guarantees that every CGM research paper using the schema reports metadata in a consistent way—making automation, comparison, and reproducibility feasible.

## 3. What We Created for CGM Metadata

To address the lack of standardized reporting in continuous glucose monitoring (CGM) research, we drafted:

1. **A JSON Schema (`cgm-metadata.schema.json`)**

   * Defines the structure and constraints of CGM metadata.
   * Includes categories: study design, device, data handling, analytics, population, and transparency.
   * Example rules:

     * `device.manufacturer` must be one of Dexcom, Abbott, Medtronic, etc.
     * `population.n` must be an integer greater than 0.
     * `data_handling.missingness.handling` must specify how missing values were treated.

2. **An Example JSON File (`cgm-metadata.example.json`)**

   * A filled-out instance of the schema, showing what standardized metadata might look like in practice.
   * Mirrors a hypothetical study using a Dexcom G6 with specific preprocessing and analysis steps.
   * This serves as a **worked example** for authors and reviewers.

3. **A CSV Template (`cgm-metadata-template.csv`)**

   * Spreadsheet-friendly version of the schema headers.
   * Lets researchers fill out metadata in Excel or Google Sheets.
   * Contains structured columns like `device.model`, `analytics.toolchain.language`, `population.age.mean`, etc.

4. **An Example CSV (`cgm-metadata-example.csv`)**

   * A pre-populated example row that matches the JSON example.
   * Demonstrates how to complete the CSV template for a real study.

## 4. Why This Matters for CGM Research

Most CGM studies today report only fragments of essential metadata—make/model and summary metrics—while omitting critical details about extraction, preprocessing, or missingness handling. This makes studies difficult to reproduce or compare.

By introducing JSON Schema and CSV templates:

* **For researchers**: You have a checklist to ensure you are reporting everything journals, regulators, and reviewers expect.
* **For developers**: You can build automated tools that validate metadata against the schema, generate tables for papers, and integrate into FAIR repositories.
* **For journals**: You can enforce reporting rigor by requiring JSON or CSV supplements validated against the schema before acceptance.
* **For meta-analysts and AI/ML developers**: You gain structured, harmonized metadata for large-scale re-analysis and model development.

## 5. How to Use These Resources

* **Authors**: Complete either the CSV template or the JSON example for each study, attach as supplemental material, and include a metadata table in the manuscript.
* **Reviewers**: Validate author-submitted metadata against the JSON Schema (automated validation tools exist).
* **Journals**: Require submission of machine-readable metadata alongside manuscripts.
* **Repositories**: Index CGM datasets and their metadata in a FAIR-compliant manner to enable reuse.

## 6. Future Directions

* Iterative refinement: This schema should be treated as a **living document** that evolves as devices, software, and analysis methods change.
* Integration with standards: Mapping schema fields to FHIR, HL7, and ISO standards will increase regulatory relevance.
* Automated compliance: In the future, manuscript submission systems could automatically reject metadata that doesn’t validate against the schema.

**In summary:**

* **JSON** is the structured data container.
* **JSON Schema** is the rulebook.
* **Our JSON and CSV examples** are practical tools for enforcing transparency and reproducibility in CGM research.

By adopting these standards, the CGM research community can move from narrative descriptions toward structured, interoperable, machine-readable metadata—an essential step for reproducibility, FAIR data sharing, and equitable progress in diabetes research.

