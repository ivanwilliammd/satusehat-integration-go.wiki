# Error handling

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### Reading a response

```go
resp := ss.Post("Patient", patient)

if !resp.IsSuccess() {
	fmt.Println(resp.GetHttpCode())        // 400
	for _, message := range resp.GetErrorMessages() {
		fmt.Println(message)
	}
}
```

`GetHttpCode()`, `GetBody()`, `GetContent()`, `IsSuccess()`, `IsError()`, `GetErrorMessages()`,
`GetResourceId()`, `Get(resourceType)`.

### Classifying

```go
import "github.com/ivanwilliammd/satusehat-integration-go/v4/src/queue"

c := queue.Classify(resp.GetHttpCode(), resp.GetBody())

c.Category    // queue.CatValidationError
c.Retryable   // false
c.Status      // queue status to apply
c.Detail      // extracted from the FHIR issues, or a generic sentence
```

`queue.Classify` takes the body as an optional variadic argument; `queue.ClassifyWithBody` is the explicit
form when you always have one.

| Constant | HTTP | Meaning | Action |
|---|---|---|---|
| `queue.CatSuccess` | 2xx | Accepted | — |
| `queue.CatInvalidRequest` | 400 | Malformed request | Fix the payload |
| `queue.CatUnauthorized` | 401 | Token expired or wrong | `oauth2.RefreshToken()` |
| `queue.CatForbidden` | 403 | Insufficient scope | Check the client's scopes |
| `queue.CatNotFound` | 404 | Resource not found | Verify the IHS number |
| `queue.CatConflict` | 409 / 412 | Already exists, or changed | Read it back, then decide |
| `queue.CatValidationError` | 422 | Field-level rejection | Fix the field named in `Detail` |
| `queue.CatRateLimited` | 429 | Too many requests | Wait, then retry |
| `queue.CatServerError` | 5xx | Server-side failure | Retry with backoff |
| `queue.CatNetworkError` | timeout / 408 | No answer | Retry |
| `queue.CatUnexpected` | other | Unclassified | Log the body |

Both spellings exist — `CatSuccess` and `CAT_SUCCESS` are the same string constant, kept so code ported
from PHP keeps compiling.

### Parsing the OperationOutcome yourself

```go
for _, issue := range resp.GetBody()["issue"].([]any) {
	m := issue.(map[string]any)
	fmt.Println(m["severity"], m["code"])
}
```

Guard the type assertion: a body that is not an OperationOutcome will not have `issue` as `[]any`, and an
unguarded assertion panics — use `issues, ok := resp.GetBody()["issue"].([]any)`.

### Rule numbers

```go
import "github.com/ivanwilliammd/satusehat-integration-go/v4/src/ssresponse"

verr := ssresponse.FromResponse(resp)
verr.GetRuleNumbers()      // []int{10101}
verr.GetAffectedPaths()    // []string{"Patient.identifier[0].value"}
verr.IsDuplicate()
verr.IsDateTimeError()
verr.GetSummary()
```

This port extracts rule numbers from the message text (`RuleNumber: <n>`) rather than carrying a rule
catalogue, so `GetRuleInfo` answers only what the response itself contained. The catalogue lives in
**Validation-Rule-Numbers**.

### Retry policy that will not make things worse

- Retry only when `c.Retryable` is true.
- Honour `Retry-After` on 429 instead of a fixed sleep.
- A 409 duplicate is a **success** for an idempotent sender — read the existing resource instead of posting
  again.

---

## Bahasa Indonesia

### Membaca respons

```go
resp := ss.Post("Patient", patient)

if !resp.IsSuccess() {
	fmt.Println(resp.GetHttpCode())        // 400
	for _, message := range resp.GetErrorMessages() {
		fmt.Println(message)
	}
}
```

`GetHttpCode()`, `GetBody()`, `GetContent()`, `IsSuccess()`, `IsError()`, `GetErrorMessages()`,
`GetResourceId()`, `Get(resourceType)`.

### Mengelompokkan galat

```go
import "github.com/ivanwilliammd/satusehat-integration-go/v4/src/queue"

c := queue.Classify(resp.GetHttpCode(), resp.GetBody())

c.Category    // queue.CatValidationError
c.Retryable   // false
c.Status      // status antrean yang berlaku
c.Detail      // diambil dari issue FHIR, atau kalimat umum
```

`queue.Classify` menerima body sebagai argumen variadik opsional; `queue.ClassifyWithBody` adalah bentuk
eksplisit bila body selalu ada.

| Konstanta | HTTP | Arti | Tindakan |
|---|---|---|---|
| `queue.CatSuccess` | 2xx | Diterima | — |
| `queue.CatInvalidRequest` | 400 | Permintaan cacat | Perbaiki payload |
| `queue.CatUnauthorized` | 401 | Token kedaluwarsa/salah | `oauth2.RefreshToken()` |
| `queue.CatForbidden` | 403 | Scope kurang | Periksa scope klien |
| `queue.CatNotFound` | 404 | Resource tidak ada | Pastikan nomor IHS |
| `queue.CatConflict` | 409 / 412 | Sudah ada, atau berubah | Baca ulang, lalu tentukan |
| `queue.CatValidationError` | 422 | Ditolak per field | Perbaiki field yang disebut `Detail` |
| `queue.CatRateLimited` | 429 | Terlalu banyak permintaan | Tunggu, lalu ulangi |
| `queue.CatServerError` | 5xx | Gagal di sisi server | Ulangi dengan backoff |
| `queue.CatNetworkError` | timeout / 408 | Tidak ada jawaban | Ulangi |
| `queue.CatUnexpected` | lain | Belum terklasifikasi | Catat body |

Kedua ejaan tersedia — `CatSuccess` dan `CAT_SUCCESS` adalah konstanta string yang sama, dipertahankan agar
kode hasil port dari PHP tetap bisa dikompilasi.

### Membaca OperationOutcome sendiri

```go
for _, issue := range resp.GetBody()["issue"].([]any) {
	m := issue.(map[string]any)
	fmt.Println(m["severity"], m["code"])
}
```

Jaga type assertion-nya: body yang bukan OperationOutcome tidak punya `issue` bertipe `[]any`, dan
assertion tanpa penjaga akan panic — pakai `issues, ok := resp.GetBody()["issue"].([]any)`.

### Nomor aturan

```go
import "github.com/ivanwilliammd/satusehat-integration-go/v4/src/ssresponse"

verr := ssresponse.FromResponse(resp)
verr.GetRuleNumbers()      // []int{10101}
verr.GetAffectedPaths()    // []string{"Patient.identifier[0].value"}
verr.IsDuplicate()
verr.IsDateTimeError()
verr.GetSummary()
```

Port ini mengambil nomor aturan dari teks pesan (`RuleNumber: <n>`), bukan dari katalog aturan, jadi
`GetRuleInfo` hanya menjawab apa yang ada di respons itu sendiri. Katalognya ada di
**Validation-Rule-Numbers**.

### Kebijakan ulang yang tidak memperburuk keadaan

- Ulangi hanya bila `c.Retryable` benar.
- Hormati `Retry-After` pada 429, jangan tidur dengan durasi tetap.
- Duplikat 409 adalah **sukses** bagi pengirim idempoten — baca resource yang sudah ada, jangan kirim
  ulang.
