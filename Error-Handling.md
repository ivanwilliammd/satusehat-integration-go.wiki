# Error Handling

Error classification and handling strategies for SATUSEHAT FHIR API integration.

---

## SSResponse Error Detection

```go
resp, err := ss.Post("Patient", patientPayload)
if err != nil {
    // Network/HTTP transport error
    log.Printf("Transport error: %v", err)
    return
}

if !resp.IsSuccess() {
    // API returned non-2xx
    for _, msg := range resp.GetErrorMessages() {
        fmt.Printf("API Error: %s\n", msg)
    }
}
```

---

## ErrorResponse Classification

```go
import "github.com/ivanwilliammd/satusehat-integration-go/src/error"

errResp := error.FromSSResponse(resp)

// Check error category
switch errResp.Category {
case error.ErrCatDuplicate:
    // Resource already exists — check if exists before posting
case error.ErrCatValidation:
    // Field validation failed — check RuleNumber in message
case error.ErrCatTerminology:
    // Code not in valueset — use SATUSEHAT terminology
case error.ErrCatReference:
    // Reference resolution failed — create referenced resource first
case error.ErrCatAuthentication:
    // 401 — refresh token or re-authenticate
case error.ErrCatRateLimit:
    // 429 — wait and retry
case error.ErrCatServer:
    // 5xx — retry with backoff
}
```

---

## Error Categories

| Category | HTTP Status | Description | Action |
|----------|-----------|-------------|--------|
| `Duplicate` | 400 | Resource already sent | Check existence before POST |
| `Validation` | 400 | Missing/invalid field | Fix payload, re-send |
| `Terminology` | 400 | Invalid code | Use SATUSEHAT valueset |
| `Reference` | 400 | Missing referenced resource | Create prerequisite first |
| `Authentication` | 401 | Token expired/invalid | Refresh or re-authenticate |
| `Authorization` | 403 | Insufficient permissions | Check scopes |
| `NotFound` | 404 | Resource not found | Verify IHS number |
| `RateLimit` | 429 | Too many requests | Wait `Retry-After` seconds |
| `Server` | 5xx | Server error | Retry with exponential backoff |
| `Unknown` | — | Unclassified error | Log and investigate |

---

## Parsing OperationOutcome

```go
body := resp.GetBody()
if issues, ok := body["issue"].([]interface{}); ok {
    for _, issue := range issues {
        issueMap := issue.(map[string]interface{})
        severity := issueMap["severity"].(string)
        code := issueMap["code"].(string)
        details := issueMap["details"].(map[string]interface{})["text"].(string)
        
        fmt.Printf("[%s] %s: %s\n", severity, code, details)
        
        if exprs, ok := issueMap["expression"].([]interface{}); ok {
            for _, expr := range exprs {
                fmt.Printf("  Field: %s\n", expr)
            }
        }
    }
}
```

---

## Retry with Error Classification

```go
func SendWithRetry(ss *ssrequest.SSRequest, resource string, payload map[string]interface{}) (*ssresponse.SSResponse, error) {
    for attempt := 0; attempt < ss.MaxRetries; attempt++ {
        resp, err := ss.Post(resource, payload)
        if err != nil {
            // Network error
            time.Sleep(time.Duration(math.Pow(2, float64(attempt))) * time.Second)
            continue
        }
        
        if resp.IsSuccess() {
            return resp, nil
        }
        
        // Classify error
        errResp := error.FromSSResponse(resp)
        
        switch errResp.Category {
        case error.ErrCatDuplicate,
             error.ErrCatValidation,
             error.ErrCatTerminology,
             error.ErrCatReference,
             error.ErrCatAuthorization,
             error.ErrCatNotFound:
            // Non-retryable — return immediately
            return resp, fmt.Errorf("non-retryable error: %v", errResp)
        case error.ErrCatAuthentication:
            // Refresh token and retry
            oauth2.RefreshToken()
            continue
        case error.ErrCatRateLimit, error.ErrCatServer:
            // Retry with backoff
            backoff := time.Duration(math.Pow(2, float64(attempt))) * time.Second
            if backoff > 60*time.Second {
                backoff = 60 * time.Second
            }
            time.Sleep(backoff)
            continue
        }
    }
    return nil, fmt.Errorf("max retries exceeded")
}
```

---

## RateLimiter Integration

```go
import "github.com/ivanwilliammd/satusehat-integration-go/src/ratelimiter"

limiter := ratelimiter.NewRateLimiter(
    ratelimiter.WithRPM(60),    // 60 requests per minute
    ratelimiter.WithBurst(10),  // burst of 10
)

for _, patient := range patients {
    limiter.Wait() // blocks until slot available
    
    resp, err := ss.Post("Patient", patient)
    if err != nil {
        log.Printf("Error: %v", err)
    }
}
```

---

## Logging

```go
import "log/slog"

slog.Info("FHIR API call",
    "method", "POST",
    "resource", "Patient",
    "status", resp.GetHTTPStatus(),
    "duration_ms", elapsed.Milliseconds(),
)

if !resp.IsSuccess() {
    slog.Error("FHIR API error",
        "resource", "Patient",
        "errors", resp.GetErrorMessages(),
    )
}
```

---

## Best Practices

1. **Always check `IsSuccess()`** — don't assume HTTP 200 means success
2. **Extract RuleNumber** from error messages — match against Validation-Rule-Numbers page
3. **Prerequisite chain** — build Organization → Location → Practitioner → Patient → Encounter → Clinical
4. **Retry on 429/5xx** — never retry on 4xx client errors
5. **Use RateLimiter** — prevent 429 by throttling proactively
6. **Bundle transactions** — batch related resources in one request to reduce API calls
