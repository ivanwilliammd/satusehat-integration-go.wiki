# SSRequest & SSResponse

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

`SSRequest` is the HTTP layer; `SSResponse` wraps what comes back.

### Constructing SSRequest

```go
oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{Env: "DEV"})
if err != nil {
	log.Fatal(err)
}

ss := ssrequest.NewSSRequest(oauth2, "", "")   // base URL and token come from oauth2
```

The signature is `NewSSRequest(oauth2 *OAuth2Client, token string, baseURL string, configs ...SSRequestConfig)`.
Empty strings mean "take it from `oauth2`" — `oauth2.FhirURL` for the base URL, `oauth2.Token()` for the
token. Passing a token without an `oauth2` object is supported and is how static tokens are used:

```go
ss := ssrequest.NewSSRequest(nil, "your-bearer-token",
	"https://api-satusehat-dev.dto.kemkes.go.id/fhir-r4/v1")
```

### Tuning

```go
retries := 3

ss := ssrequest.NewSSRequest(oauth2, "", "", ssrequest.SSRequestConfig{
	Timeout:    30 * time.Second,     // default 30s
	MaxRetries: &retries,             // default 5
	Headers:    map[string]string{"X-Request-Id": "…"},
	HTTPClient: customClient,         // optional
	SleepFunc:  func(time.Duration) {}, // tests: skip the backoff
})
```

`MaxRetries` is a pointer so that zero is distinguishable from "not set" — `&retries` with `retries = 0`
really means no retry.

### Methods

```go
ss.Get("Patient", map[string]string{"name": "Sitorus"})
ss.Get("Patient/abc-123")
ss.Post("Patient", patient)
ss.Put("Patient/abc-123", patient)
ss.Delete("Encounter/xyz-789")
ss.Patch("Patient/abc-123", patchPayload)
ss.PatchFhirPath("Patient/abc-123", fhirPathPayload)
ss.PostBundle("", bundlePayload)
```

The first argument is the path after the base URL; a full `https://` URL is used as-is, which is how a
search `next` link is followed.

### SSResponse

```go
resp.GetHttpCode() int
resp.GetBody() map[string]any
resp.GetContent() string
resp.IsSuccess() bool          // 2xx
resp.IsError() bool
resp.GetErrorMessages() []string
resp.GetResourceId() string    // "" when the body has no id
resp.Get(resourceType string) string
```

```go
resp := ss.Post("Patient", patient)

if resp.IsSuccess() {
	fmt.Println("id:", resp.GetResourceId())
} else {
	fmt.Println(resp.GetHttpCode(), resp.GetErrorMessages())
}
```

`NewSSResponse(httpCode, body, content)` builds one directly, which is what the tests do instead of mocking
a server.

### What happens inside

- Token from `oauth2.Token()` (50-minute cache) unless `token` was passed.
- A 401 refreshes the token once and replays the request once.
- 429, 5xx, 408 and network errors are retried up to `MaxRetries`, honouring `Retry-After`.
- `SleepFunc` exists so a retry test does not spend real seconds.

---

## Bahasa Indonesia

`SSRequest` adalah lapisan HTTP; `SSResponse` membungkus jawabannya.

### Membuat SSRequest

```go
oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{Env: "DEV"})
if err != nil {
	log.Fatal(err)
}

ss := ssrequest.NewSSRequest(oauth2, "", "")   // base URL dan token diambil dari oauth2
```

Signature-nya `NewSSRequest(oauth2 *OAuth2Client, token string, baseURL string, configs ...SSRequestConfig)`.
String kosong berarti "ambil dari `oauth2`" — `oauth2.FhirURL` untuk base URL, `oauth2.Token()` untuk token.
Memberi token tanpa objek `oauth2` juga didukung, dan begitulah token statis dipakai:

```go
ss := ssrequest.NewSSRequest(nil, "your-bearer-token",
	"https://api-satusehat-dev.dto.kemkes.go.id/fhir-r4/v1")
```

### Penyetelan

```go
retries := 3

ss := ssrequest.NewSSRequest(oauth2, "", "", ssrequest.SSRequestConfig{
	Timeout:    30 * time.Second,     // bawaan 30 detik
	MaxRetries: &retries,             // bawaan 5
	Headers:    map[string]string{"X-Request-Id": "…"},
	HTTPClient: customClient,         // opsional
	SleepFunc:  func(time.Duration) {}, // uji: lewati jeda backoff
})
```

`MaxRetries` berupa pointer supaya nol bisa dibedakan dari "tidak diisi" — `&retries` dengan `retries = 0`
benar-benar berarti tanpa ulangan.

### Metode

```go
ss.Get("Patient", map[string]string{"name": "Sitorus"})
ss.Get("Patient/abc-123")
ss.Post("Patient", patient)
ss.Put("Patient/abc-123", patient)
ss.Delete("Encounter/xyz-789")
ss.Patch("Patient/abc-123", patchPayload)
ss.PatchFhirPath("Patient/abc-123", fhirPathPayload)
ss.PostBundle("", bundlePayload)
```

Argumen pertama adalah path setelah base URL; URL `https://` penuh dipakai apa adanya — begitulah tautan
`next` hasil pencarian diikuti.

### SSResponse

```go
resp.GetHttpCode() int
resp.GetBody() map[string]any
resp.GetContent() string
resp.IsSuccess() bool          // 2xx
resp.IsError() bool
resp.GetErrorMessages() []string
resp.GetResourceId() string    // "" bila body tidak punya id
resp.Get(resourceType string) string
```

```go
resp := ss.Post("Patient", patient)

if resp.IsSuccess() {
	fmt.Println("id:", resp.GetResourceId())
} else {
	fmt.Println(resp.GetHttpCode(), resp.GetErrorMessages())
}
```

`NewSSResponse(httpCode, body, content)` membangunnya langsung, dan itulah yang dipakai uji alih-alih
memalsukan server.

### Yang terjadi di dalam

- Token dari `oauth2.Token()` (cache 50 menit) kecuali `token` diberikan.
- 401 menyegarkan token sekali dan mengirim ulang permintaan sekali.
- 429, 5xx, 408, dan galat jaringan diulang sampai `MaxRetries`, menghormati `Retry-After`.
- `SleepFunc` ada supaya uji ulangan tidak menghabiskan detik sungguhan.
