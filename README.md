# PainPath — SMART Patient App

**Live App:** https://prince-asia.github.io/PainPath/  
**GitHub Repository:** https://github.com/Prince-Asia/PainPath  
**Starting URL:** https://prince-asia.github.io/PainPath/launch.html

PainPath is a patient-facing application that helps people keep track of their pain experiences and organize information before a healthcare appointment.

It connects to a healthcare information system through SMART on FHIR. Patients can review selected health information, record and save pain assessments, review their history, and prepare information to share with healthcare providers.

## Launch Instructions

Follow these steps to open PainPath:

1. Open the [PainPath launch page](https://prince-asia.github.io/PainPath/launch.html).
2. Use the SMART Health IT R4 sandbox provided by the launch page.
3. Start a standalone patient launch.
4. Follow the sandbox sign-in instructions.
5. Review the permissions requested by PainPath and select **Approve**.
6. After authorization, the browser returns to PainPath.

**What a successful launch looks like:** PainPath opens and displays information for the authorized sandbox patient. You can then enter and save a pain assessment to test the application.

The sandbox uses synthetic patient information. No real patient account or patient information is required.

## Requirement 1 – Working App and Clear Purpose

PainPath was created to help patients organize and communicate their pain experiences instead of having to remember every detail during a healthcare appointment.

The intended users are patients who want to keep track of their pain and prepare information to discuss with their healthcare providers.

Patients can use PainPath to:

- Sign in securely through SMART on FHIR.
- View their authorized patient information.
- Record pain severity using a 0–10 scale.
- Document pain location, symptoms, possible triggers, impact, and relief.
- Save and review previous pain assessments.
- View a summary of their reported pain history.
- Create, save, and retrieve provider reports.
- Prepare a patient summary and demonstrate sharing it through a SMART Health Link and QR code.

PainPath goes beyond a basic patient record viewer. It adds a pain assessment and history feature, a summary of patient-reported information, provider reports, and an information-sharing workflow.

## Requirement 2 – FHIR Data Retrieval and Use

PainPath connects to the **SMART Health IT R4 sandbox**. FHIR is a standard that allows different healthcare applications to exchange health information in a consistent format.

PainPath uses three types of FHIR records:

| FHIR Resource | What It Contains | How PainPath Uses It |
|---|---|---|
| Patient | Basic patient information. | Displays information for the authorized patient. |
| QuestionnaireResponse | Answers submitted through a form or questionnaire. | Saves and retrieves the patient's pain assessments. |
| DocumentReference | Information about a saved document or report. | Finds and retrieves provider reports saved by PainPath. |

### How PainPath retrieves and uses the information

**Patient information**

PainPath uses the SMART client library to retrieve the Patient record for the patient who signed in. The application uses this information to display the patient's basic details.

The patient record is retrieved using:

`client.patient.read()`

**Pain assessments**

When a patient saves a pain assessment, PainPath creates a FHIR QuestionnaireResponse record. When the patient returns, PainPath searches for previously saved assessments belonging to that same patient.

Example search:

`GET QuestionnaireResponse?subject=Patient/{id}&_sort=-authored&_count=100`

PainPath uses the returned assessments to display the patient's history and calculate summary information, including the number of assessments, average pain level, highest reported pain level, and frequently reported triggers.

**Provider reports**

PainPath saves provider reports and uses DocumentReference records to find them again.

Example search:

`GET DocumentReference?subject=Patient/{id}&_count=100`

The patient relationship is important: PainPath searches for records associated with the authorized patient's FHIR ID rather than displaying records belonging to another patient.

PainPath currently uses patient-entered pain assessments rather than retrieving Observation resources. Its pain history is based on information the patient enters and saves.

## Requirement 3 – SMART Workflow and Settings

SMART on FHIR provides a secure way for an application like PainPath to connect to a healthcare information system.

PainPath uses the `fhirclient` JavaScript library, version 3.0.2, to manage the SMART sign-in process and communicate with the FHIR server.

### SMART settings

| Setting | PainPath Configuration |
|---|---|
| Launch type | Standalone patient launch |
| FHIR version | R4 |
| FHIR server | SMART Health IT R4 sandbox |
| FHIR server address (`iss`) | Supplied by the selected sandbox through the launch page |
| Client ID | `my_web_app` |
| Redirect URI | `https://prince-asia.github.io/PainPath/index.html` |
| Client type | Public browser application |
| Authorization method | Authorization code workflow |

### Understanding the settings

**Launch type — Standalone patient launch**

PainPath starts from its own launch page rather than being opened from inside a healthcare provider's electronic health record system.

The launch page connects to the selected sandbox and starts the patient sign-in process. The sandbox provides the server information and patient context needed for the launch.

**FHIR server address (`iss`)**

The `iss` value identifies the FHIR server PainPath will connect to. The launch page supplies this address when authorization begins.

The SMART client library uses the server's SMART configuration information to find the appropriate authorization and token services.

**Client ID**

The Client ID, `my_web_app`, identifies PainPath to the SMART server.

It is not a password, client secret, or access token. PainPath is a public browser application and does not use an embedded client secret.

**Scopes — Requested permissions**

Scopes tell the SMART server what information PainPath needs permission to access.

| Requested Scope | Why PainPath Needs It |
|---|---|
| `launch/patient` | Starts a patient-based launch and provides the selected patient's context. |
| `openid` | Supports user sign-in and identity verification. |
| `fhirUser` | Requests the identity of the signed-in user when supported by the server. |
| `patient/Patient.read` | Allows PainPath to read patient information. |
| `patient/QuestionnaireResponse.read` | Allows PainPath to retrieve saved pain assessments. |
| `patient/QuestionnaireResponse.write` | Allows PainPath to save new pain assessments. |
| `patient/DocumentReference.read` | Allows PainPath to retrieve saved provider reports. |
| `patient/DocumentReference.write` | Allows PainPath to save provider reports. |

The permissions displayed during sign-in are the permissions being requested. The permissions actually granted depend on the sandbox and the patient's approval. PainPath can only make requests allowed by the granted permissions.

**Redirect URI**

After the patient signs in and approves the requested permissions, the browser returns to:

`https://prince-asia.github.io/PainPath/index.html`

This is the page where PainPath completes the sign-in process. The redirect address must match the address configured for the application in the SMART server.

### Starting authorization — `FHIR.oauth2.authorize()`

PainPath starts authorization from its launch page using `FHIR.oauth2.authorize()`.

This function sends the patient to the SMART authorization service. It provides the Client ID, requested permissions, redirect address, and selected FHIR server address.

The patient signs in and reviews the permissions before approving access.

### Completing authorization — `FHIR.oauth2.ready()`

When the browser returns to `index.html`, PainPath uses `FHIR.oauth2.ready()` to complete the authorization process.

The SMART client library handles the authorization response and obtains an access token through the authorization-code workflow.

An **authorization code** is a temporary code returned after the patient approves access. The application exchanges that code through the SMART client library to obtain an **access token**.

The access token acts like a temporary pass. PainPath uses it when requesting or saving information on the FHIR server. The server checks the token and the granted permissions before allowing access.

Once the connection is ready, PainPath can retrieve the authorized Patient record, find saved assessments, and save new information.

The two functions work together: `FHIR.oauth2.authorize()` starts the sign-in process, and `FHIR.oauth2.ready()` completes it so PainPath can make authorized FHIR requests.

### PainPath workflow

The diagram shows the patient's journey from opening the app to sharing a patient summary.

```mermaid
flowchart TD
    A[Patient] --> B[Open PainPath Launch Page]
    B --> C[SMART Health IT Sign-In]
    C --> D[Review and Approve Permissions]
    D --> E[Return to PainPath]
    E --> F[Authorized Connection to FHIR Server]
    F --> G[View Patient Information]
    F --> H[Save and Review Pain Assessments]
    F --> I[Save and Retrieve Provider Reports]
    G --> J[Prepare Patient Summary]
    H --> J
    I --> J
    J --> K[Encrypted Sharing]
    K --> L[SMART Health Link and QR Code]
```

## Requirement 4 – Accurate and Understandable Information

PainPath displays information retrieved from the FHIR server along with pain assessments entered by the patient.

The application distinguishes between patient-reported information and verified clinical information. For example, symptoms and possible triggers entered by a patient are presented as patient-reported details, not as confirmed medical findings.

PainPath displays only the information available through the selected sandbox patient and the permissions granted during sign-in. It does not represent a complete medical record.

If the server has no saved pain assessments or reports, there will be no saved entries to display. This does not mean the patient has no pain or other medical conditions.

If a FHIR request fails, the requested information may not load or save. PainPath does not treat missing information as proof that a condition or symptom is absent.

Provider reports are intended to help patients organize information for healthcare discussions. They are not diagnoses or treatment recommendations.

## Requirement 5 – Responsible Development

**Synthetic data**

PainPath was developed and tested using the SMART Health IT R4 sandbox, which provides synthetic patient information. The application does not use real patient records.

**Protecting passwords, tokens, and secrets**

PainPath is a public browser-based application. It does not contain an embedded client secret or hard-coded patient password.

The SMART client library manages the authorization process and access-token handling. Access tokens are generated during the sign-in process and are not intentionally placed in the public GitHub source code or README.

Passwords, access tokens, and other private credentials should not be included in the repository or demonstration recording.

**Current limitations**

- PainPath is an educational demonstration, not a production clinical application.
- Its pain history is based on information entered and saved by the patient.
- It does not currently retrieve Observation records or represent the patient's complete medical record.
- The application depends on the sandbox and its available resources and permissions.
- The sharing feature uses an external demonstration service and is not intended for real patient information.

## Requirement 6 – Kill the Clipboard (Optional)

PainPath includes a feature called **Kill the Clipboard**. It demonstrates how patients can organize information they have already entered and share it digitally instead of repeatedly writing down the same information for different healthcare appointments.

### What information does it use?

PainPath prepares a patient summary using patient information and saved pain assessments. The FHIR document Bundle includes:

- A Composition resource describing the patient summary.
- The Patient resource.
- The patient's saved QuestionnaireResponse records.

The Composition uses LOINC code `60591-5`, which identifies a patient summary document. This is a demonstration summary and is not a validated International Patient Summary (IPS) implementation.

### How does sharing work?

1. PainPath gathers the patient information and saved pain assessments.
2. It prepares a FHIR document Bundle containing the summary and related records.
3. The document is encrypted using AES-256-GCM.
4. The encrypted information is sent to an external demonstration sharing service.
5. PainPath generates a SMART Health Link and QR code.
6. A recipient can open the generated link or scan the QR code using the demonstration viewer to access the shared information.

This feature demonstrates how information already entered by a patient can be prepared for digital sharing rather than manually collected again.

### What works and what is limited?

The demonstration creates the patient summary, encrypts the information, sends it to the sharing service, and generates a SMART Health Link and QR code.

The sharing workflow depends on the external demonstration service and viewer. It is not a production health information exchange and must not be used to share real patient information.
