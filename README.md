# PainPath — SMART Patient App


PainPath is a patient-facing SMART on FHIR R4 demonstration app. A patient signs in through the SMART Health IT sandbox and can review selected information, record pain experiences, and prepare for a healthcare appointment.


## What the app does


- Reads the authorized FHIR Patient resource and displays basic patient information.

- Captures patient-reported pain severity using a 0–10 pain scale, along with pain location, symptoms, possible triggers, daily impact, relief measures, and additional notes.

- Saves and retrieves daily pain and discomfort assessments as FHIR QuestionnaireResponse resources.

- Saves appointment-preparation notes as separate FHIR `QuestionnaireResponse` resources, identified by their own questionnaire canonical URL so they are not mixed with daily pain assessments.

- Organizes saved assessments into a symptom history, including assessment counts, average and highest pain levels, and frequently reported triggers.

- Generates a plain-language provider report from saved patient-reported assessments, with options to preview, copy, download, and save the report as a FHIR DocumentReference for later retrieval.

- Creates a FHIR document Bundle containing the Patient resource and saved pain assessments, with an encrypted SMART Health Link and QR code for sharing through the demonstration hosting service.


## Project files
| File | Purpose |
| --- | --- |
| `index.html` | Patient record, assessment journal, appointment preparation, report, and IPS/SMART Health Link workflow. |
| `launch.html` | Starts the standalone SMART patient sign-in and requests the permissions used by the app. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Helps GitHub Pages serve project files as-is. |
| `README.md` | Project overview and setup instructions. |

## Publish with GitHub Pages


1. Keep the project files in the root of the `main` branch.

2. In the repository, open **Settings → Pages**.

3. Under **Build and deployment**, select **Deploy from a branch**, choose `main`, and select `/(root)`.

4. Open the published `launch.html` page and sign in as a patient in the SMART Health IT R4 sandbox.


For this repository, the expected pages are:


- App: `https://prince-asia.github.io/PainPath/`

- Patient sign-in: `https://prince-asia.github.io/PainPath/launch.html`

- Health check: `https://prince-asia.github.io/PainPath/health.html`


## SMART permissions


`launch.html` requests the following SMART scopes:


launch/patient openid fhirUser patient/Patient.read patient/QuestionnaireResponse.read patient/QuestionnaireResponse.write


These permissions support the Patient and Observation reads, plus reading and creating QuestionnaireResponse resources for pain assessments and appointment preparation.


## Important demonstration limitations


- Use synthetic sandbox data only. Do not enter real patient information or protected health information into this demonstration app.

- The app displays selected Observation types; it does not claim to display a complete medical record.

- The appointment-preparation QuestionnaireResponse uses a PainPath-specific canonical identifier to distinguish it from daily pain assessments. It is not a substitute for a formally published clinical Questionnaire definition.

- The IPS workflow creates an IPS-style document Bundle from the resources currently selected by the app. It should not be represented as a fully validated or production-certified IPS implementation.

- The SMART Health Link is hosted through a demonstration service. Treat the generated link as sensitive and share it only in a controlled demonstration.

- The app is a browser-based public client. No client secret should be placed in its HTML or JavaScript.
