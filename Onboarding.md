# Onboarding (Go)

Quick start guide for getting up and running with satusehat-integration-go.

## Prerequisites

- Go 1.21+
- Satu Sehat Developer account with OAuth2 credentials
- Git

## Step 1 — Install

```bash
go get github.com/ivanwilliammd/satusehat-integration-go
```

## Step 2 — Configure Environment

```env
SATUSEHAT_ENV=DEV           # DEV | STAGING | PROD
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

## Step 3 — Verify Token

```go
package main

import (
    "context"
    "fmt"
    ss "github.com/ivanwilliammd/satusehat-integration-go/src"
)

func main() {
    ctx := context.Background()
    client := ss.NewOAuth2Client()
    token, err := client.Token(ctx)
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    fmt.Println("Token:", token != "")
}
```

If you see `Token: true` — credentials are valid.

## Step 4 — Your First POST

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

    oauth2 := ss.NewOAuth2Client()
    client := ss.NewSSRequest(oauth2, ss.SSConfig{
        Environment:    ss.EnvDEV,
        OrganizationID: "your_org_id",
    })

    patient := builder.NewPayloadBuilderPatient().
        AddIdentifier(datatype.NewIdentifier(
            datatype.WithIdentifierSystem("http://sys-ids.kemkes.go.id/nik"),
            datatype.WithIdentifierValue("3312345678901234"),
        )).
        AddName(datatype.NewHumanName(
            datatype.WithHumanNameFamily("Sitorus"),
            datatype.WithHumanNameGiven([]string{"John"}),
            datatype.WithHumanNameUse("official"),
        )).
        SetGender("male").
        SetBirthDate("1990-01-15").
        Build()

    response := client.Post(ctx, "Patient", patient)
    if response.IsSuccess() {
        fmt.Println("Patient ID:", response.GetResourceID())
    } else {
        for _, msg := range response.GetErrorMessages() {
            fmt.Println("Error:", msg)
        }
    }
}
```

## Next Steps

- **Usage.md** — Full usage guide
- **FHIR-Resources.md** — All 38 FHIR resources with code examples
- **FHIR-DataTypes.md** — 32 DataType structs reference
- **PayloadBuilder.md** — Builder API documentation
- **SSRequest-SSResponse.md** — HTTP layer & response handling
- **Error-Handling.md** — Validation errors & Rule Numbers
- **Installation.md** — Detailed installation guide
