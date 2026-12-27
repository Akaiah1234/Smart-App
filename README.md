# EquiMetrics

**Clinical Outcomes, Population Health & Health Equity Analytics**

[Open EquiMetrics](https://akaiah1234.github.io/Smart-App/)

## Launch instructions

1. Open [the deployed application](https://akaiah1234.github.io/Smart-App/) in a fresh browser window (or an incognito/private window).
2. The app starts the SMART Health IT R4 simulator in **Provider EHR Launch** mode. Its public launch configuration preselects one fictional patient, but leaves the practitioner selection open. Select a test practitioner and complete the simulator's sign-in and consent prompts. This is a demonstration login; never enter a real EHR password or real patient information.
3. After authorization, the simulator redirects back to the application. A successful clinician sign-in should display the Clinical Outcomes & Population Health dashboard, including the clinician connection status.
4. Explore the 250-patient generated synthetic population using disease, reporting period and demographic filters. The outcome selector initially reads **Select an outcome measure**; choose a measurement to display its trend, coverage and demographic outcomes. Before selection, disease prevalence and the patient directory remain available. Choose a trend to filter the longitudinal chart, trend counts, demographic comparisons and generated patient list. The filter displays the number of matching eligible patients; select All trends to restore the eligible cohort, or clear the outcome measure to browse all patients matching other filters. Search the directory by fictional patient name or ID and open an individual record.
5. Scroll to the **Patient directory (250)**. The authorized sandbox patient appears first in the same directory with the label **FHIR sandbox · synthetic**, when retrieval succeeds. Click **Open record** to view the returned patient identity, conditions, observations, medication requests, allergies, encounters and immunizations in the same record layout. This one sandbox patient is outside the 250 generated records and population filters/counts. A missing context, denied request, or empty/partial result is labelled instead of being replaced by generated data.

The default homepage starts the launcher automatically. No application secret or manual server entry is required. If starting from the [SMART Health IT Launcher](https://launch.smarthealthit.org/), choose Provider EHR Launch, FHIR R4, and one fictional patient (to avoid the patient picker); leave the practitioner unselected, and enter the following public launch URL:

| Public configuration | Value |
| --- | --- |
| App starting URL | https://akaiah1234.github.io/Smart-App/ |
| App EHR launch URL | https://akaiah1234.github.io/Smart-App/launch.html |
| FHIR sandbox base URL (issuer) | https://launch.smarthealthit.org/v/r4/fhir (simulator may provide a context-specific R4 URL) |
| Public sample client ID | `my_web_app` |
| OAuth redirect URI | https://akaiah1234.github.io/Smart-App/index.html |
| Requested SMART scopes | `launch openid fhirUser user/Practitioner.read patient/Patient.read patient/Condition.read patient/Observation.read patient/MedicationRequest.read patient/AllergyIntolerance.read patient/Encounter.read patient/Immunization.read` |

Only the designated test sandbox is allowed by the launch configuration. A production EHR connection is not supported.

## Requirement 1: Working app and clear purpose

EquiMetrics is a clinician-facing, FHIR-enabled educational prototype designed to illustrate how structured healthcare data can support monitoring patient outcomes, clinical performance, potential disparities across populations, and measurable indicators of equitable care.

As a Health Informatics and Information Management student at the University of Central Florida, I am interested in using healthcare data to improve clinical performance, patient outcomes, healthcare delivery, and organizational accountability.

The starter application focused on a patient-facing individual record and sharing workflow. EquiMetrics extends that concept into a clinician-facing population health dashboard, with disease prevalence, longitudinal measurement trends, monitoring-data coverage, demographic comparisons, search, patient drill-down, and an authorized sandbox patient row integrated into the same patient directory. The app retains a single clinician dashboard rather than switching between multiple data modes.

| Feature | Description |
| --- | --- |
| Population health | Documented current disease prevalence using unique patient counts and a demographic denominator. |
| Longitudinal outcomes | Monthly medians and simplified directional measurement trends, narrowed to the selected trend subgroup. |
| Clinical performance | Monitoring-data coverage and potential documentation gaps, not validated quality measures. |
| Health equity | Median latest recorded values and counts across age, administrative gender, race and ethnicity. |
| Patient directory | Ten records per page, search by name/ID, selected-measure eligibility and trend filtering. |
| Individual records | Synthetic diagnoses, measurements, trends, results, care history and expandable additional sections. |
| Authorized sandbox record | Demographics, conditions, observations and available additional clinical records from a single authorized launch patient. Uses the existing patient-directory and individual-record views, but is excluded from population measures. |

The population contains 250 locally generated fictional adult patients in five mutually exclusive cohorts. Each has a unique, deterministic fictional name for realistic search and record review; names are generated locally and do not identify actual patients. This simplified cohort design does not represent actual disease prevalence or the possibility of multiple coexisting conditions in real healthcare populations.

| Condition | Patients | Example outcome measures |
| --- | ---: | --- |
| Hypertension | 60 | Systolic and diastolic blood pressure |
| Type 2 diabetes mellitus | 55 | HbA1c and blood glucose |
| Sickle cell disease | 45 | Pain score |
| Malignant neoplastic disease | 45 | Weight (neutral directional trends only) |
| Asthma | 45 | Forced expiratory volume in one second (FEV1) |
| **Total** | **250** | |

## Requirement 2: FHIR data retrieval and use

EquiMetrics uses the SMART Health IT R4 sandbox and the SMART FHIR JavaScript client. It obtains an authorized client through SMART and uses that client for the following read-only requests.

| FHIR resource | Request | How the response is used |
| --- | --- | --- |
| Practitioner | `Practitioner/{practitionerId}` | Verifies the clinician's FHIR identity and connection; displays whether retrieval succeeded. |
| Patient | `Patient/{patientId}` | Displays the name, ID, age calculated from birth date, gender and birth date of the authorized launch patient. |
| Condition | `Condition?patient={patientId}&_count=50` | Displays the diagnoses and recorded statuses returned for that patient. |
| Observation | `Observation?patient={patientId}&_count=50` | Displays measured values, components, units, dates and statuses returned for that patient. |
| MedicationRequest | `MedicationRequest?patient={patientId}&_count=50` | Displays returned medication orders, statuses and recorded dates; orders do not prove adherence. |
| AllergyIntolerance | `AllergyIntolerance?patient={patientId}&_count=50` | Displays returned allergy/intolerance entries and recorded statuses. |
| Encounter | `Encounter?patient={patientId}&_count=50` | Displays returned care encounters, statuses and periods. |
| Immunization | `Immunization?patient={patientId}&_count=50` | Displays returned vaccine records with statuses and dates, including not-done entries when returned. |

The response to a patient read is a Patient resource. The searches return FHIR search Bundles; the app extracts resources from their entries and checks the subject reference of Condition, Observation, MedicationRequest and Encounter resources and the patient reference of AllergyIntolerance and Immunization resources against the authorized Patient ID. It displays only matching resources. The patient ID comes from the SMART client's launch context, not from the local synthetic population or a hard-coded ID used for API requests. An unavailable or inconsistent patient context results in no patient requests.

The app presents returned clinical information through the existing patient directory and individual record layout, with a sandbox source label. It requests only the first page of up to 50 matches per resource type and indicates additional pages or excluded records. The sandbox record displays valid returned conditions and observations in the existing recent and earlier results tables, preserving observation statuses. Only finalized, amended or corrected compatible observations contribute to measurement cards and trends. Observation rows are ordered by recorded dates within the returned page, not across the entire record. The app is not a comprehensive view of the patient's health history. A resource with a missing or nonmatching patient reference is excluded. Additional clinical sections distinguish empty results from unavailable requests; an empty result does not prove there is no clinical history. Refuted or entered-in-error conditions and cancelled or entered-in-error observations are not displayed.

### Code to show in the demonstration

- `index.html`: `verifyPractitioner` for the clinician's authorized FHIR read.
- `ehrPatientId` and `loadEhrPatientContext` for the patient context and Patient read.
- `searchEhrPatientResources` for patient-specific clinical resource searches and Bundle processing; `ehrAdditionalRecords` processes the four additional clinical sections.
- `renderEhrDirectoryRow`, `showSummary` and `ehrObservationHistory` for rendering the retrieved patient in the common directory and individual record interface.
- `createSyntheticDataset(250)` for the separate locally generated population.

### Source distinction

The 250-patient population dashboard uses locally generated synthetic FHIR R4-style Patient, Condition, Observation, Encounter and MedicationRequest objects. Only the authorized sandbox patient (labelled in the patient directory) and Practitioner verification come from the authorized sandbox. The sandbox patient is not counted in population totals and is not used to calculate population analytics. Locally generated records are never uploaded to the sandbox. Both sources are fictional educational data.

The synthetic resources use SNOMED CT condition codes, LOINC observation codes, UCUM-style units and US Core demographic extension structures for illustrative interoperability. They have not undergone formal FHIR profile validation.

## Requirement 3: SMART workflow and settings

This is a simulated **Provider EHR Launch**, not a standalone patient launch. The homepage sends the browser to `launch.html`. For the public demonstration, the launch page provides the SMART simulator's generated configuration and designated sandbox issuer. For an EHR-initiated test launch, the page receives the issuer (`iss`) and launch handle (`launch`) through its URL. The preselected fictional patient prevents an extra patient picker; practitioner sign-in is still required.

The application uses `fhirclient` version 3.0.1, loaded from jsDelivr. See `launch.html` for the actual public client configuration and `index.html` for the callback and authorized requests.

| Mandatory component | Explanation |
| --- | --- |
| Launch type | Provider EHR Launch in the simulated environment; issuer and launch context arrive through the launch URL. |
| FHIR base URL (`iss`) | SMART Health IT R4 sandbox. The SDK discovers the authorization configuration through SMART discovery, including `.well-known/smart-configuration` (with supported metadata discovery). The launch page restricts the issuer to the designated simulator. |
| Client ID | `my_web_app` identifies this public sandbox client. It is not a password, client secret or access token. |
| Redirect URI | https://akaiah1234.github.io/Smart-App/index.html — the callback must match the authorization server's allowed redirect configuration. |
| Starting authorization | `window.FHIR.oauth2.authorize(options)` starts the browser redirect to the authorization endpoint with the launch context, requested permissions and callback. |
| Completing authorization | `window.FHIR.oauth2.ready()` handles the authorization response and obtains an authorized client. The SDK handles the authorization-code exchange and access token. The app checks the returned access token and Practitioner identity before initializing the dashboard. |
| Authorized FHIR requests | `client.request(...)` uses the authorized SMART client to make the read-only Practitioner and patient-context FHIR requests. |

### Requested scopes

| Scope | Why it is requested |
| --- | --- |
| `launch` | Request the context established by the EHR launch. |
| `openid` | Request OpenID Connect identity information. |
| `fhirUser` | Identify the authenticated FHIR user, here a Practitioner. |
| `user/Practitioner.read` | Read the authenticated Practitioner resource within the user's permissions. |
| `patient/Patient.read` | Read the selected launch patient's demographics. |
| `patient/Condition.read` | Read the selected launch patient's conditions. |
| `patient/Observation.read` | Read the selected launch patient's clinical measurements. |
| `patient/MedicationRequest.read` | Read the selected patient's medication orders. |
| `patient/AllergyIntolerance.read` | Read the selected patient's recorded allergies/intolerances. |
| `patient/Encounter.read` | Read the selected patient's encounter history. |
| `patient/Immunization.read` | Read the selected patient's recorded immunizations. |

These are fine-grained, read-only resource scopes in the simulator's supported SMART scope syntax. Requested permissions are not a guarantee of granted permissions. The authorization server can grant fewer or different scopes; the app uses the granted session, displays unsuccessful requests, and never retries a denied patient read through a broader or unauthenticated endpoint.

### Authorization sequence

1. The launcher supplies the FHIR issuer URL and launch handle.
2. The SDK starts authorization; the simulator authenticates the clinician and asks for consent when applicable.
3. The authorization server returns an authorization code to the registered callback URL.
4. The SDK exchanges the code for an access token and provides the authorized client.
5. The app verifies the Practitioner identity and retrieves the corresponding Practitioner resource.
6. The app initializes the synthetic dashboard and reads the authorized patient context; the Patient and six clinical resource requests are made through that same authorized client.

The app does not ask users for passwords directly or hard-code authorization codes or access tokens. The SMART library handles the protocol; code is available for the reviewer to inspect without revealing session credentials.

## Requirement 4: Accurate and understandable information

Population calculations use clearly labelled denominators, recorded measurements and compatible units. Individual local records show available dated results, clinical conditions, and additional history. The authorized sandbox patient uses the same individual record view, with a distinct source label and a notice about the limits of the returned information. The measurement selector waits for a clinician to select an outcome; trend filters, coverage and demographic outcome analysis do not assign results until a measure is chosen. Once a measure is selected, the patient trend filter narrows the longitudinal chart, trend counts and generated patient directory to the matching eligible patients. Demographic outcome comparisons use the same trend and disease selection across available demographic groups, even if a single demographic group is selected. Prevalence and monitoring-data coverage intentionally retain their full eligible denominators rather than conditioning those metrics on observed trend.

- **Documented current prevalence:** patients with a coded active/recurrent/relapsing condition divided by the selected demographic population. Not historical period prevalence.
- **Monitoring-data coverage:** eligible patients with at least one compatible dated observation during the reporting period divided by the eligible cohort.
- **Potential documentation gap:** eligible patients without a compatible dated observation in that period divided by the eligible cohort. This does not establish missed care.
- **Population trend:** monthly median of each contributing patient's latest compatible result for that month.
- **Individual directional trend:** at least four compatible dated readings are required. The first and latest three-reading medians are compared with a configured threshold. Labels describe changes in measurements, not clinical health status. Weight changes are labelled stable/changing, not proof of improving or declining cancer status. Changing (neutral) applies to measures without a defined favorable direction; choosing a trend that has no matching patients produces an explicit empty result, not an unchanged graph.
- **Demographic comparisons:** median latest recorded values with available-data counts. Small or incomplete groups may be unstable, and differences do not establish discrimination or causation.

Missing measurements, unknown values and unavailable allergy or immunization records are labelled as missing or unavailable. They are not interpreted as normal values, no allergies, or proof of missed treatment. A denied FHIR query is distinguished from a successful query returning zero records. The sandbox record is only a bounded, partial view of the returned data; it is not silently completed with generated data.

## Requirement 5: Responsible development

- **Synthetic data:** all local patients, measurements and encounters are fictional; the only remote server is the educational SMART Health IT R4 sandbox. The two data sources are labelled and are never mixed into one population calculation.
- **Secret protection:** the repository contains public sandbox configuration only. Access tokens and authorization codes are obtained at runtime through the SMART client, are not embedded in source code, and must not appear in screenshots or the submitted video. No client secret, real password or private API key is required or stored in this static application. The sign-out action clears this browser's local session storage and displayed records, then shows a signed-out confirmation with a link back to the practitioner login; it does not guarantee termination of the remote simulator login session. The normal initial visit automatically launches the SMART practitioner login, with no separate EquiMetrics login form.
- **Authorization:** the app requires SMART clinician authorization before opening the dashboard. Only patient-context reads and the Practitioner read are requested, without write permissions, broader retries or an open-server fallback. Invalid or expired authorization is reported. A denied clinical resource read is shown as unavailable.
- **Limitations:** this static educational prototype is not clinically validated, a production security boundary or a real EHR integration. The local population is an illustrative, nonrepresentative dataset. The authorized sandbox record is limited to one launch patient and bounded search responses; there is no multi-patient EHR population analysis. Local metrics are not validated care-quality measures, medications are not proof of adherence, and descriptive trends are not diagnostic or treatment recommendations.
- **Privacy:** do not enter or connect to real patient information. The previous starter app's external SMART Health Link hosting feature is not enabled. No patient resources are sent to a third-party sharing endpoint.

## Requirement 6: Not applicable

EquiMetrics is a clinician-facing application. It does not implement a patient-facing Kill the Clipboard workflow, IPS sharing, SMART Health Links or QR-based sharing.

## Implementation and verification

| File | Purpose |
| --- | --- |
| `index.html` | Main dashboard, authorized FHIR reads, display, synthetic resource generation, analytics and individual records. |
| `launch.html` | SMART EHR launch configuration and authorization. |
| `launch/launch.html` | Compatibility redirect to the root clinician launch page. |
| `health.html` | Static hosting check. |
| `.nojekyll` | GitHub Pages static file delivery. |
| `README.md` | Reviewer launch instructions and supporting explanations. |

The app uses HTML, CSS, JavaScript, SVG charts and the SMART FHIR client. It is served from the repository root on GitHub Pages. No custom server is required. The earlier published clinician-only workflow was verified with the real SMART sandbox (clinician sign-in, Practitioner read, population dashboard and patient directory). The authorized sandbox patient was observed in the previously deployed app. The additional four resource requests have not been verified against the live sandbox. The extended patient-context implementation passed local JavaScript and simulated SMART/FHIR tests for read-only patient-specific requests, resource identity and subject matching, missing/denied results, authorization expiry, sign-out, first-page limits, component values, integrated sandbox patient directory and common record viewer, outcome placeholder/selection, all five population cohorts, and preservation of the 250-patient analytics. Subsequent local simulated tests verified the trend selector on all five cohorts, including matching chart membership, directory rows, demographic denominators, empty states and unchanged prevalence/coverage denominators. Use a fresh sign-in after deployment so that the new scopes can be requested. Verify the new deployed version with the actual sandbox using the launch instructions above before recording; local mock tests do not establish live sandbox retrieval.

A future production implementation would need validated analytical definitions, full conformance and security review, appropriate clinical data authorization, comprehensive pagination, coverage and consent handling, and EHR integration testing.

## References

- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [SMART JS Client library — authorization API](https://docs.smarthealthit.org/client-js/api.html)
- [SMART JS Client library — authorized client requests](https://docs.smarthealthit.org/client-js/client.html)

## Author

**Akaiah Daniels**  
B.S. Health Informatics and Information Management student  
University of Central Florida

Developed as part of an HL7 FHIR educational program.
