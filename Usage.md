# Usage

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### The flow that matters

A clinical record is always the same walk: **Patient → Encounter → everything else**. Each later resource
references the id of the one before it, and the server rejects a reference it cannot resolve.

```go
oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{Env: "DEV"})
if err != nil {
	log.Fatal(err)
}
ss := ssrequest.NewSSRequest(oauth2, "", "")

// 1. Patient
patient := builder.NewPatientBuilder().
	AddIdentifier(&datatype.Identifier{
		System: "https://fhir.kemkes.go.id/id/nik",
		Value:  "3312345678901234",
		Use:    datatype.Ptr("official"),
	}).
	AddName(&datatype.HumanName{Family: "Sitorus", Given: []string{"John"}, Use: datatype.Ptr(datatype.HumanNameUse("official"))}).
	SetGender("male").
	SetBirthDate("1990-01-15").
	Build()

resp := ss.Post("Patient", patient)
if !resp.IsSuccess() {
	log.Fatal(resp.GetErrorMessages())
}
patientID := resp.GetResourceId()

// 2. Encounter — subject is the Patient id from step 1
encounter := builder.NewEncounterBuilder().
	SetStatus("arrived").
	SetClass(&datatype.Coding{
		System:  "http://terminology.hl7.org/CodeSystem/v3-ActCode",
		Code:    "AMB",
		Display: "ambulatory",
	}).
	SetSubject(&datatype.Reference{Reference: "Patient/" + patientID}).
	SetPeriod(&datatype.Period{Start: datatype.Ptr("2026-11-17T02:00:00+00:00")}). // 09:00 WIB in UTC
	Build()

encResp := ss.Post("Encounter", encounter)
encounterID := encResp.GetResourceId()

// 3. Observation — needs both Patient and Encounter
observation := builder.NewObservationBuilder().
	SetStatus("final").
	AddCategory("vital-signs").
	SetCode("8867-4").
	SetSubject(&datatype.Reference{Reference: "Patient/" + patientID}).
	SetEncounter(&datatype.Reference{Reference: "Encounter/" + encounterID}).
	SetValueQuantity(&datatype.Quantity{
		Value:  datatype.Ptr(80.0),
		Unit:   datatype.Ptr("beats/minute"),
		System: datatype.Ptr("http://unitsofmeasure.org"),
		Code:   datatype.Ptr("/min"),
	}).
	Build()

fmt.Println(ss.Post("Observation", observation).GetResourceId())
```

`datatype.Ptr` exists for exactly this: optional FHIR fields are pointers, and writing a local variable for
each one buries the payload.

### Dates are UTC

SATUSEHAT compares timestamps as instants. Jakarta is UTC+7, so a local `09:00` becomes
`2026-11-17T02:00:00+00:00`. `+07:00` is legal in FHIR but rejected by several rule numbers in practice.

### Searching

```go
resp := ss.Get("Patient", map[string]string{
	"identifier": "https://fhir.kemkes.go.id/id/nik|3312345678901234",
})

if entries, ok := resp.GetBody()["entry"].([]any); ok {
	for _, e := range entries {
		resource := e.(map[string]any)["resource"].(map[string]any)
		fmt.Println(resource["id"])
	}
}
```

`Get` takes the resource path and optional query parameters; paging uses the `next` link, passed whole:

```go
next := "https://api-satusehat-dev.dto.kemkes.go.id/fhir-r4/v1/Patient?_getpages=…"
resp = ss.Get(next)   // a full URL is used as-is
```

### Updating and deleting

```go
ss.Put("Patient/"+patientID, patientWithID)   // replace the whole resource
ss.Patch("Patient/"+patientID, patchBundle)   // partial update
ss.Delete("Encounter/" + encounterID)
```

### Bundles

```go
bundle := builder.NewBundleBuilder("transaction").
	AddEntry(patient, "urn:uuid:1").
	AddEntry(encounter, "urn:uuid:2").
	Build()

ss.PostBundle("", bundle)
```

A transaction Bundle is the only way to send resources that reference each other before any of them has an
id: the server resolves `urn:uuid:` references in one operation.

### Reading responses

```go
resp.GetHttpCode()        // 200 / 201 / 400
resp.IsSuccess()
resp.GetResourceId()      // id of the created or read resource, "" when absent
resp.GetErrorMessages()   // []string from the OperationOutcome
resp.GetBody()            // map[string]any
```

`GetResourceId()` returns an empty string, not an error, when the body has no id — check it before building
a reference with it.

---

## Bahasa Indonesia

### Alur yang paling penting

Rekam klinis selalu berjalan sama: **Patient → Encounter → sisanya**. Setiap resource berikutnya
mereferensikan id resource sebelumnya, dan server menolak referensi yang tidak bisa diselesaikan.

```go
oauth2, err := ssrequest.NewOAuth2Client(ssrequest.OAuth2Config{Env: "DEV"})
if err != nil {
	log.Fatal(err)
}
ss := ssrequest.NewSSRequest(oauth2, "", "")

// 1. Patient
patient := builder.NewPatientBuilder().
	AddIdentifier(&datatype.Identifier{
		System: "https://fhir.kemkes.go.id/id/nik",
		Value:  "3312345678901234",
		Use:    datatype.Ptr("official"),
	}).
	AddName(&datatype.HumanName{Family: "Sitorus", Given: []string{"John"}, Use: datatype.Ptr(datatype.HumanNameUse("official"))}).
	SetGender("male").
	SetBirthDate("1990-01-15").
	Build()

resp := ss.Post("Patient", patient)
if !resp.IsSuccess() {
	log.Fatal(resp.GetErrorMessages())
}
patientID := resp.GetResourceId()

// 2. Encounter — subject adalah id Patient dari langkah 1
encounter := builder.NewEncounterBuilder().
	SetStatus("arrived").
	SetClass(&datatype.Coding{
		System:  "http://terminology.hl7.org/CodeSystem/v3-ActCode",
		Code:    "AMB",
		Display: "ambulatory",
	}).
	SetSubject(&datatype.Reference{Reference: "Patient/" + patientID}).
	SetPeriod(&datatype.Period{Start: datatype.Ptr("2026-11-17T02:00:00+00:00")}). // 09:00 WIB dalam UTC
	Build()

encResp := ss.Post("Encounter", encounter)
encounterID := encResp.GetResourceId()

// 3. Observation — butuh Patient dan Encounter
observation := builder.NewObservationBuilder().
	SetStatus("final").
	AddCategory("vital-signs").
	SetCode("8867-4").
	SetSubject(&datatype.Reference{Reference: "Patient/" + patientID}).
	SetEncounter(&datatype.Reference{Reference: "Encounter/" + encounterID}).
	SetValueQuantity(&datatype.Quantity{
		Value:  datatype.Ptr(80.0),
		Unit:   datatype.Ptr("beats/minute"),
		System: datatype.Ptr("http://unitsofmeasure.org"),
		Code:   datatype.Ptr("/min"),
	}).
	Build()

fmt.Println(ss.Post("Observation", observation).GetResourceId())
```

`datatype.Ptr` ada justru untuk ini: field FHIR opsional bertipe pointer, dan membuat variabel lokal untuk
tiap field akan menenggelamkan payload.

### Tanggal wajib UTC

SATUSEHAT membandingkan stempel waktu sebagai instan. Jakarta UTC+7, jadi `09:00` lokal menjadi
`2026-11-17T02:00:00+00:00`. `+07:00` sah menurut FHIR tetapi ditolak beberapa nomor aturan dalam praktik.

### Pencarian

```go
resp := ss.Get("Patient", map[string]string{
	"identifier": "https://fhir.kemkes.go.id/id/nik|3312345678901234",
})

if entries, ok := resp.GetBody()["entry"].([]any); ok {
	for _, e := range entries {
		resource := e.(map[string]any)["resource"].(map[string]any)
		fmt.Println(resource["id"])
	}
}
```

`Get` menerima path resource dan parameter kueri opsional; penelusuran halaman memakai tautan `next` yang
dikirim utuh:

```go
next := "https://api-satusehat-dev.dto.kemkes.go.id/fhir-r4/v1/Patient?_getpages=…"
resp = ss.Get(next)   // URL penuh dipakai apa adanya
```

### Memperbarui dan menghapus

```go
ss.Put("Patient/"+patientID, patientWithID)   // ganti seluruh resource
ss.Patch("Patient/"+patientID, patchBundle)   // pembaruan sebagian
ss.Delete("Encounter/" + encounterID)
```

### Bundle

```go
bundle := builder.NewBundleBuilder("transaction").
	AddEntry(patient, "urn:uuid:1").
	AddEntry(encounter, "urn:uuid:2").
	Build()

ss.PostBundle("", bundle)
```

Transaction Bundle adalah satu-satunya cara mengirim resource yang saling mereferensikan sebelum ada yang
punya id: server menyelesaikan referensi `urn:uuid:` dalam satu operasi.

### Membaca respons

```go
resp.GetHttpCode()        // 200 / 201 / 400
resp.IsSuccess()
resp.GetResourceId()      // id resource yang dibuat atau dibaca, "" bila tidak ada
resp.GetErrorMessages()   // []string dari OperationOutcome
resp.GetBody()            // map[string]any
```

`GetResourceId()` mengembalikan string kosong, bukan galat, bila body tidak punya id — periksa dulu sebelum
dipakai menyusun referensi.
