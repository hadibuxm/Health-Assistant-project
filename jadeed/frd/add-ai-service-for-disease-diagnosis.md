I think we have what we need. Generating your FRD now.

---

# Feature Requirements Document
## AI Disease Diagnosis — Health Assistant

---

## Feature Requirements

### 1. AI Diagnosis Form (`AI_Diagnosis_Form.cs`)

A standalone WinForms form accessible from the main dashboard (`Form1.cs`) via a new clearly labelled button **"AI Diagnosis"**, consistent in style with existing module buttons.

The form contains:
- A multiline text input box for the user to describe their symptoms in free text
- A **"Diagnose"** submit button
- A structured read-only results panel displaying the AI response
- A persistent disclaimer label at the bottom of the form
- A **"Clear"** button to reset inputs and results

**Acceptance Criteria:**
- [ ] A new "AI Diagnosis" button exists on `Form1.cs` and opens `AI_Diagnosis_Form` on click
- [ ] The symptom input box accepts multiline free text, minimum 10 characters enforced before submission
- [ ] The "Diagnose" button is disabled while an API call is in progress
- [ ] The "Clear" button resets the symptom input and all result fields to empty
- [ ] The disclaimer text is always visible on the form, not toggled or hidden

---

### 2. Symptom Input & Validation

The user enters a free-text description of their symptoms in a multiline `TextBox`.

**Acceptance Criteria:**
- [ ] If the input is empty or fewer than 10 characters, clicking "Diagnose" shows an inline error message: *"Please describe your symptoms in more detail."*
- [ ] Input accepts any plain text; no character restrictions
- [ ] Leading/trailing whitespace is trimmed before sending to the API

---

### 3. OpenAI API Integration (`AIService.cs`)

A dedicated helper class `AIService.cs` handles all communication with the OpenAI Chat Completions API (`gpt-3.5-turbo` or `gpt-4o-mini`).

- The API key is read from `App.config` under the key `OpenAI_ApiKey`
- HTTP calls use `System.Net.Http.HttpClient` (no third-party NuGet packages)
- The prompt instructs the model to return a response in the following strict structure:

```
Probable Disease: <value>
Matching Symptoms: <value>
Brief Explanation: <value>
Recommended Action: <value>
Disclaimer: This is not a substitute for professional medical advice. Please consult a qualified healthcare provider.
```

- The system prompt constrains the model to act as a medical diagnosis assistant and always return the above five fields.

**Acceptance Criteria:**
- [ ] `AIService.cs` reads `OpenAI_ApiKey` from `App.config` at runtime
- [ ] If `OpenAI_ApiKey` is missing or empty in `App.config`, the app shows an error dialog: *"API key not configured. Please add OpenAI_ApiKey to App.config."* and does not attempt the API call
- [ ] The HTTP request is sent to `https://api.openai.com/v1/chat/completions`
- [ ] The request includes a system prompt and user symptoms as the user message
- [ ] The response is parsed and mapped to the five structured fields
- [ ] API call is made asynchronously; the UI does not freeze during the call

---

### 4. Structured Results Display

The AI response is parsed and displayed in clearly labelled read-only fields on the form.

| Field | UI Element |
|---|---|
| Probable Disease | `Label` + `TextBox` (read-only) |
| Matching Symptoms | `Label` + `TextBox` (read-only, multiline) |
| Brief Explanation | `Label` + `TextBox` (read-only, multiline) |
| Recommended Action | `Label` + `TextBox` (read-only, multiline) |
| Disclaimer | Static `Label` (always visible, styled in red or italic) |

**Acceptance Criteria:**
- [ ] Each of the five fields is displayed in its own labelled UI element
- [ ] All result fields are read-only; user cannot edit them
- [ ] Fields are populated only after a successful API response
- [ ] If any field is missing from the AI response, its text box displays: *"Not available"*
- [ ] Disclaimer is rendered in a visually distinct style (red text or italic)

---

### 5. Error Handling

**Acceptance Criteria:**
- [ ] If the API call returns a non-success HTTP status code, show a `MessageBox` error: *"Diagnosis failed. Please check your internet connection or API key and try again."*
- [ ] If the API call times out (threshold: 30 seconds), show a `MessageBox` error: *"Request timed out. Please try again."*
- [ ] If the API response cannot be parsed into the five structured fields, show a `MessageBox` error: *"Unexpected response from AI. Please try again."* and display the raw response in the Brief Explanation field
- [ ] After any error, the "Diagnose" button is re-enabled

---

## Data & Entities

### `App.config` Entry
```xml
<appSettings>
  <add key="OpenAI_ApiKey" value="your-api-key-here" />
</appSettings>
```

### `AIService.cs` — Request Payload
| Field | Type | Value |
|---|---|---|
| model | `string` | `"gpt-4o-mini"` |
| messages | `array` | System prompt + user symptoms |
| max_tokens | `int` | `500` |
| temperature | `float` | `0.3` |

### `DiagnosisResult.cs` — Result Model
| Field | Type | Constraint |
|---|---|---|
| ProbableDisease | `string` | Nullable, defaults to "Not available" |
| MatchingSymptoms | `string` | Nullable, defaults to "Not available" |
| BriefExplanation | `string` | Nullable, defaults to "Not available" |
| RecommendedAction | `string` | Nullable, defaults to "Not available" |
| Disclaimer | `string` | Hardcoded constant, always populated |

---

## Dependencies

| Dependency | Detail |
|---|---|
| `System.Net.Http` | Built into .NET Framework — no NuGet install needed |
| `System.Configuration` | Built into .NET Framework — used to read `App.config` |
| OpenAI Chat Completions API | External — requires valid `OpenAI_ApiKey` in `App.config` |
| `Form1.cs` | Must be modified to add the "AI Diagnosis" navigation button |

---

## Out of Scope

- User authentication or session management
- Saving or storing diagnosis history locally
- Support for any AI provider other than OpenAI
- Structured inputs (age, gender, symptom duration) — free text only
- A settings screen for entering or updating the API key at runtime
- Internet connectivity detection before API call
- Any modification to the existing `Disease_form.cs` lookup functionality
- Unit tests or automated testing