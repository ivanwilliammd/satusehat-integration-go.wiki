# Features

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

![Go 1.21+](https://img.shields.io/badge/Go-1.21%2B-00ADD8?style=flat-square&logo=go&logoColor=white)
![FHIR R4](https://img.shields.io/badge/FHIR-R4-0077B6?style=flat-square)

---

## English

### What is in the module

Measured from the tree:

```
141  builders            src/builder/       func New<Resource>Builder(
142  parsers             src/parser/        func New<Resource>Parser(
 33  data types          src/datatype/      structs + Ptr[T] helper
 27  terminology modules src/terminology/
  8  queue modules       src/queue/
141  R5 builder modules  src/r5/builder/
495  test functions      *_test.go
  0  third-party deps    go.mod requires nothing
```

### The four layers

```
datatype              builder                     ssrequest                SATUSEHAT API
&datatype.Identifier  NewPatientBuilder()         ss.Post("Patient", …)    POST /fhir-r4/v1/Patient
&datatype.HumanName → AddName(…)              →   resp.IsSuccess()         GET  /fhir-r4/v1/Patient/{id}
&datatype.Quantity    SetValueQuantity(…)         resp.GetResourceId()
                      Build() → map[string]any
```

1. **Data types** — 33 structs mirroring the PHP classes field by field, plus `Ptr[T]` so an optional
   field can be set without a local variable per field.
2. **Builders** — `New<Resource>Builder()` and exported setters; `Build()` returns `map[string]any`.
3. **HTTP** — `SSRequest` with token refresh, retry and a configurable HTTP client.
4. **Responses** — `SSResponse` and `SSValidationError`.

### Correctness features

- **R4 element guard** (`src/conformance`) so an element outside the specification can be caught before
  the request leaves the process.
- **Retry classification** — `queue.Classify` returns `Retryable`, so a queue never has to guess which
  400s are worth retrying.
- **R5 mirror** — 141 builder modules for the newer specification, additive; R4 imports keep working.
- **No dependencies at all** — the module builds with the standard library alone, which is why it can be
  dropped into a locked-down build environment without a vendor directory.

### Known asymmetries, measured rather than glossed over

- **`List` has a builder and no parser**; **`DeviceDispense` has a parser and no builder**.
- **Seven builder names are not FHIR R4 resources** (`BillingStatus`, `ChargeItemResponse`,
  `GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide`).
- **Rule numbers are parsed from message text**, not mapped through a catalogue: `GetRuleInfo` answers only
  for numbers present in that response. The PHP and Python ports ship the 558-entry map.
- **R5 builders are 141 here vs 144 in Python** — same resources, different grouping of the additional
  modules; the R4 surface, which is what a server validates, is identical.

---

## Bahasa Indonesia

### Isi modul

Diukur dari kode sumber:

```
141  builder             src/builder/       func New<Resource>Builder(
142  parser              src/parser/        func New<Resource>Parser(
 33  tipe data           src/datatype/      struct + helper Ptr[T]
 27  modul terminologi   src/terminology/
  8  modul antrean       src/queue/
141  modul builder R5    src/r5/builder/
495  fungsi uji          *_test.go
  0  dependensi pihak ketiga   go.mod tidak membutuhkan apa pun
```

### Empat lapisan

```
datatype              builder                     ssrequest                API SATUSEHAT
&datatype.Identifier  NewPatientBuilder()         ss.Post("Patient", …)    POST /fhir-r4/v1/Patient
&datatype.HumanName → AddName(…)              →   resp.IsSuccess()         GET  /fhir-r4/v1/Patient/{id}
&datatype.Quantity    SetValueQuantity(…)         resp.GetResourceId()
                      Build() → map[string]any
```

1. **Tipe data** — 33 struct yang mencerminkan kelas PHP field demi field, ditambah `Ptr[T]` agar field
   opsional bisa diisi tanpa variabel lokal untuk tiap field.
2. **Builder** — `New<Resource>Builder()` dan setter yang diekspor; `Build()` mengembalikan
   `map[string]any`.
3. **HTTP** — `SSRequest` dengan penyegaran token, ulangan, dan HTTP client yang bisa diganti.
4. **Respons** — `SSResponse` dan `SSValidationError`.

### Fitur kebenaran data

- **Penjaga elemen R4** (`src/conformance`) supaya elemen di luar spesifikasi tertangkap sebelum permintaan
  keluar dari proses.
- **Klasifikasi ulangan** — `queue.Classify` mengembalikan `Retryable`, jadi antrean tidak perlu menebak 400
  mana yang layak diulang.
- **Cermin R5** — 141 modul builder untuk spesifikasi yang lebih baru, aditif; impor R4 tetap bekerja.
- **Tanpa dependensi sama sekali** — modul ini dibangun hanya dengan pustaka standar, karena itu bisa
  dimasukkan ke lingkungan build terkunci tanpa direktori vendor.

### Asimetri yang diketahui, diukur bukan disembunyikan

- **`List` punya builder tanpa parser**; **`DeviceDispense` punya parser tanpa builder**.
- **Tujuh nama builder bukan resource FHIR R4** (`BillingStatus`, `ChargeItemResponse`, `GenomicStudy`,
  `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide`).
- **Nomor aturan diambil dari teks pesan**, bukan dipetakan lewat katalog: `GetRuleInfo` hanya menjawab
  nomor yang ada di respons itu. Port PHP dan Python membawa peta 558 entri.
- **Builder R5 di sini 141, di Python 144** — resource-nya sama, pengelompokan modul tambahannya berbeda;
  permukaan R4, yang divalidasi server, identik.
