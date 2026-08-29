# Installation (Go)

---

## Requirements

- **Go**: 1.21+
- **Satu Sehat Account**: OAuth2 client credentials from [developer portal](https://satusehat.kemkes.go.id/platform/docs/id)
- **Git**: For module fetching
- **Network**: Outbound HTTPS (port 443) to Satu Sehat API endpoints

---

## Installation Steps

### 1. Initialize Go module (if new project)

```bash
mkdir my-satusehat-app && cd my-satusehat-app
go mod init my-satusehat-app
```

### 2. Install the CLI

```bash
go install github.com/ivanwilliammd/satusehat-integration-go/v4/cmd/satusehat@v4.11.2
```

### 3. Add as dependency in your project

```bash
go get github.com/ivanwilliammd/satusehat-integration-go/v4@v4.11.2
```

Update dependencies:

```bash
go mod tidy
```

### 3. Configure environment

The library reads configuration from environment variables. Create a `.env` file or export them directly:

```env
# Environment: DEV (development), STAGING, or PROD (production)
SATUSEHAT_ENV=DEV

# OAuth2 credentials from Satu Sehat Developer Portal
SATUSEHAT_CLIENT_ID=your_client_id_here
SATUSEHAT_CLIENT_SECRET=your_client_secret_here

# Your organization IHS number
SATUSEHAT_ORGANIZATION_ID=your_org_ihs_number_here
```

In Go, use `os.Setenv` or `godotenv` to load `.env`:

```go
import (
    "os"
    "github.com/joho/godotenv"
)

func init() {
    godotenv.Load() // loads .env file
}
```

### 4. Alternative: structured config file

Create `config/satusehat.go`:

```go
package config

import "github.com/ivanwilliammd/satusehat-integration-go/src"

type Config struct {
    Environment    src.Environment
    ClientID      string
    ClientSecret   string
    OrganizationID string
    FHIRBaseURL   string
}

func New() *Config {
    return &Config{
        Environment:    src.EnvDEV, // or EnvStaging, EnvProd
        ClientID:      os.Getenv("SATUSEHAT_CLIENT_ID"),
        ClientSecret:  os.Getenv("SATUSEHAT_CLIENT_SECRET"),
        OrganizationID: os.Getenv("SATUSEHAT_ORGANIZATION_ID"),
        FHIRBaseURL:   "", // empty = auto-resolve from environment
    }
}
```

---

## Environment Variables Reference

| Variable | Required | Values | Description |
|----------|----------|--------|-------------|
| `SATUSEHAT_ENV` | Yes | `DEV`, `STAGING`, `PROD` | API environment |
| `SATUSEHAT_CLIENT_ID` | Yes | string | OAuth2 client ID |
| `SATUSEHAT_CLIENT_SECRET` | Yes | string | OAuth2 client secret |
| `SATUSEHAT_ORGANIZATION_ID` | Yes | IHS number | Your organization ID |
| `SATUSEHAT_FHIR_BASE_URL` | No | URL | Override FHIR base URL |

---

## Go Module Proxy

The library is hosted on GitHub. Ensure your `go.mod` includes the proxy directive for reliable builds:

```go
module my-satusehat-app

go 1.21

require (
    github.com/ivanwilliammd/satusehat-integration-go v1.0.0
)

replace github.com/ivanwilliammd/satusehat-integration-go => github.com/ivanwilliammd/satusehat-integration-go v1.0.0
```

---

## Verifying Installation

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

    fmt.Println("Organization ID:", client.OrganizationID())   // should print your org IHS
    fmt.Println("FHIR Base URL:", client.FHIRBaseURL())         // should print FHIR base URL

    token, err := client.Token(ctx)
    if err != nil {
        fmt.Println("Token error:", err)
    } else {
        fmt.Println("Token OK:", token != "")
    }
}
```

---

## Satu Sehat Developer Portal Setup

1. Register at https://satusehat.kemkes.go.id/developer
2. Create OAuth2 application (Web Application type)
3. Generate client credentials
4. Request scopes: `read:Patient`, `write:Patient`, `read:Encounter`, `write:Encounter`, etc.
5. Register public key (required for JWT authentication)
6. Whitelist your server IP in the developer portal

---

## Project Structure

```
my-satusehat-app/
├── .env
├── go.mod
├── go.sum
├── main.go
└── config/
    └── satusehat.go
```

---

## Dependencies

The library requires Go 1.21+ and uses only the Go standard library for core functionality. Optional dependencies (for convenience):

| Package | Purpose | Import |
|---------|---------|--------|
| `github.com/joho/godotenv` | Load `.env` files | `godotenv.Load()` |
| `github.com/google/uuid` | UUID generation | `github.com/google/uuid` |
| `github.com/stretchr/testify` | Testing | `github.com/stretchr/testify` |

The library itself has no mandatory external dependencies beyond Go standard library.
