# MedCheck – My Health Summary

A patient-facing SMART on FHIR app built for the HL7 **Break the Code** program (Fall 2026) by **Nora Khalil**.

- **App link:** https://norakhalil-fhir.github.io/Smart-App/
- **Repository:** https://github.com/norakhalil-fhir/Smart-App

---

## Launch instructions (for reviewers)

1. **First URL to open:** https://norakhalil-fhir.github.io/Smart-App/launch.html
2. **Sandbox:** SMART Health IT sandbox, FHIR R4 (`launch.smarthealthit.org`). You do not need to enter anything; `launch.html` already builds the sandbox URL.
3. **Launch mode:** Patient standalone launch.
4. **Public settings (already in the code, nothing to type):**
   - Client ID: `my_web_app` (public client, no client secret)
   - Redirect URI: `index.html` (becomes https://norakhalil-fhir.github.io/Smart-App/index.html)
   - Scopes: `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read patient/ImagingStudy.read patient/Coverage.read patient/ExplanationOfBenefit.read`
5. **Steps:**
   1. Open the launch URL above.
   2. The sandbox shows a patient login. Pick any patient (for example **Abdul Koepp**) and continue.
   3. If asked, approve the requested access.
   4. The browser returns to `index.html`.
6. **A successful launch shows:** the title **MedCheck**, a **Print my summary** button, the patient's name, gender, birth date and age, then cards in this order: **Insurance**, **Allergies**, **Medications** (taking now / stopped), **Health problems**, **Key results**, **Immunizations** and **Imaging**, and two buttons: **Create health link** and **Create imaging link**.
7. **Optional:** click **Create health link** (or **Create imaging link**). A QR code and a link appear. Open the link (or scan the QR) to see it in the SMART Health Link viewer. Click **Print my summary** to print the summary or save it as a PDF.

You can also open https://norakhalil-fhir.github.io/Smart-App/ and click **Sign in**.

---

## Requirement 1: Working app and clear purpose

- **Intended user:** a patient (or a family caregiver helping a patient).
- **Problem:** at every new doctor or pharmacy visit, patients are asked again to list their medicines and allergies on a clipboard. People forget names and doses, and mistakes can be unsafe.
- **What the user can do:** sign in, see their medicines, allergies and key results in one place, and create a QR code to share their summary with a doctor.
- **What I added beyond the starter app:**
  - New name and purpose: **MedCheck**.
  - **Safety information first:** Allergies and Medications are shown at the top, right after the patient and insurance.
  - **Medications split in two lists:** "Taking now" and "Stopped or completed", each with its date.
  - **Insurance card:** the patient's plan from the Coverage resource, or the plan names on their claims (ExplanationOfBenefit), so the doctor sees the insurance.
  - **Imaging card:** X-ray, ultrasound, CT and MRI studies with type, body part, date and number of images.
  - **A separate imaging QR code:** shares only the imaging studies, for example for a second opinion.
  - **Print my summary:** a printable page (buttons and QR codes are hidden when printing).
  - **Cleaner lists:** each medicine, problem and vaccine is shown once (the newest record), with a count, instead of once per refill or visit. Medicine names stored in a separate Medication resource are looked up (`_include=MedicationRequest:medication`).
  - **Medical problems apart from social history:** active problems first; past problems and social history (work, housing, stress and similar notes) are folded below. Social history is not shared in the health link.
  - **Allergy details:** status and criticality when recorded.
  - **Key results card:** latest Height, Blood pressure, HDL and LDL, each with the date it was measured (LOINC codes, see below).
  - **Honest missing-data messages:** an empty section says, for example, "No allergy records found. This does not mean the patient has no allergies." A section that fails to load says "Could not load this section from the server."
  - **Test-data notice** explaining that the data is synthetic and the app is not medical advice.
  - Cleaner layout with cards and readable dates (for example "August 3, 1956").

## Requirement 2: FHIR data retrieval and use

- **Sandbox:** SMART Health IT R4 sandbox (`https://launch.smarthealthit.org/v/r4/...`).
- **Resources and requests** (in `loadSummary()` and `search()` in `index.html`). Every request uses the signed-in patient's id from `client.patient.id`:

| Resource | Request | Used for |
|---|---|---|
| Patient | `client.patient.read()` | Name, gender, birth date, age |
| MedicationRequest | `MedicationRequest?patient={id}&_include=MedicationRequest:medication` | Medications card (name, status, date) |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Allergies card |
| Observation | `Observation?patient={id}&code=...` | Key results card |
| Condition | `Condition?patient={id}` | Problems card |
| Immunization | `Immunization?patient={id}` | Immunizations card |
| ImagingStudy | `ImagingStudy?patient={id}` | Imaging card and the imaging QR code |
| Coverage | `Coverage?patient={id}` | Insurance card |
| ExplanationOfBenefit | `ExplanationOfBenefit?patient={id}` (first page only) | Insurance card, when there is no Coverage |

- **LOINC codes used for Key results:** Height `8302-2`; Blood pressure panel `85354-9` (systolic `8480-6`, diastolic `8462-4`); HDL `2085-9`; LDL `13457-7` (calculated) and `18262-6` (measured).
- **How the resources relate:** every resource points back to the same Patient (`subject` / `patient`). The app keeps the newest Observation for each code.
- **How the data is used:** shown on screen, and also put together into an International Patient Summary (IPS): a FHIR `Bundle` of type `document` with a `Composition` (sections: Problems, Allergies, Medications, Immunizations, Results).

## Requirement 3: SMART workflow and settings

- **Library:** `fhirclient` 3.0.1 (SMART JavaScript client).
- **Launch type:** patient **standalone** launch. The app starts at `launch.html` (not from inside an EHR). The server address is set in `launch.html`; the patient context comes from the sandbox when the user picks a patient.
- **FHIR server base URL (iss):** `https://launch.smarthealthit.org/v/r4/sim/<settings>/fhir`. The library reads the server's `.well-known/smart-configuration` to find the authorization and token endpoints.
- **Client ID:** `my_web_app`. It names the app. It is public, not a secret. A client secret would be a password for the app (this public app has none). An access token is the temporary key the app receives after sign-in.
- **Scopes:**
  - `launch/patient`: pick a patient during sign-in and give the app that patient's id.
  - `openid fhirUser`: identify the signed-in user.
  - `patient/Patient.read`, `patient/MedicationRequest.read`, `patient/AllergyIntolerance.read`, `patient/Observation.read`, `patient/Condition.read`, `patient/Immunization.read`, `patient/ImagingStudy.read`, `patient/Coverage.read`, `patient/ExplanationOfBenefit.read`: read only these resource types, only for this patient.
  - The server may grant fewer scopes than requested. If a read is not allowed, that section shows "Could not load".
- **Redirect URI:** `index.html` → `https://norakhalil-fhir.github.io/Smart-App/index.html`. After sign-in the browser comes back here. It must match the registered value so the authorization code is sent only to the real app.
- **Starting authorization:** `FHIR.oauth2.authorize()` in `launch.html` sends the browser to the sandbox's authorization server with the client ID, scopes and redirect URI.
- **Completing authorization:** `FHIR.oauth2.ready()` in `index.html` reads the authorization `code` from the URL, exchanges it for an **access token**, and returns a `client` with the patient id. Every later `client.request(...)` sends the token automatically.
- **PKCE:** the `fhirclient` library adds PKCE automatically when the server supports it (the SMART sandbox does). It makes a secret code verifier in the browser, sends only its hash with `authorize()`, and sends the verifier with the token request in `ready()`, so a stolen authorization code cannot be used by someone else.
- **Flow:** launch.html → `authorize()` → sandbox login and patient picker → redirect back with `code` → `ready()` exchanges code for access token → FHIR requests with the token.

## Requirement 4: Accurate and understandable information

- Medications and allergies come first because they matter most for safety.
- Repeated records are grouped: one line per medicine, problem or vaccine, with the newest date and a count.
- Social-history notes in the sandbox (for example employment or housing) are kept apart from medical problems, because they are not diseases.
- Each result shows the **date it was measured**, so old values are not mistaken for current ones.
- Medicines show their **status** (active/stopped).
- **Missing data:**
  - Empty list → "No allergy records found. This does not mean the patient has no allergies." (never "no known allergies").
  - Failed request → "Could not load this section from the server."
  - Missing key result → "Height: not recorded".
  - No insurance → "No insurance records found. This does not mean the patient has no insurance."
  - Insurance names taken from claims are labelled with the date of the latest claim, and the card says MedCheck does not check what the plan covers.
  - The Imaging card says the sandbox has the study records, not the image files.
- **Limitations shown to the user:** a notice says the data is synthetic and the app only shows what is in the record.

## Requirement 5: Responsible development

- **Synthetic data:** only synthetic patients from the SMART Health IT sandbox. No real patient data.
- **Secret protection:** no passwords, client secrets or access tokens are in this repository. The client ID is public. The access token is kept only in the browser session (`sessionStorage`) and is cleared by **Sign out**. The token is never put into the health links, the QR codes or the printed summary, and the video does not show any token.
- **Limitations:**
  - Reads up to 50 items per resource type per page; very large records may load slowly.
  - Key results cover only height, blood pressure, HDL and LDL.
  - Imaging shows study records only; the sandbox has no image files, so no pictures are shown or shared.
  - Insurance shows the plan name only; MedCheck does not check eligibility or what the plan covers.
  - Shows codes and text as recorded; it does not check doses or drug interactions.
  - Works only with the SMART sandbox; not tested with a real EHR.
  - The health link uses a public demo server (`api.vaxx.link`), which is for testing only.

## Requirement 6: "Kill the Clipboard" feature

- **What it shares:** an International Patient Summary (Patient, Problems, Allergies, Medications, Immunizations, Key results).
- **How it works:**
  1. **Retrieve** the patient's data with the access token.
  2. **Assemble** it into an IPS `Bundle` with a `Composition`.
  3. **Encrypt** it in the browser with a new random key (JWE, A256GCM).
  4. **Upload** only the encrypted file to the SHL demo server.
  5. **Share** a SMART Health Link (`shlink:/...`) as a QR code. The link holds the server address and the key; the server never sees the key.
- **What the recipient sees:** scanning the QR (or opening the link) opens `viewer.tcpdev.org`, which decrypts and shows the summary.
- **How it reduces repeated data entry:** the patient shows one QR code instead of writing their medicines and allergies again on a paper form.
- **Works now:** creating the summary link and QR, the separate imaging link and QR, and viewing both in the viewer.
- **Second link for imaging:** **Create imaging link** makes a separate SMART Health Link that holds only the Patient and the ImagingStudy records, so a patient can share past imaging with another clinic or for a second opinion.
- **Planned improvements:**
  - Link expiry and a passcode, and choosing which sections to share.
  - Real images: connect to an imaging server (DICOMweb) so the doctor who opens the imaging link can view the actual X-ray or ultrasound images.
  - Insurance check: when the doctor and patient choose a test or procedure, ask the insurer whether it is covered or needs prior authorization, using the HL7 Da Vinci standards (Coverage Requirements Discovery and Prior Authorization Support). This needs a real payer system and is not part of the sandbox.

---

*Starter code by the Break the Code instructors (samoanGuy7/Smart-App). MedCheck changes by Nora Khalil, built with help from AI tools.*
