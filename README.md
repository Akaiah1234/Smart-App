# EquiMetrics

**Clinical Outcomes, Population Health & Health Equity Analytics**

[Open EquiMetrics](https://akaiah1234.github.io/Smart-App/)

## Project overview

EquiMetrics is a clinician-facing, FHIR-enabled educational prototype designed to explore how structured healthcare data can support the monitoring of patient outcomes, evaluation of clinical performance, identification of potential disparities across diverse populations, and development of measurable indicators of equitable care.

As a Health Informatics and Information Management student at the University of Central Florida, I am interested in using healthcare data to improve clinical performance, patient outcomes, quality of healthcare delivery, and organizational accountability.

## How to use the application

1. Open the published EquiMetrics link in a fresh browser window. It starts the SMART Health IT R4 simulator using **Provider EHR Launch**, not a standalone patient launch.
2. Complete the simulated clinician sign-in and authorization. The public entry preselects a fictional EHR-context patient so the clinician is not asked to select one. The clinician still signs in, and the preselected patient is not used in the analytics dataset. Other simulator configurations may ask for patient selection.
3. EquiMetrics checks the clinician's SMART access token and Practitioner identity, then attempts a read-only FHIR Practitioner request. The dashboard identifies whether that read was verified.
4. Explore the single synthetic population dashboard. Choose a condition, outcome measure, reporting period, demographic comparison and demographic group. Search the patient directory and open an individual synthetic patient record.

The displayed patient population is entirely fictional, locally generated, and not retrieved from the EHR. There is no separate live-data mode. If authorization fails, the app remains signed out; it does not automatically display patient records. The simulator is for educational use only.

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

The synthetic records use FHIR R4-style resource objects and patient references. The clinician sign-in uses the SMART on FHIR JavaScript client and the SMART Health IT R4 sandbox. The only FHIR API read used by this prototype is a Practitioner read for connection verification.

| Resource | Use |
| --- | --- |
| Patient | Patient identification, birth date, administrative gender, race and ethnicity extension structures |
| Condition | Documented conditions and cohort membership |
| Observation | Measurements, dates, quantities, units, longitudinal trends |
| Practitioner | Authenticated practitioner identity used to verify a read-only FHIR connection |
| Encounter | Synthetic outpatient encounter history |
| MedicationRequest | Synthetic medication records |
| AllergyIntolerance, Immunization | Optional sections; no live patient resources are retrieved |

The app's root link starts a simulated provider EHR launch using the launch context generated by the SMART Launcher. The EHR launch endpoint is `launch.html`; an EHR or simulator supplies `iss` and `launch`. The launch requests `launch openid fhirUser user/Practitioner.read` and calls `FHIR.oauth2.authorize()`. After redirect to `index.html`, `FHIR.oauth2.ready()` obtains the authorized SMART client. The app checks for a Practitioner identity and an access token, and requests `Practitioner/{id}` to verify the FHIR connection. Patient, Condition, Observation and other patient resources in the dashboard are generated locally, not downloaded from the server.

The clinician identity check and API connection status are independent of the synthetic population. A failed or unverified Practitioner read is reported honestly; a rejected or missing OAuth authorization prevents the dashboard from opening. This simulates the EHR launch workflow, but it is not deployed in a production EHR. The public static source contains the synthetic data generator; the sign-in is an educational workflow gate, not a production security boundary.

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

The application uses HTML, CSS, vanilla JavaScript, SVG charts, and the SMART FHIR JavaScript client. No custom backend or build step is necessary. The synthetic dataset is generated after successful SMART authorization; the SMART JavaScript client performs authorization and the clinician FHIR verification request.

| File | Purpose |
| --- | --- |
| `index.html` | Main interface, resource generation, measurement normalization, filters, analytics and individual records |
| `launch.html` | Provider EHR launch configuration and SMART authorization |
| `launch/launch.html` | Compatibility redirect to the same clinician EHR launch |
| `health.html` | Static hosting check |
| `.nojekyll` | Static GitHub Pages delivery |
| `README.md` | Project documentation |

## Deployment and checks

Deploy from `main`, repository root, in GitHub Pages. Open the published URL in a fresh browser window to check public access. For local preview, serve the repository on a loopback-only HTTP server (e.g., `python3 -m http.server 8765 --bind 127.0.0.1`); use the published application to verify the sandbox callback.

The updated code was tested locally with JavaScript syntax checks and simulated DOM/FHIR clients: default EHR launch redirect, clinician SMART callback, token and identity checks, Practitioner read, failed authorization and sign-out, all five cohort counts, four demographic dimensions, patient search and pagination, patient record navigation and neutral weight trends. The published application was also tested in the SMART Health IT simulator with a single fictional patient preselected: practitioner login, FHIR Practitioner retrieval, direct dashboard return without the patient picker, and opening an individual synthetic record all succeeded.

To initiate a launch directly from the official simulator, select Provider EHR Launch, FHIR R4, leave the provider selection empty, select one fictional patient to avoid the patient picker, and use the app launch URL `https://akaiah1234.github.io/Smart-App/launch.html`.

## Privacy, limitations and responsible use

- EquiMetrics is an educational prototype, not clinical decision support or a production EHR application.
- All local records are fictional, and the application should only be connected to the designated test sandbox.
- The previous starter application's externally hosted SMART Health Link upload is not enabled in this version.
- Synthetic patient records and sandbox verification remain separate; generated observations are not sent to a FHIR server.
- SMART sign-in and Practitioner verification depend on sandbox service availability and granted permissions. The synthetic analytics demonstrate potential capabilities, not live clinical outcomes.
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
