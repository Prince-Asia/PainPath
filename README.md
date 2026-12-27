# PainPath — SMART Patient App

**Live App:** https://prince-asia.github.io/PainPath/  
**GitHub Repository:** https://github.com/Prince-Asia/PainPath  
**Launch Page:** https://prince-asia.github.io/PainPath/launch.html

PainPath is a patient-facing SMART on FHIR R4 application that allows patients to review selected health information, document pain/discomfort experiences, and prepare information to share with healthcare providers.

## Requirement 1 – Working App and Clear Purpose

PainPath is designed to help patients document and organize their pain experiences before healthcare appointments.

The application allows patients to:

- Sign in through SMART on FHIR.
- View authorized patient demographic information.
- Enter and save pain assessments.
- Review previously saved assessments and symptom history.
- Generate provider reports.
- Save and retrieve reports.
- Create a patient summary and demonstrate sharing through a SMART Health Link and QR code.

PainPath extends a basic patient-record viewing experience by allowing patients to create FHIR resources in addition to retrieving existing information.

### Launch instructions

1. Open the [PainPath launch page](https://prince-asia.github.io/PainPath/launch.html).
2. Complete the SMART Health IT R4 sandbox patient sign-in.
3. Review the requested permissions and select **Approve**.
4. The application should return to PainPath and display the authorized patient's information.

**First test:** Enter a pain assessment, save it, and confirm that it appears in the assessment history. This demonstrates that PainPath can create and retrieve a FHIR QuestionnaireResponse.

## Requirement 2 – FHIR Data Retrieval and Use

PainPath uses three FHIR R4 resource types:

| FHIR resource | How the app uses it |
|---|---|
| Patient | Retrieves and displays patient demographic information. |
| QuestionnaireResponse | Saves and retrieves patient-entered pain assessments. |
| DocumentReference | Saves and retrieves generated provider reports. |

### Example FHIR operations

**Patient retrieval**

```javascript
client.patient.read()
```

Retrieves the authorized patient's Patient resource.

**Pain assessment retrieval**

```http
GET QuestionnaireResponse?subject=Patient/{id}&_sort=-authored&_count=100
```

Retrieves saved pain assessments for the patient.

**Pain assessment creation**

```javascript
currentClient.create(response)
```

Creates a new QuestionnaireResponse on the FHIR server.

**Provider report retrieval**

```http
GET DocumentReference?subject=Patient/{id}&_count=100
```

Retrieves saved reports associated with the patient.

PainPath uses the returned assessment information to display history and calculate summary metrics, including assessment count, average pain severity, highest severity, and frequently reported triggers.

The application does not currently retrieve Observation resources. Its pain history is based on saved QuestionnaireResponse resources.

## Requirement 3 – SMART Workflow and Settings

PainPath uses the `fhirclient` JavaScript library, version 3.0.2, to manage SMART authorization and FHIR communication.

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

The FHIR server address is supplied through the SMART `iss` parameter.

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
| `launch/patient` | Requests a patient launch context. |
| `openid` | Requests OpenID Connect authentication. |
| `fhirUser` | Requests the authenticated user's FHIR identity when supported. |
| `patient/Patient.read` | Reads patient demographics. |
| `patient/QuestionnaireResponse.read` | Retrieves saved pain assessments. |
| `patient/QuestionnaireResponse.write` | Creates pain assessments. |
| `patient/DocumentReference.read` | Retrieves saved reports. |
| `patient/DocumentReference.write` | Saves generated reports. |

### Authorization process

The launch page begins authorization using:

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/QuestionnaireResponse.read patient/QuestionnaireResponse.write patient/DocumentReference.read patient/DocumentReference.write",
  redirectUri: "index.html",
  iss: selectedIss
});
```

After the user signs in and approves the requested permissions, the application uses:

```javascript
FHIR.oauth2.ready()
```

The SMART client library handles the authorization return and access-token processing. The resulting authorized client is used to make permitted FHIR requests.

The authorization code is part of the sign-in exchange. The access token authorizes subsequent requests to the FHIR server.

### PainPath workflow diagram

```mermaid
flowchart TD
    A[Patient] --> B[launch.html]
    B --> C[SMART Authorization]
    C --> D[Patient Sign-in and Approval]
    D --> E[index.html]
    E --> F[SMART Access Token]
    F --> G[FHIR R4 Server]
    G --> H[Patient Read]
    G --> I[QuestionnaireResponse Read and Write]
    G --> J[DocumentReference Read and Write]
    H --> K[Patient Information]
    I --> L[Pain History and Assessments]
    J --> M[Provider Reports]
    K --> N[Patient Summary]
    L --> N
    N --> O[Encrypted Sharing Demonstration]
    O --> P[SMART Health Link and QR Code]
```

## Requirement 4 – Accurate and Understandable Information

PainPath presents patient demographics, saved assessments, symptom history, and provider reports using information returned by the FHIR server and information entered by the patient.

The application distinguishes patient-reported information from verified clinical findings. For example, possible pain triggers are displayed as patient-reported information, not confirmed medical causes.

When no assessment or report is available, there is no saved information to display. Available information also depends on the selected sandbox patient and the resources returned by the server.

If a FHIR request fails, the application may be unable to retrieve or save the requested information.

Generated provider reports are intended to support healthcare discussions. They are not diagnoses or treatment recommendations.

## Requirement 5 – Responsible Development

PainPath uses the SMART Health IT R4 sandbox, which provides synthetic demonstration patient data. No real patient information is used.

The application is a public browser-based client and does not contain an embedded client secret or hardcoded patient password. SMART authorization controls access to the FHIR resources according to the permissions granted.

Access tokens are handled through the SMART client library and are not intentionally included in the GitHub source code.

PainPath is an educational demonstration, not a production clinical application. Its reports and pain assessments are not independently clinically verified.

## Requirement 6 – Kill the Clipboard (Optional)

PainPath includes an information-sharing feature called **Kill the Clipboard**. It demonstrates how patients can organize and share information they have already entered rather than repeatedly completing the same information for different healthcare encounters.

### How it works

1. PainPath gathers the patient information and saved pain assessments.
2. It creates a FHIR document Bundle containing a Composition, Patient, and QuestionnaireResponse resources.
3. The document is encrypted using AES-256-GCM.
4. The demonstration workflow sends the encrypted information to a sharing service.
5. A SMART Health Link and QR code are generated for sharing.

The Composition uses LOINC code `60591-5` (Patient summary Document). The document is IPS-style but has not been validated or certified as a complete International Patient Summary.
