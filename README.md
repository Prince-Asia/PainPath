# PainPath — SMART Patient App


PainPath is a patient-facing SMART on FHIR R4 demonstration app. A patient signs in through the SMART Health IT sandbox and can review selected information, record pain experiences, and prepare information to share with a healthcare provider.


## What the app does


- Reads the authorized FHIR Patient resource and displays basic patient information.

- Captures patient-reported pain severity using a 0–10 pain scale, along with pain location, symptoms, possible triggers, daily impact, relief measures, and additional notes.

- Saves and retrieves daily pain and discomfort assessments as FHIR QuestionnaireResponse resources.

- Organizes saved assessments into a symptom history, including assessment counts, average and highest pain levels, and frequently reported triggers.

- Generates a plain-language provider report from saved patient-reported assessments, with options to preview, copy, download, and save the report as a FHIR DocumentReference for later retrieval.

- Creates a FHIR document Bundle containing the Patient resource and saved pain assessments, with an encrypted SMART Health Link and QR code for sharing through the demonstration hosting service.


## Project files
| File | Purpose |
| --- | --- |
| `index.html` | Patient record, pain assessment journal, provider report, and IPS/SMART Health Link workflow. |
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

```launch/patient openid fhirUser patient/Patient.read patient/QuestionnaireResponse.read patient/QuestionnaireResponse.write patient/DocumentReference.read patient/DocumentReference.write```   

These permissions allow PainPath to read the authorized Patient resource, save and retrieve pain assessments using FHIR QuestionnaireResponse resources, and save and retrieve provider reports using FHIR DocumentReference resources.

## Important demonstration limitations


- Use synthetic sandbox data only. Do not enter real patient information or protected health information into this demonstration app.

- The app displays basic patient information and patient-reported pain assessments; it does not represent a complete medical record.

- Provider reports organize patient-entered information to support healthcare discussions. They do not establish a diagnosis or replace clinical evaluation.

- The FHIR document Bundle is an IPS-style demonstration containing the Patient resource and selected PainPath assessment resources. It should not be represented as a fully validated or production-certified IPS implementation.

- The SMART Health Link is hosted through a demonstration service. Treat the generated link as sensitive and share it only in a controlled demonstration.

- The app is a browser-based public client. No client secret should be placed in its HTML or JavaScript.
