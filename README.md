# PainPath — SMART Patient App

**Live App:** https://prince-asia.github.io/PainPath/  
**GitHub Repository:** https://github.com/Prince-Asia/PainPath  
**Launch Page:** https://prince-asia.github.io/PainPath/launch.html

PainPath is a patient-facing application that helps people keep track of their pain experiences and organize information before a healthcare appointment. It uses SMART on FHIR to securely connect to a health information system, review selected patient information, save pain assessments, and prepare reports to share with healthcare providers.

## Requirement 1 – Working App and Clear Purpose

PainPath was created to give patients a simple way to document their pain experiences instead of having to remember every detail during a healthcare appointment.

Patients can use PainPath to:

- Sign in securely through the SMART Health IT sandbox.
- View their authorized patient information.
- Record and save pain assessments, including pain level, location, symptoms, and possible triggers.
- Review previously saved assessments and symptom history.
- Create, save, and retrieve reports for healthcare discussions.
- Prepare a patient summary and demonstrate sharing it through a SMART Health Link and QR code.

### How to open and test PainPath

1. Open the [PainPath launch page](https://prince-asia.github.io/PainPath/launch.html).
2. Sign in using the SMART Health IT R4 sandbox.
3. Review the requested permissions and select **Approve**.
4. After approval, PainPath opens and displays the authorized patient's information.

**Try it:** Enter a pain assessment, save it, and check the assessment history to confirm that it appears.

## Requirement 2 – FHIR Data Retrieval and Use

PainPath uses FHIR, a standard that allows healthcare applications to exchange health information in a consistent format.

The application works with three types of FHIR records:

| FHIR Record | What It Means | How PainPath Uses It |
|---|---|---|
| Patient | Basic patient information. | Displays the authorized patient's demographic information. |
| QuestionnaireResponse | Answers submitted through a questionnaire or form. | Saves and retrieves the patient's pain assessments. |
| DocumentReference | Information about a saved document or report. | Saves and retrieves provider reports. |

### Examples of how PainPath uses FHIR

**Getting patient information:** PainPath retrieves the patient record made available through the approved sign-in.

**Finding saved pain assessments:** PainPath searches for assessments connected to the authorized patient.

Example request: `GET QuestionnaireResponse?subject=Patient/{id}&_sort=-authored&_count=100`

**Saving a pain assessment:** When a patient submits an assessment, PainPath creates a new QuestionnaireResponse record on the FHIR server.

**Finding saved reports:** PainPath searches for reports connected to the authorized patient.

Example request: `GET DocumentReference?subject=Patient/{id}&_count=100`

PainPath also uses saved assessments to show a summary of the patient's pain history, including the number of assessments, average pain level, highest reported pain level, and frequently reported triggers.

PainPath currently uses patient-entered pain assessments rather than retrieving Observation records. This means the pain history shown in the app is based on information the patient has entered and saved.

## Requirement 3 – SMART Workflow and Settings

SMART on FHIR provides a secure way for an application like PainPath to connect to a healthcare information system.

When a patient opens PainPath, they are taken to a secure sign-in page. After signing in, they review and approve the information PainPath is requesting permission to use.

The SMART client library handles the sign-in process and securely returns the patient to PainPath. It also handles the exchange that gives the application a temporary access pass, called an **access token**. This pass allows PainPath to retrieve or save only the information covered by the permissions the patient approved.

### PainPath SMART settings

| Setting | Value |
|---|---|
| FHIR version | R4 |
| Launch type | Standalone patient launch |
| FHIR server | SMART Health IT R4 sandbox |
| Client ID | `my_web_app` |
| Redirect page | `index.html` |
| Client type | Public browser application |
| Authorization method | Authorization code workflow |

The launch page supplies the FHIR server address, known as the `iss` value. This tells PainPath which FHIR server to connect to.

### Requested SMART permissions

During sign-in, PainPath asks the patient to approve the following permissions. Each permission describes what information the application needs to access.

| Permission | What It Allows PainPath to Do |
|---|---|
| `launch/patient` | Open PainPath in the context of the selected patient. |
| `openid` | Support the patient's sign-in and identity verification. |
| `fhirUser` | Request the identity of the signed-in user when supported by the server. |
| `patient/Patient.read` | Read the patient's basic information. |
| `patient/QuestionnaireResponse.read` | Retrieve previously saved pain assessments. |
| `patient/QuestionnaireResponse.write` | Save new pain assessments. |
| `patient/DocumentReference.read` | Retrieve saved provider reports. |
| `patient/DocumentReference.write` | Save provider reports. |

PainPath uses the `fhirclient` JavaScript library (version 3.0.2) to manage the SMART connection and communicate with the FHIR server. Patients must approve the requested permissions before the application can use the authorized information.

### PainPath workflow

The diagram below shows how a patient moves from sign-in to using PainPath and preparing information to share.

```mermaid
flowchart TD
    A[Patient] --> B[Open PainPath Launch Page]
    B --> C[SMART Health IT Sign-In]
    C --> D[Review and Approve Permissions]
    D --> E[Return to PainPath]
    E --> F[Connect to FHIR Server]
    F --> G[View Patient Information]
    F --> H[Save and Review Pain Assessments]
    F --> I[Save and Retrieve Reports]
    G --> J[Prepare Patient Summary]
    H --> J
    I --> J
    J --> K[Encrypted Sharing]
    K --> L[SMART Health Link and QR Code]
```

## Requirement 4 – Accurate and Understandable Information

PainPath displays information retrieved from the FHIR server along with pain assessments entered by the patient.

The application distinguishes between patient-reported information and verified clinical information. For example, symptoms and possible triggers entered by a patient are presented as patient-reported details, not as confirmed medical findings.

PainPath displays only the information available through the selected sandbox patient and the permissions that were approved.

If the server has no saved pain assessments or reports, there will be no saved entries to display. This does not mean the patient has no pain or other medical conditions. If a request fails, the requested information may not load or save.

Provider reports are intended to help patients organize information for healthcare discussions. They are not diagnoses or treatment recommendations.

## Requirement 5 – Responsible Development

PainPath was developed and tested using the SMART Health IT R4 sandbox, which provides synthetic patient information. The application does not use real patient records.

PainPath requests permission before accessing patient information. The patient reviews and approves the requested access during the SMART sign-in process.

The application is a public browser-based client. It does not contain an embedded client secret or hard-coded patient password. The SMART client library manages the authorization process and access-token handling.

PainPath is an educational demonstration and is not intended to be used as a production clinical application or to store real patient information.

## Requirement 6 – Kill the Clipboard (Optional)

PainPath includes a feature called **Kill the Clipboard**. Its purpose is to help patients organize information they have already entered and demonstrate how that information can be shared with a healthcare provider.

Instead of repeatedly writing down the same information for different appointments, the patient can prepare a summary using information already saved in PainPath.

### How sharing works

1. PainPath gathers the patient's information and saved pain assessments.
2. It prepares a FHIR document containing a patient summary and related records.
3. The document is encrypted to protect the information during the sharing process.
4. The encrypted information is sent to a demonstration sharing service.
5. PainPath generates a SMART Health Link and QR code that demonstrate how the information can be shared.

The patient summary uses LOINC code `60591-5`, which identifies a patient summary document. This is a demonstration summary and is not a validated International Patient Summary (IPS) implementation.

The sharing feature demonstrates how patient information can be organized and transferred between applications. It uses an external demonstration service and is not intended for real patient information.
