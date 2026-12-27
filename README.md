# PainPath — SMART Patient App

**Live App:** https://prince-asia.github.io/PainPath/  
**GitHub Repository:** https://github.com/Prince-Asia/PainPath  
**Launch Page:** https://prince-asia.github.io/PainPath/launch.html

PainPath is a patient-facing SMART on FHIR R4 application that allows patients to review selected health information, document pain experiences, and prepare information to share with healthcare providers.

## Requirement 1 – Working App and Clear Purpose

PainPath helps patients organize their pain experiences before healthcare appointments.

The application allows patients to:

- Sign in through SMART on FHIR.
- View authorized patient demographic information.
- Record and save pain assessments.
- Review assessment history and symptom summaries.
- Generate, save, and retrieve provider reports.
- Create a patient summary and demonstrate sharing through a SMART Health Link and QR code.

### Launch instructions

1. Open the [PainPath launch page](https://prince-asia.github.io/PainPath/launch.html).
2. Sign in through the SMART Health IT R4 sandbox.
3. Review the requested permissions and select **Approve**.
4. The application returns to PainPath and displays the authorized patient's information.

**First test:** Enter and save a pain assessment. Confirm that it appears in the assessment history.

## Requirement 2 – FHIR Data Retrieval and Use

PainPath uses three FHIR R4 resource types:

| Resource | Application use |
|---|---|
| Patient | Retrieves patient demographic information. |
| QuestionnaireResponse | Saves and retrieves pain assessments. |
| DocumentReference | Saves and retrieves provider reports. |

### Example FHIR operations

**Retrieve patient information**
```javascript
client.patient.read()
```

**Retrieve pain assessments**
```http
GET QuestionnaireResponse?subject=Patient/{id}&_sort=-authored&_count=100
```

**Save a pain assessment**
```javascript
currentClient.create(response)
```

**Retrieve provider reports**
```http
GET DocumentReference?subject=Patient/{id}&_count=100
```

PainPath uses saved assessments to calculate assessment count, average pain severity, highest severity, and frequently reported triggers.

The application does not currently retrieve Observation resources. Pain history is based on patient-entered QuestionnaireResponse resources.

## Requirement 3 – SMART Workflow and Settings

PainPath uses the `fhirclient` JavaScript library (version 3.0.2) to manage SMART authorization and FHIR communication.

### SMART configuration

| Setting | Value |
|---|---|
| FHIR version | R4 |
| Launch type | Standalone patient launch |
| FHIR server | SMART Health IT R4 sandbox |
| Client ID | `my_web_app` |
| Redirect URI | `index.html` |
| Client type | Public browser application |
| Authorization | Authorization code workflow |

### Requested SMART scopes

```text
launch/patient
openid
fhirUser
patient/Patient.read
patient/QuestionnaireResponse.read
patient/QuestionnaireResponse.write
patient/DocumentReference.read
patient/DocumentReference.write
```

| Scope | Purpose |
|---|---|
| `launch/patient` | Requests patient launch context. |
| `openid` | Supports authentication. |
| `fhirUser` | Requests the authenticated user's FHIR identity when supported. |
| `patient/Patient.read` | Reads patient demographics. |
| `patient/QuestionnaireResponse.read` | Retrieves assessments. |
| `patient/QuestionnaireResponse.write` | Creates assessments. |
| `patient/DocumentReference.read` | Retrieves reports. |
| `patient/DocumentReference.write` | Saves reports. |

### Authorization workflow

The launch page starts authorization using:

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/QuestionnaireResponse.read patient/QuestionnaireResponse.write patient/DocumentReference.read patient/DocumentReference.write",
  redirectUri: "index.html",
  iss: selectedIss
});
```

The main application uses:

```javascript
FHIR.oauth2.ready()
```

The SMART client library handles the authorization return and access-token processing. The access token is then used for authorized FHIR requests.

### PainPath workflow diagram

```mermaid
flowchart TD
    A[Patient] --> B[launch.html]
    B --> C[SMART Authorization]
    C --> D[Sign-in and Approval]
    D --> E[index.html]
    E --> F[Authorized FHIR Client]
    F --> G[FHIR R4 Server]
    G --> H[Patient]
    G --> I[QuestionnaireResponse]
    G --> J[DocumentReference]
    H --> K[Patient Information]
    I --> L[Pain Assessments and History]
    J --> M[Provider Reports]
    K --> N[Patient Summary]
    L --> N
    N --> O[Encrypted Sharing]
    O --> P[SMART Health Link and QR Code]
```

## Requirement 4 – Accurate and Understandable Information

PainPath displays patient demographics, saved assessments, symptom history, and provider reports using information retrieved from the FHIR server and entered by the patient.

Patient-reported symptoms and possible triggers are not presented as verified clinical findings.

Available information depends on the selected sandbox patient and the resources returned by the server. If no assessments or reports are available, there is no saved information to display. Failed FHIR requests may prevent information from loading or saving.

Provider reports support healthcare discussions and are not diagnoses or treatment recommendations.

## Requirement 5 – Responsible Development

PainPath uses the SMART Health IT R4 sandbox, which provides synthetic patient data. No real patient information is used.

The application is a public browser-based client and does not contain an embedded client secret or hardcoded patient password. SMART authorization controls access according to the permissions granted.

Access tokens are handled through the SMART client library and are not intentionally included in the GitHub source code.

PainPath is an educational demonstration, not a production clinical application.

## Requirement 6 – Kill the Clipboard (Optional)

PainPath includes **Kill the Clipboard**, an information-sharing feature designed to help patients organize and share information they have already entered rather than repeatedly completing the same information for different healthcare encounters.

### How it works

1. PainPath gathers patient information and saved pain assessments.
2. It creates a FHIR document Bundle containing Composition, Patient, and QuestionnaireResponse resources.
3. The document is encrypted using AES-256-GCM.
4. The demonstration workflow sends the encrypted information to a sharing service.
5. A SMART Health Link and QR code are generated for sharing.

The Composition uses LOINC code `60591-5` (Patient summary Document). It is a demonstration patient summary and is not a validated IPS implementation.

This sharing workflow uses an external demonstration service and is not intended for real patient information.
