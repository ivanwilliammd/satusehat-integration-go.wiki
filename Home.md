# SATUSEHAT Integration Library — Wiki Home (Go)

**Go library for Satu Sehat FHIR R4 API integration.**

[![Go](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![FHIR R4](https://img.shields.io/badge/FHIR-R4-0077B6?style=flat-square)](https://hl7.org/fhir/R4)
[![MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Quick Start

```bash
go get github.com/ivanwilliammd/satusehat-integration-go
```

```env
SATUSEHAT_ENV=DEV
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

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

    // Initialize OAuth2 + HTTP client
    client := ss.NewOAuth2Client()
    ssClient := ss.NewSSRequest(client, ss.SSConfig{
        Environment:    ss.EnvDEV,
        OrganizationID:  "your_org_id",
        MaxRetries:     5,
    })

    // Build a Patient using PayloadBuilder
    patient := builder.NewPayloadBuilderPatient().
        AddIdentifier(datatype.NewIdentifier(
            datatype.WithIdentifierSystem("http://sys-ids.kemkes.go.id/nik"),
            datatype.WithIdentifierValue("3312345678901234"),
            datatype.WithIdentifierUse("official"),
        )).
        AddName(datatype.NewHumanName(
            datatype.WithHumanNameFamily("Doe"),
            datatype.WithHumanNameGiven([]string{"John", "Michael"}),
            datatype.WithHumanNameUse("official"),
        )).
        SetGender("male").
        SetBirthDate("1990-01-15").
        SetActive(true).
        Build()

    // POST to Satu Sehat
    response := ssClient.Post(ctx, "Patient", patient)

    if response.IsSuccess() {
        patientID := response.GetResourceID()
        fmt.Println("Patient created:", patientID)
    } else {
        for _, msg := range response.GetErrorMessages() {
            fmt.Println("Error:", msg)
        }
    }
}
```

---

## Documentation Map

| Page | Description |
|------|-------------|
| [Installation](Installation) | Requirements, go get, config, env vars |
| [FHIR-Resources](FHIR-Resources) | All 38 FHIR resources, legacy vs Builder status |
| [FHIR-DataTypes](FHIR-DataTypes) | All 31 DataType structs with methods |
| [PayloadBuilder](PayloadBuilder) | All 38 PayloadBuilder structs, fluent API |
| [SSRequest-SSResponse](SSRequest-SSResponse) | HTTP methods, response parsing, retry logic |
| [Error-Handling](Error-Handling) | Error types, OperationOutcome parsing |
| [Validation-Rule-Numbers](Validation-Rule-Numbers) | Full Rule Number index from kamus validasi |
| [Onboarding](Onboarding) | Satu Sehat developer account setup |
| [Usage](Usage) | OAuth, Patient, Encounter, Bundle examples |
| [Features](Features) | Full feature matrix, version history |

---

## Architecture Overview

```
satusehat-integration-go/
├── src/
│   ├── oauth2.go          # OAuth2 token management
│   ├── ssrequest.go       # HTTP client (Get/Post/Put/Delete)
│   ├── ssresponse.go      # Response wrapper (IsSuccess, GetResourceID, GetErrorMessages)
│   ├── datatype/          # 31 FHIR primitive/complex types
│   │   ├── datatype.go    # Base: ToArray(), typed setters, option funcs
│   │   ├── codeable_concept.go
│   │   ├── coding.go
│   │   ├── identifier.go
│   │   ├── reference.go
│   │   ├── period.go
│   │   ├── human_name.go
│   │   └── ... (25 more)
│   ├── builder/           # 38 resource payload builders
│   │   ├── builder.go     # Base: Set(), Push(), Merge(), Build()
│   │   ├── patient.go
│   │   ├── encounter.go
│   │   ├── observation.go
│   │   └── ... (34 more)
│   └── error/
│       ├── fhir_error.go  # FHIRError, FHIRInvalidPropertyValue, FHIRMissingProperty
│       └── oauth_error.go # OAuth2ClientError
```

---

## Package Versions

- **Go**: 1.21+
- **FHIR**: R4
- **Satu Sehat Platform**: v3 (FHIR Store v2)
