# Installation

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### Requirements

- **Go 1.21+** (`go.mod` declares `go 1.21`)
- A SATUSEHAT developer account with OAuth2 client credentials
- **No third-party dependencies.** The module requires nothing outside the standard library — `go.sum`
  is empty, so `go get` pulls one module and no transitive graph.

### Install

```bash
go get github.com/ivanwilliammd/satusehat-integration-go/v4@v4.19.0
```

The `/v4` is part of the module path, not a directory name. Importing without it fails with
`module … found, but does not contain package`, which reads like a missing package and is really a missing
version suffix.

### Verify before writing code

```go
package main

import (
	"fmt"

	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/builder"
)

func main() {
	p := builder.NewPatientBuilder().SetGender("male").Build()
	fmt.Println(p["resourceType"], p["gender"])   // Patient male
}
```

```bash
go run main.go
```

If that prints `Patient male`, the module path, the version suffix and the package layout are all correct.

### Configure

```bash
export SATUSEHAT_ENV=DEV
export CLIENTID_DEV=your_client_id
export CLIENTSECRET_DEV=your_client_secret
export ORGID_DEV=your_organization_ihs_number
```

Or set them in code, which is what containers usually do:

```go
oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{
	Env:            "DEV",
	ClientID:       os.Getenv("SATUSEHAT_CLIENT_ID"),
	ClientSecret:   os.Getenv("SATUSEHAT_CLIENT_SECRET"),
	OrganizationID: os.Getenv("SATUSEHAT_ORGANIZATION_ID"),
})
if err != nil {
	log.Fatal(err)
}
```

Explicit fields win over the environment. `Env` accepts exactly `DEV`, `STG`, `PROD`; anything else returns
an error instead of quietly pointing at DEV.

### Base URL and endpoints

```
DEV   https://api-satusehat-dev.dto.kemkes.go.id
STG   https://api-satusehat-stg.dto.kemkes.go.id
PROD  https://api-satusehat.kemkes.go.id
```

Paths come from two more optional variables: `SATUSEHAT_AUTH_ENDPOINT` (default `/oauth2/v1`) and
`SATUSEHAT_FHIR_ENDPOINT` (default `/fhir-r4/v1`). Override them only for a sandbox or a proxy with a
different layout — `OAuth2Config.BaseURL`, `AuthEndpoint` and `FhirEndpoint` do the same in code.

### Developer portal checklist

1. Register at https://satusehat.kemkes.go.id/developer
2. Create an OAuth2 application (Web Application)
3. Generate client credentials
4. Request scopes — `read:Patient`, `write:Patient`, `read:Encounter`, `write:Encounter`, …
5. Register the public key (required for JWT authentication)
6. Whitelist the server IP that will call the API

### What gets installed

```
github.com/ivanwilliammd/satusehat-integration-go/v4
  src/builder      141 builders
  src/parser       142 parsers
  src/datatype     33 data types + Ptr helper
  src/ssrequest    OAuth2Client, SSRequest
  src/ssresponse   SSResponse, SSValidationError
  src/terminology  code systems and constants
  src/queue        rate limiter, error classifier
  src/r5           R5 mirror of the builders
  src/conformance  R4 element guard
```

No binaries, no code generation step, no `go:generate`. `cmd/satusehat` is a small CLI that is built only
if you ask for it.

---

## Bahasa Indonesia

### Kebutuhan

- **Go 1.21+** (`go.mod` menyatakan `go 1.21`)
- Akun SATUSEHAT developer dengan kredensial OAuth2
- **Tanpa dependensi pihak ketiga.** Modul ini tidak butuh apa pun di luar pustaka standar — `go.sum`
  kosong, jadi `go get` menarik satu modul tanpa graf transitif.

### Pasang

```bash
go get github.com/ivanwilliammd/satusehat-integration-go/v4@v4.19.0
```

`/v4` adalah bagian dari path modul, bukan nama direktori. Mengimpor tanpa itu gagal dengan
`module … found, but does not contain package`, yang terbaca seperti paket hilang padahal sebenarnya akhiran
versi yang hilang.

### Pastikan dulu sebelum menulis kode

```go
package main

import (
	"fmt"

	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/builder"
)

func main() {
	p := builder.NewPatientBuilder().SetGender("male").Build()
	fmt.Println(p["resourceType"], p["gender"])   // Patient male
}
```

```bash
go run main.go
```

Kalau tercetak `Patient male`, path modul, akhiran versi, dan tata letak paket semuanya benar.

### Konfigurasi

```bash
export SATUSEHAT_ENV=DEV
export CLIENTID_DEV=your_client_id
export CLIENTSECRET_DEV=your_client_secret
export ORGID_DEV=your_organization_ihs_number
```

Atau isi di kode, seperti yang biasa dilakukan container:

```go
oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{
	Env:            "DEV",
	ClientID:       os.Getenv("SATUSEHAT_CLIENT_ID"),
	ClientSecret:   os.Getenv("SATUSEHAT_CLIENT_SECRET"),
	OrganizationID: os.Getenv("SATUSEHAT_ORGANIZATION_ID"),
})
if err != nil {
	log.Fatal(err)
}
```

Field eksplisit mengalahkan environment. `Env` hanya menerima `DEV`, `STG`, `PROD`; nilai lain
mengembalikan galat, bukan diam-diam mengarah ke DEV.

### Base URL dan endpoint

```
DEV   https://api-satusehat-dev.dto.kemkes.go.id
STG   https://api-satusehat-stg.dto.kemkes.go.id
PROD  https://api-satusehat.kemkes.go.id
```

Path diambil dari dua variabel opsional lain: `SATUSEHAT_AUTH_ENDPOINT` (bawaan `/oauth2/v1`) dan
`SATUSEHAT_FHIR_ENDPOINT` (bawaan `/fhir-r4/v1`). Timpa hanya untuk sandbox atau proxy dengan tata letak
berbeda — `OAuth2Config.BaseURL`, `AuthEndpoint`, dan `FhirEndpoint` melakukan hal yang sama di kode.

### Daftar periksa portal developer

1. Daftar di https://satusehat.kemkes.go.id/developer
2. Buat aplikasi OAuth2 (Web Application)
3. Buat kredensial klien
4. Minta scope — `read:Patient`, `write:Patient`, `read:Encounter`, `write:Encounter`, …
5. Daftarkan public key (wajib untuk autentikasi JWT)
6. Whitelist IP server yang akan memanggil API

### Apa yang terpasang

```
github.com/ivanwilliammd/satusehat-integration-go/v4
  src/builder      141 builder
  src/parser       142 parser
  src/datatype     33 tipe data + helper Ptr
  src/ssrequest    OAuth2Client, SSRequest
  src/ssresponse   SSResponse, SSValidationError
  src/terminology  code system dan konstanta
  src/queue        rate limiter, error classifier
  src/r5           cermin R5 untuk builder
  src/conformance  penjaga elemen R4
```

Tanpa biner, tanpa langkah pembangkitan kode, tanpa `go:generate`. `cmd/satusehat` adalah CLI kecil yang
hanya dibangun bila diminta.
