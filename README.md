# EquiMetrics

**Clinical Outcomes, Population Health & Health Equity Analytics**

[Open EquiMetrics](https://akaiah1234.github.io/Smart-App/)

## Project overview

EquiMetrics is a clinician-facing, FHIR-enabled educational prototype designed to explore how structured healthcare data can support the monitoring of patient outcomes, evaluation of clinical performance, identification of potential disparities across diverse populations, and development of measurable indicators of equitable care.

As a Health Informatics and Information Management student at the University of Central Florida, I am interested in using healthcare data to improve clinical performance, patient outcomes, quality of healthcare delivery, and organizational accountability.

## How to use the application

The published application opens a populated fictional patient dashboard without requiring authentication. Choose a condition, outcome measure, reporting period, demographic comparison, and demographic group. Compare the population analytics, search the patient directory, and open a patient record.

Two optional SMART Health IT R4 sandbox launch paths are available:

- **Clinician SMART sign-in:** retrieves the explicitly linked patient cohort for an authenticated practitioner when the sandbox supports that search and makes records available.
- **Individual SMART sign-in:** requests patient-context permissions and loads the selected authorized patient's record independently of the clinician population search.

A failed or empty live connection is reported separately. The local fictional dataset is never mixed with live sandbox results. No real patient information should be used.

## Key features

| Feature | Description |
| --- | --- |
| Population health | Documented current disease prevalence, with unique patient counts and a selected demographic denominator. |
| Longitudinal outcomes | Monthly medians of the latest compatible observation per patient, plus directional patient-trend counts. |
| Clinical performance | Monitoring-data coverage and potential documentation gaps; not validated clinical quality measures. |
| Health equity | Median latest values and available-data counts across age, FHIR administrative gender, race, and ethnicity. |
| Patient directory | Ten records per page, name/ID search, and trend filtering without changing population-level measures. |
| Individual records | Diagnosed conditions, latest relevant clinical measurements, measurement summaries, longitudinal graphs, recent results, and expandable care history and earlier results. |

## Synthetic patient population

The app generates 250 fictional adult patients using a seeded random generator. The example cohorts are mutually exclusive in the synthetic dataset; actual healthcare populations may have multiple diagnoses.

| Condition | Patients | Primary measure(s) |
| --- | ---: | --- |
| Hypertension | 60 | Systolic and diastolic blood pressure |
| Type 2 diabetes mellitus | 55 | HbA1c and blood glucose |
| Sickle cell disease | 45 | Pain score |
| Malignant neoplastic disease | 45 | Weight (neutral directional trend only) |
| Asthma | 45 | Forced expiratory volume in one second (FEV1) |
| **Total** | **250** | |

The locally generated data include dated measurements with modest fluctuations and intentional monitoring-data gaps, fictional outpatient encounters, general heart-rate observations, and illustrative medication records for some patients. A medication record is not evidence of adherence or a recommendation to prescribe. The condition and demographic distributions are illustrative, not estimates of real-world disease prevalence. All values, encounters, and medication records are fictional and not clinically validated.

## FHIR and interoperability

The synthetic records use FHIR R4-style resource objects and patient references. The optional live launch uses the SMART on FHIR JavaScript client and the SMART Health IT R4 sandbox.

| Resource | Use |
| --- | --- |
| Patient | Patient identification, birth date, administrative gender, race and ethnicity extension structures |
| Condition | Documented conditions and cohort membership |
| Observation | Measurements, dates, quantities, units, longitudinal trends |
| Practitioner | Authenticated practitioner identity used for the clinician cohort search |
| Encounter | Available outpatient encounter history; generated in the fictional dataset |
| MedicationRequest | Available medication records; generated in the fictional dataset |
| AllergyIntolerance, Immunization | Additional records when returned by the individual-patient sandbox launch |

The clinician launch requests read scopes for Practitioner, Patient, Condition and Observation. It performs a `Patient?general-practitioner=Practitioner/<id>` search and retains only returned patients with an explicit matching practitioner reference. It then requests linked Condition and Observation records. It does not broaden the search to unrelated patients after an authorization failure or unsupported search.

The individual launch requests patient-context read scopes and loads the authorized patient directly. Missing or denied optional resource requests are displayed independently instead of preventing the entire patient record from opening. The legacy nested launch path leads to the same SMART patient workflow.

### Terminologies

- SNOMED CT condition codes support the five predefined disease cohorts.
- LOINC measurement codes support recognized observations, including blood pressure components.
- Compatible UCUM-style units are normalized for charts and quantitative comparisons.
- US Core race and ethnicity extension structures support demographic comparisons where available.

The educational prototype has not undergone formal FHIR profile validation, clinical validation, production security review, or EHR integration testing.

## Analytical methodology

- **Documented current prevalence:** patients with a coded active, recurrent or relapsing condition divided by the selected demographic population. This is a current snapshot, not historical period prevalence.
- **Monitoring-data coverage:** eligible patients with one or more compatible, dated observations in the selected reporting period divided by the eligible cohort.
- **Potential documentation gap:** eligible patients without a compatible, dated observation in the selected reporting period divided by the eligible cohort. Missing documentation does not establish missed care.
- **Population outcome trend:** monthly median of each contributing patient's latest compatible result for that month.
- **Individual directional classification:** requires at least four compatible dated readings and compares the medians of the first and latest three readings using a configured threshold. Labels are simplified directional descriptions. Weight changes are classified as stable or changing, never as evidence of improving or declining cancer status. Insufficient data are reported explicitly.
- **Demographic outcomes:** median of latest compatible recorded values among patients with data in each group, with group denominators. Small or incomplete groups may be unstable; differences require investigation and do not establish discrimination or causation.

## Implementation

The application uses HTML, CSS, vanilla JavaScript, SVG charts, and the SMART FHIR JavaScript client. No custom backend or build step is necessary. The fictional dashboard is independent of the external SMART library, which is requested when handling a SMART connection.

| File | Purpose |
| --- | --- |
| `index.html` | Main interface, resource generation, measurement normalization, filters, analytics and individual records |
| `launch.html` | Separate clinician and individual-patient SMART authorization configurations |
| `launch/launch.html` | Legacy patient launch entry that leads to the root SMART launch |
| `health.html` | Static hosting check |
| `.nojekyll` | Static GitHub Pages delivery |
| `README.md` | Project documentation |

## Deployment and checks

Deploy from `main`, repository root, in GitHub Pages. Open the published URL in a fresh browser window to check public access. For local preview, serve the repository on a loopback-only HTTP server (e.g., `python3 -m http.server 8765 --bind 127.0.0.1`); use the published application to verify the sandbox callback.

The updated code was tested locally with JavaScript syntax checks and simulated DOM/FHIR clients: default fictional startup, all five cohort counts, four demographic dimensions, patient search and pagination, patient record navigation, neutral weight trends, individual-patient context, optional-resource errors, cohort restriction, and authorization/client-loading failure recovery. These simulations do not constitute a full browser or live SMART authorization test. The real sandbox must be tested independently.

## Privacy, limitations and responsible use

- EquiMetrics is an educational prototype, not clinical decision support or a production EHR application.
- All local records are fictional, and the application should only be connected to the designated test sandbox.
- The previous starter application's externally hosted SMART Health Link upload is not enabled in this version.
- Synthetic and sandbox records remain separate; generated observations are not sent to a FHIR server.
- Available records depend on sandbox service availability, patient/practitioner associations, and granted scopes. No accessible record does not mean no care or no patient.
- Measurement changes do not establish disease progression, treatment effectiveness, or health status.
- Monitoring coverage measures available data rather than guideline adherence or validated care quality.
- Exact terminology mappings do not include clinical code hierarchy expansion.
- Equity comparisons are descriptive only and are not statistically representative.

## Future development

Explore clinically validated definitions, richer condition-specific measurements, additional encounter and follow-up resources, a validated interoperable EHR workflow, and additional accessibility improvements.

## References

- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [SMART JavaScript client API](https://docs.smarthealthit.org/client-js/api.html)
- [FHIR Client examples](https://docs.smarthealthit.org/client-js-examples/)

## Author

**Akaiah Daniels**  
B.S. Health Informatics and Information Management student  
University of Central Florida

Developed as part of an HL7 FHIR educational program.
