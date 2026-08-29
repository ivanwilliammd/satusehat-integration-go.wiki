# Usage (Go)

## 1. Installation & Setup

```bash
go get github.com/ivanwilliammd/satusehat-integration-go
```

## 2. Environment Configuration

```env
SATUSEHAT_ENV=DEV  # DEV | STAGING | PROD
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

## 3. v1.0.0 Usage Pattern (Recommended)

### Full Example: Create Patient

```go
package main

import (
    "context"
    "fmt"
    ss "github.com/ivanwilliammd/satusehat-integration-go/src"
    "github.com/ivanwilliammd/satusehat-integration-go/src/datatype"
    "github.com/ivanwilliammd/satusehat-integration-go/src/builder"
)

func main() {
    ctx := context.Background()

    // 1. Initialize OAuth2 client
    oauth2 := ss.NewOAuth2Client()

    // 2. Initialize HTTP client
    client := ss.NewSSRequest(oauth2, ss.SSConfig{
        Environment:    ss.EnvDEV,
        OrganizationID:  "your_org_id",
        MaxRetries:     5,
    })

    // 3. Build a Patient using PayloadBuilder
    patient := builder.NewPayloadBuilderPatient().
        AddIdentifier(datatype.NewIdentifier(
            datatype.WithIdentifierSystem("http://sys-ids.kemkes.go.id/nik"),
            datatype.WithIdentifierValue("3312345678901234"),
            datatype.WithIdentifierUse("official"),
        )).
        AddName(datatype.NewHumanName(
            datatype.WithHumanNameFamily("Sitorus"),
            datatype.WithHumanNameGiven([]string{"John", "Michael"}),
            datatype.WithHumanNameUse("official"),
        )).
        SetGender("male").
        SetBirthDate("1990-08-15").
        SetActive(true).
        Build()

    // 4. POST to Satu Sehat
    response := client.Post(ctx, "Patient", patient)

    // 5. Handle response
    if response.IsSuccess() {
        patientID := response.GetResourceID()
        fmt.Printf("Patient created: %s\n", patientID)
    } else {
        for _, msg := range response.GetErrorMessages() {
            fmt.Printf("Error: %s\n", msg)
        }
    }
}
```

### GET by ID

```go
response := client.Get(ctx, "Patient", "abc-123-uuid", nil)

if response.IsSuccess() {
    body := response.GetBody()
    fmt.Printf("Patient: %+v\n", body)
}
```

### Search Patients

```go
response := client.Get(ctx, "Patient", "", map[string]string{
    "name": "Sitorus",
})
```

### PUT (Update)

```go
updated := builder.NewPayloadBuilderPatient().
    SetNik("3312345678901234").
    SetName("Sitorus", []string{"John"}, "official").
    SetGender("male").
    SetBirthDate("1990-08-15").
    SetActive(true).
    Build()

response := client.Put(ctx, "Patient/abc-123-uuid", updated)
```

### DELETE

```go
response := client.Delete(ctx, "Encounter/xyz-789", nil)
```

## 4. Using Individual DataTypes Directly

```go
import "github.com/ivanwilliammd/satusehat-integration-go/src/datatype"

// Identifier
identifier := datatype.NewIdentifier(
    datatype.WithIdentifierSystem("http://sys-ids.kemkes.go.id/nik"),
    datatype.WithIdentifierValue("3312345678901234"),
    datatype.WithIdentifierUse("official"),
)

// HumanName
name := datatype.NewHumanName(
    datatype.WithHumanNameFamily("Doe"),
    datatype.WithHumanNameGiven([]string{"John", "Michael"}),
    datatype.WithHumanNameUse("official"),
    datatype.WithHumanNamePrefix([]string{"Dr."}),
    datatype.WithHumanNameSuffix([]string{"SpPD"}),
)

// CodeableConcept with multiple codings
conditionCode := datatype.NewCodeableConcept().
    AddCoding(datatype.NewCoding(
        datatype.WithCodingSystem("http://terminology.kemkes.go.id/CodeSystem/clinical-term"),
        datatype.WithCodingCode("A00.1"),
        datatype.WithCodingDisplay("Cholera due to Vibrio cholerae 01, biovar eltor"),
    )).
    AddCoding(datatype.NewCoding(
        datatype.WithCodingSystem("http://hl7.org/fhir/sid/icd-10"),
        datatype.WithCodingCode("A00.1"),
        datatype.WithCodingDisplay("Cholera due to Vibrio cholerae 01, biovar eltor"),
    )).
    SetText("A00.1 - Cholera due to Vibrio cholerae").
    Build()

// Quantity
quantity := datatype.NewQuantity(
    datatype.WithQuantityValue(120.5),
    datatype.WithQuantityComparator(">="),
    datatype.WithQuantityUnit("mmHg"),
    datatype.WithQuantitySystem("http://unitsofmeasure.org"),
    datatype.WithQuantityCode("mm[Hg]"),
)

// Reference
ref := datatype.NewReference(
    datatype.WithReferenceReference("Patient/abc-123-uuid"),
    datatype.WithReferenceDisplay("John Doe"),
)

// Period
period := datatype.NewPeriod(
    datatype.WithPeriodStart("2024-01-01T00:00:00Z"),
    datatype.WithPeriodEnd("2024-12-31T23:59:59Z"),
)
```

## 5. Error Handling

```go
response := client.Post(ctx, "Patient", patient)

if response.IsError() {
    // Quick message extraction
    for _, msg := range response.GetErrorMessages() {
        fmt.Printf("Error: %s\n", msg)
    }

    // Full body access
    body := response.GetBody()
    for _, issue := range body["issue"].([]interface{}) {
        iss := issue.(map[string]interface{})
        severity := iss["severity"]       // "error", "warning", "information"
        code := iss["code"]                // "value", "structure", "required"
        text := iss["details"].(map[string]interface{})["text"]
        expression := iss["expression"].([]interface{})[0].(string)
        fmt.Printf("[%s] %s (at %s)\n", severity, text, expression)
    }
}
```

### Common Rule Patterns

| Rule | Path | Fix |
|------|------|-----|
| 10001 | `*` | Code not found in codesystem — use approved terminology |
| 10132 | `Composition.date` | Use format `YYYY-MM-DDThh:mm:ss+00:00`; dates cannot be future or before 2022-08-31 |
| 10117 | `Encounter.identifier` | Use `http://sys-ids.kemkes.go.id/asik/{org-id}` or `http://sys-ids.kemkes.go.id/sitb/{org-id}` |
| 10124 | `Encounter.serviceProvider` | Include a valid `serviceProvider` reference |
| 10134 | `Composition.title` | Text must not be empty |
| 10254 | `Claim.supportingInfo[*].sequence` | Integer must be sent as unquoted number |

## 6. OAuth2 Token

```go
oauth2 := ss.NewOAuth2Client()
token, err := oauth2.Token(ctx)
```

Token is automatically resolved and refreshed by `SSRequest` on every HTTP call. Manual token access is rarely needed.

## 7. Retry Behavior

SSRequest handles retries automatically:

| Status | Action | Strategy |
|--------|--------|---------|
| 401 Unauthorized | Refresh token, retry | Exponential backoff (2^n sec) |
| 429 Rate Limited | Retry | `Retry-After` header or exponential backoff |
| 5xx Server Error | Retry | Exponential backoff (2, 4, 8, 16, 32s) |
| 4xx Client Error | No retry | Return error immediately |

Cap: sleep is capped at 60 seconds. Max retries configurable via `MaxRetries` in config.
