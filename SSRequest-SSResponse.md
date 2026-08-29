# SSRequest & SSResponse

HTTP client for SATUSEHAT FHIR API with OAuth2 token management, automatic retry, and typed response parsing.

---

## SSRequest

```go
import "github.com/ivanwilliammd/satusehat-integration-go/src/ssrequest"

type SSRequest struct {
    BaseURL  string
    Token    string
    Client   *http.Client
    OAuth2   *OAuth2Client
    MaxRetries int
}

func NewSSRequest(baseURL, token string) *SSRequest
func NewSSRequestWithOAuth2(oauth2 *OAuth2Client) *SSRequest
```

### Constructor

| Param | Type | Description |
|-------|------|-------------|
| `baseURL` | `string` | FHIR base URL (e.g. `https://api-satusehat.kemkes.go.id/fhir-r4/v1`) |
| `token` | `string` | Bearer token (bypasses OAuth) |
| `oauth2` | `*OAuth2Client` | Auto-resolves token + baseUrl from OAuth flow |

### HTTP Methods

```go
ss := ssrequest.NewSSRequest(baseURL, token)

// GET (search)
resp, err := ss.Get("Patient", url.Values{"name": {"John"}})

// GET (read by ID)
resp, err := ss.Get("Patient/abc-123", nil)

// POST (create)
resp, err := ss.Post("Patient", patientPayload)

// PUT (update/replace)
resp, err := ss.Put("Patient/abc-123", patientPayload)

// DELETE
resp, err := ss.Delete("Encounter/xyz-789")
```

### URL Building

- Relative path: appended to baseURL
- Absolute URL (`http://`/`https://`): used as-is
- Query params: via `url.Values` or `?key=value`

---

## SSResponse

```go
type SSResponse struct {
    HTTPCode int
    Body     map[string]interface{}
    Content  string
}

func (r *SSResponse) IsSuccess() bool          // true if 200-299
func (r *SSResponse) IsError() bool            // true if not 200-299
func (r *SSResponse) GetHTTPStatus() int
func (r *SSResponse) GetBody() map[string]interface{}
func (r *SSResponse) GetErrorMessages() []string // extracts OperationOutcome messages
func (r *SSResponse) GetResourceId() string     // extracts created resource ID
func (r *SSResponse) Get(key string) string     // alias for GetResourceId()
```

### Usage

```go
resp, err := ss.Post("Patient", patientPayload)
if err != nil {
    log.Fatal(err)
}

if resp.IsSuccess() {
    patientId := resp.GetResourceId()
    fmt.Printf("Created Patient/%s\n", patientId)
} else {
    for _, msg := range resp.GetErrorMessages() {
        fmt.Printf("Error: %s\n", msg)
    }
}
```

### GetResourceId() Resolution

1. `body["id"]` — standard resource create/read response
2. `Bundle.link[?].url` — extract ID from self link
3. `Bundle.entry[0].resource.id` — first entry in Bundle response
4. `nil` — not found

---

## Retry Behavior

SSRequest handles retries automatically based on HTTP status code:

### 401 Unauthorized
- **Trigger**: Server returns 401
- **Action**: If OAuth2 token auto-refresh is enabled:
  1. Call `RefreshToken()`
  2. Null out cached token
  3. Wait `2^retryCount` seconds (exponential backoff)
  4. Retry original request with fresh token
- **Max retries**: `MaxRetries` (default 5)
- **Fallback**: Return SSResponse with 401 code after max retries

### 429 Rate Limited
- **Trigger**: Server returns 429
- **Action**:
  1. Read `Retry-After` header
  2. If present: sleep for that many seconds
  3. If absent: sleep `2^retryCount` seconds
  4. Retry original request
- **Cap**: Sleep capped at 60 seconds

### 5xx Server Error
- **Trigger**: Server returns 500, 502, 503, 504, etc.
- **Action**:
  1. Increment retry count
  2. Sleep `2^retryCount` seconds (exponential backoff)
  3. Retry original request
- **Cap**: Sleep capped at 60 seconds

### Retry Summary

| Status | Condition | Sleep Strategy | Max Retries |
|--------|-----------|---------------|-------------|
| 401 | Unauthorized | `2^retryCount` sec, refresh token | `MaxRetries` (default 5) |
| 429 | Rate Limited | `Retry-After` header or `2^retryCount` sec | `MaxRetries` |
| 5xx | Server Error | `2^retryCount` sec | `MaxRetries` |
| 4xx (other) | Client Error | No retry | — |

---

## Full Example: Create Patient + Encounter in Bundle

```go
package main

import (
    "fmt"
    "log"

    "github.com/google/uuid"
    "github.com/ivanwilliammd/satusehat-integration-go/src/builder"
    "github.com/ivanwilliammd/satusehat-integration-go/src/ssrequest"
)

func main() {
    baseURL := "https://api-satusehat.kemkes.go.id/fhir-r4/v1"
    token := "your-bearer-token-here"

    ss := ssrequest.NewSSRequest(baseURL, token)

    patientId := uuid.New().String()
    patient := builder.NewPatientBuilder().
        SetNik("3312345678901234").
        SetName("Doe", []string{"John"}, "", "", "", "official").
        SetGender("male").
        SetBirthDate("1990-01-15").
        SetActive(true).
        Build()

    encounterId := uuid.New().String()
    encounter := builder.NewEncounterBuilder().
        SetStatus("finished").
        SetClass(
            "http://terminology.hl7.org/CodeSystem/v3-ActCode",
            "IMP",
            "inpatient encounter",
        ).
        SetPatient("urn:uuid:" + patientId).
        SetServiceProvider("Organization/" + orgId).
        SetPeriod("2024-01-15T08:00:00+00:00", "2024-01-15T12:00:00+00:00").
        Build()

    bundle := builder.NewBundleBuilder().
        SetType("transaction").
        SetTimestamp("2024-01-15T08:00:00+00:00").
        AddEntry(map[string]interface{}{
            "fullUrl": "urn:uuid:" + patientId,
            "resource": patient,
            "request": map[string]string{"method": "POST", "url": "Patient"},
        }).
        AddEntry(map[string]interface{}{
            "fullUrl": "urn:uuid:" + encounterId,
            "resource": encounter,
            "request": map[string]string{"method": "POST", "url": "Encounter"},
        }).
        Build()

    resp, err := ss.Post("", bundle) // Bundle to root FHIR endpoint
    if err != nil {
        log.Fatal(err)
    }

    if resp.IsSuccess() {
        fmt.Println("Bundle created successfully")
    } else {
        fmt.Println("Errors:")
        for _, msg := range resp.GetErrorMessages() {
            fmt.Printf(" - %s\n", msg)
        }
    }
}
```

---

## OAuth2Client

```go
import "github.com/ivanwilliammd/satusehat-integration-go/src/oauth2"

oauth2 := oauth2.NewOAuth2Client(
    clientID,
    clientSecret,
    baseURL,
)

// Get token (auto-refreshes)
token, err := oauth2.GetToken()
```
