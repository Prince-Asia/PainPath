# PainPath — SMART Patient App

**Live App:** https://prince-asia.github.io/PainPath/  
**GitHub Repository:** https://github.com/Prince-Asia/PainPath  
**Starting URL:** https://prince-asia.github.io/PainPath/launch.html

PainPath is a patient-facing application that helps people keep track of their pain experiences and organize information before a healthcare appointment.

Patients can use PainPath to review selected health information, record and save pain assessments, see patterns in their symptom history, prepare a PainPath Health Summary, and share their information through a SMART Health Link.

## Launch Instructions

Follow these steps to open PainPath:

1. Open the [PainPath launch page](https://prince-asia.github.io/PainPath/launch.html).
2. Use the SMART Health IT R4 sandbox provided by the launch page.
3. Start a standalone patient launch.
4. Follow the sandbox sign-in instructions.
5. Review the permissions requested by PainPath and select **Approve**.
6. After approval, the browser returns to PainPath.

**What a successful launch looks like:** PainPath opens and displays information for the authorized sandbox patient.

**Try it:** Enter a pain assessment, save it, and check the assessment history to confirm that it appears.

The sandbox uses synthetic patient information. No real patient account or patient information is required.

## Requirement 1 – Working App and Clear Purpose

PainPath was created to help patients organize and communicate their pain experiences instead of having to remember every detail during a healthcare appointment.

The intended users are patients who want to keep track of their pain and prepare information to discuss with their healthcare providers.

Patients can use PainPath to:

- Sign in securely through SMART on FHIR.
- View their authorized patient information.
- Record pain severity using a 0–10 scale.
- Document pain location, symptoms, possible triggers, impact on daily activities, and what seemed to help.
- Save and review previous pain assessments.
- View a summary of their reported pain history.
- Prepare, download, copy, and save a PainPath Health Summary.
- Retrieve previously saved health summaries.
- Create and share an organized patient summary through an encrypted SMART Health Link and QR code.

PainPath goes beyond a basic patient record viewer. It adds a daily pain assessment, a history of saved assessments, a summary of patient-reported information, and a way to prepare and share that information.

## Requirement 2 – FHIR Data Retrieval and Use

PainPath connects to the **SMART Health IT R4 sandbox**. FHIR is a standard that helps different healthcare applications share information in a consistent format.

PainPath uses three types of FHIR records:

| FHIR Resource | What It Contains | How PainPath Uses It |
|---|---|---|
| Patient | Basic patient information. | Displays information for the authorized patient. |
| QuestionnaireResponse | Answers submitted through a form or questionnaire. | Saves and retrieves the patient's pain assessments. |
| DocumentReference | Information about a saved document or report. | Finds and retrieves saved PainPath Health Summaries. |

### How PainPath uses the information

**Patient information**

When a patient signs in, PainPath retrieves their Patient record and displays their basic information, such as name, gender, and date of birth.

The application uses this function to retrieve the record:

`client.patient.read()`

**Daily pain assessments**

When a patient saves a pain assessment, PainPath saves it as a QuestionnaireResponse record. When the patient returns, PainPath looks for previously saved assessments belonging to that same patient.

Example request:

`GET QuestionnaireResponse?subject=Patient/{id}&_sort=-authored&_count=100`

PainPath uses the saved assessments to display the patient's history and calculate summary information, including the number of assessments, average pain level, highest reported pain level, and frequently noted triggers.

**PainPath Health Summaries**

PainPath saves health summaries and uses DocumentReference records to find them again.

Example request:

`GET DocumentReference?subject=Patient/{id}&_count=100`

This allows patients to retrieve previously saved summaries when they sign in again.

PainPath searches for records connected to the patient who signed in. This helps ensure that the app retrieves information belonging to the correct patient.

PainPath currently uses patient-entered pain assessments rather than retrieving Observation records. Its pain history is based on information the patient enters and saves.

## Requirement 3 – SMART Workflow and Settings

PainPath uses SMART on FHIR to connect to the SMART Health IT R4 sandbox.

When a patient opens PainPath, the launch page takes them to the sandbox sign-in screen. The patient signs in, reviews the permissions PainPath is requesting, and approves them.

After approval, the patient returns to PainPath. The app receives a temporary access pass, called an **access token**. This pass allows PainPath to retrieve and save information the patient approved.

PainPath uses a library called `fhirclient` (version 3.0.2) to handle the sign-in and connection process.

### PainPath settings

| Setting | PainPath Configuration |
|---|---|
| Launch type | Standalone patient launch. The patient opens PainPath directly. |
| FHIR server | SMART Health IT R4 sandbox. This is where the test patient information is stored. |
| FHIR server address (`iss`) | The address of the sandbox PainPath connects to. |
| Client ID | `my_web_app`. This identifies PainPath to the sandbox. |
| Redirect URI | `https://prince-asia.github.io/PainPath/index.html` |
| Client type | Public browser application. |
| Authorization method | Authorization code workflow. |

### What the settings mean

**Launch type**

PainPath uses a standalone patient launch. This means the patient opens PainPath directly rather than opening it from inside a healthcare provider's electronic health record system.

The launch page connects to the selected sandbox and begins the sign-in process.

**FHIR server address (`iss`)**

This is the address of the sandbox PainPath connects to. The launch page provides this address so PainPath knows where to request patient information.

**Client ID**

The Client ID, `my_web_app`, identifies PainPath to the sandbox. It is not a password or an access token. PainPath is a public browser application and does not use an embedded client secret.

**Scopes — Requested permissions**

Scopes are the permissions PainPath asks the patient to approve. Each one tells the sandbox what information PainPath needs to read or save.

| Requested Permission | Why PainPath Needs It |
|---|---|
| `launch/patient` | Starts PainPath with the selected patient's information. |
| `openid` | Supports patient sign-in. |
| `fhirUser` | Requests information identifying the signed-in user, when supported by the sandbox. |
| `patient/Patient.read` | Allows PainPath to read patient information. |
| `patient/QuestionnaireResponse.read` | Allows PainPath to retrieve saved pain assessments. |
| `patient/QuestionnaireResponse.write` | Allows PainPath to save new pain assessments. |
| `patient/DocumentReference.read` | Allows PainPath to retrieve saved health summaries. |
| `patient/DocumentReference.write` | Allows PainPath to save health summaries. |

The patient reviews and approves the requested permissions during sign-in. The sandbox determines which permissions are actually granted. PainPath can only use the permissions it receives.

**Redirect URI**

After the patient signs in and approves access, the browser returns to this PainPath page:

`https://prince-asia.github.io/PainPath/index.html`

This is where PainPath finishes signing in. The address must match the one configured for the application in the sandbox.

### Starting sign-in — `FHIR.oauth2.authorize()`

PainPath uses `FHIR.oauth2.authorize()` on its launch page to start the sign-in process.

This function sends the patient to the sandbox sign-in screen. It provides the Client ID, requested permissions, return address, and sandbox address.

The patient signs in and approves the requested permissions.

### Completing sign-in — `FHIR.oauth2.ready()`

After approval, the patient returns to PainPath. The application uses `FHIR.oauth2.ready()` to complete the connection.

The sandbox provides a temporary authorization code after the patient approves access. The SMART library uses that code to obtain an access token.

The access token acts like a temporary pass. PainPath uses it when asking the sandbox to retrieve or save information. The sandbox checks the pass and the approved permissions before allowing access.

Once the connection is ready, PainPath can retrieve patient information, find saved assessments, and save new information.

**In simple terms:** `FHIR.oauth2.authorize()` starts sign-in. `FHIR.oauth2.ready()` completes sign-in and prepares PainPath to use the information the patient approved.

### PainPath workflow

The diagram shows how PainPath and the SMART Health IT sandbox communicate during sign-in and when patient information is retrieved or saved.

```mermaid
sequenceDiagram
    actor Patient
    participant Browser as PainPath Launch Page
    participant Auth as SMART Authorization Server
    participant Token as SMART Token Service
    participant App as PainPath App
    participant FHIR as FHIR R4 Server

    Patient->>Browser: Open PainPath
    Browser->>Auth: Request authorization and permissions
    Auth->>Patient: Display sign-in and permission approval
    Patient->>Auth: Sign in and approve access
    Auth-->>Browser: Return authorization code
    Browser->>App: Redirect to index.html
    App->>Token: Exchange authorization code
    Token-->>App: Return access token and granted context

    App->>FHIR: Request authorized Patient information
    FHIR-->>App: Return Patient record

    App->>FHIR: Request saved pain assessments
    FHIR-->>App: Return QuestionnaireResponse records

    App->>FHIR: Save new pain assessment
    FHIR-->>App: Return save confirmation

    App->>FHIR: Request saved health summaries
    FHIR-->>App: Return DocumentReference records

    Patient->>App: Prepare PainPath Health Summary
    App->>App: Create and encrypt FHIR document
    App->>FHIR: Save summary when requested
    FHIR-->>App: Return save response

    App->>Patient: Generate SMART Health Link and QR code
    Patient->>Patient: Share link with intended recipient
```

## Requirement 4 – Accurate and Understandable Information

PainPath displays information retrieved from the sandbox along with pain assessments entered by the patient.

The application distinguishes between patient-reported information and verified clinical information. For example, symptoms and possible triggers entered by a patient are presented as patient-reported details, not as confirmed medical findings.

PainPath displays only the information available for the selected sandbox patient and the permissions granted during sign-in. It does not represent a complete medical record.

If the sandbox has no saved pain assessments or health summaries, there will be no saved entries to display. This does not mean the patient has no pain or other medical conditions.

If a request fails, the requested information may not load or save. Missing information is not treated as proof that a condition or symptom is absent.

The PainPath Health Summary is intended to help patients organize information for healthcare discussions. It is not a diagnosis or treatment recommendation.

## Requirement 5 – Responsible Development

**Synthetic data**

PainPath was developed and tested using the SMART Health IT R4 sandbox, which provides synthetic patient information. The application does not use real patient records.

**Protecting passwords, tokens, and secrets**

PainPath is a public browser-based application. It does not contain an embedded client secret or hard-coded patient password.

The SMART client library manages the sign-in process and access-token handling. Access tokens are generated during sign-in and are not intentionally placed in the public GitHub source code or README.

Passwords, access tokens, and other private credentials should not be included in the repository or demonstration recording.

**Current limitations**

- PainPath is an educational demonstration, not a production clinical application.
- Its pain history is based on information entered and saved by the patient.
- It does not currently retrieve Observation records or display the patient's complete medical record.
- The information available depends on the sandbox and the permissions granted.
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
2. It prepares a FHIR document containing the summary and related records.
3. The document is encrypted using AES-256-GCM.
4. The encrypted information is sent to an external demonstration sharing service.
5. PainPath generates a SMART Health Link and QR code.
6. A recipient can open the generated link or scan the QR code using the demonstration viewer to access the shared information.

This feature demonstrates how information already entered by a patient can be prepared for digital sharing rather than manually collected again.

### What works and what is limited?

The demonstration creates the patient summary, encrypts the information, sends it to the sharing service, and generates a SMART Health Link and QR code. The generated link can be opened in the demonstration viewer.

The sharing workflow depends on the external demonstration service and viewer. It is not a production health information exchange and must not be used to share real patient information.
