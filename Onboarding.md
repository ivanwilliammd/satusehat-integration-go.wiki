# Onboarding (Go)

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### Install

```bash
go get github.com/ivanwilliammd/satusehat-integration-go/v4@v4.19.0
```

`go: module github.com/ivanwilliammd/satusehat-integration-go/v4@v4.19.0 found, but does not contain
package` means you imported a path without the `/v4` module root — the module is versioned, the import must
carry it:

```go
import (
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/builder"
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/datatype"
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/ssrequest"
)
```

### Configure

```bash
export SATUSEHAT_ENV=DEV
export CLIENTID_DEV=your_client_id
export CLIENTSECRET_DEV=your_client_secret
export ORGID_DEV=your_organization_ihs_number
```

The suffix follows the environment: `DEV` reads `CLIENTID_DEV`, `STG` reads `CLIENTID_STG`, `PROD` reads
`CLIENTID_PROD`. `SATUSEHAT_ENV` accepts exactly `DEV`, `STG`, `PROD`; anything else returns an error from
`NewOAuth2Client` instead of silently pointing at DEV.

### Token

```go
oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{Env: "DEV"})
if err != nil {
	log.Fatal(err)
}

token, err := oauth2.Token()   // cached for 50 minutes
if err != nil {
	log.Fatal(err)
}
fmt.Println("token length:", len(token))
```

### First POST

```go
package main

import (
	"fmt"
	"log"

	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/builder"
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/datatype"
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/ssrequest"
)

func main() {
	oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{Env: "DEV"})
	if err != nil {
		log.Fatal(err)
	}

	// base URL and token are taken from oauth2 when both arguments are empty
	ss := ssrequest.NewSSRequest(oauth2, "", "")

	official := "official"
	officialName := datatype.HumanNameUse("official")

	patient := builder.NewPatientBuilder().
		AddIdentifier(&datatype.Identifier{
			System: "https://fhir.kemkes.go.id/id/nik",
			Value:  "3312345678901234",
			Use:    &official,
		}).
		AddName(&datatype.HumanName{Family: "Sitorus", Given: []string{"John"}, Use: &officialName}).
		SetGender("male").
		SetBirthDate("1990-01-15").
		Build()

	resp := ss.Post("Patient", patient)
	if !resp.IsSuccess() {
		for _, message := range resp.GetErrorMessages() {
			fmt.Println("error:", message)
		}
		return
	}

	fmt.Println("Patient id:", resp.GetResourceId())
}
```

### Next steps

- **Usage** — the Patient → Encounter → Observation walk
- **PayloadBuilder** — 141 builders and their setters
- **FHIR-Resources** — what exists, and what only exists in one direction
- **SSRequest-SSResponse** — retry, token refresh, response fields
- **Error-Handling** — classifying a rejection
- **Validation-Rule-Numbers** — the rule catalogue

---

## Bahasa Indonesia

### Pasang

```bash
go get github.com/ivanwilliammd/satusehat-integration-go/v4@v4.19.0
```

`go: module … found, but does not contain package` berarti Anda mengimpor path tanpa akar modul `/v4` —
modul ini berversi, impornya harus membawa versi:

```go
import (
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/builder"
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/datatype"
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/ssrequest"
)
```

### Konfigurasi

```bash
export SATUSEHAT_ENV=DEV
export CLIENTID_DEV=your_client_id
export CLIENTSECRET_DEV=your_client_secret
export ORGID_DEV=your_organization_ihs_number
```

Akhiran mengikuti environment: `DEV` membaca `CLIENTID_DEV`, `STG` membaca `CLIENTID_STG`, `PROD` membaca
`CLIENTID_PROD`. `SATUSEHAT_ENV` hanya menerima `DEV`, `STG`, `PROD`; nilai lain mengembalikan galat dari
`NewOAuth2Client`, bukan diam-diam mengarah ke DEV.

### Token

```go
oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{Env: "DEV"})
if err != nil {
	log.Fatal(err)
}

token, err := oauth2.Token()   // disimpan 50 menit
if err != nil {
	log.Fatal(err)
}
fmt.Println("panjang token:", len(token))
```

### POST pertama

```go
package main

import (
	"fmt"
	"log"

	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/builder"
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/datatype"
	"github.com/ivanwilliammd/satusehat-integration-go/v4/src/ssrequest"
)

func main() {
	oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{Env: "DEV"})
	if err != nil {
		log.Fatal(err)
	}

	// base URL dan token diambil dari oauth2 bila kedua argumen kosong
	ss := ssrequest.NewSSRequest(oauth2, "", "")

	official := "official"
	officialName := datatype.HumanNameUse("official")

	patient := builder.NewPatientBuilder().
		AddIdentifier(&datatype.Identifier{
			System: "https://fhir.kemkes.go.id/id/nik",
			Value:  "3312345678901234",
			Use:    &official,
		}).
		AddName(&datatype.HumanName{Family: "Sitorus", Given: []string{"John"}, Use: &officialName}).
		SetGender("male").
		SetBirthDate("1990-01-15").
		Build()

	resp := ss.Post("Patient", patient)
	if !resp.IsSuccess() {
		for _, message := range resp.GetErrorMessages() {
			fmt.Println("galat:", message)
		}
		return
	}

	fmt.Println("Patient id:", resp.GetResourceId())
}
```

### Langkah berikutnya

- **Usage** — alur Patient → Encounter → Observation
- **PayloadBuilder** — 141 builder dan setter-nya
- **FHIR-Resources** — apa yang ada, dan apa yang hanya satu arah
- **SSRequest-SSResponse** — ulangan, penyegaran token, field respons
- **Error-Handling** — mengelompokkan penolakan
- **Validation-Rule-Numbers** — katalog aturan
