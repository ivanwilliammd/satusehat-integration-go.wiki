# FHIR data types

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

33 structs in `src/datatype/`, mirroring the PHP data type classes field by field.

```go
ident := &datatype.Identifier{
	System: "https://fhir.kemkes.go.id/id/nik",
	Value:  "3312345678901234",
	Use:    datatype.Ptr("official"),
}

name := &datatype.HumanName{
	Family: "Sitorus",
	Given:  []string{"John"},
	Use:    datatype.Ptr(datatype.HumanNameUse("official")),
}
```

### Conventions

- **Optional fields are pointers** — `*string`, `*float64`, `*bool`, or a named type such as
  `*datatype.HumanNameUse`. That is what distinguishes "omitted" from "zero value" in the JSON, which
  matters: a `Period` with `Start: nil` is a different resource from one with `Start: ""`.
- **`datatype.Ptr[T](v)`** exists so the pointer requirement does not turn a payload into a block of
  temporaries:

  ```go
  Value: datatype.Ptr(80.0), Unit: datatype.Ptr("beats/minute")
  ```
- **`ToArray()`** returns `map[string]interface{}` and drops empty values; builders call it when they
  attach a data type.
- **No validation.** `Identifier` accepts any string in `Value`; the server decides whether it is a valid
  NIK.
- **Structs are values, passed by pointer** — `AddIdentifier(*datatype.Identifier)`. Reusing one struct
  across two builders is safe because the builder copies its output, but mutating it afterwards changes
  both payloads.

Field names below stay in English: they are English in the FHIR specification, and translating the
description while leaving the name would create two vocabularies for one field.

| Struct | Fields (first four) |
|---|---|
| `Period` | Start *string, End *string |
| `Address` | Use *string, Type *string, Text *string, Line []string |
| `ContactPoint` | System *ContactPointSystem, Value *string, Use *ContactPointUse, Rank *int |
| `Age` | — |
| `Annotation` | AuthorReference *Reference, AuthorString *string, Time *string, Text string |
| `Attachment` | ContentType *string, Language *string, Data *string, URL *string |
| `Count` | — |
| `DataRequirement` | Type *string, Profile []string, Subject interface, CodeFilter []map[string]interface |
| `Identifier` | Use *string, System string, Value string, Type *CodeableConcept |
| `HumanName` | Use *HumanNameUse, Text string, Family string, Given []string |
| `Coding` | System string, Version string, Code string, Display string |
| `CodeableConcept` | Coding []Coding, Text string |
| `Reference` | Reference string, Type string, Identifier *Identifier, Display string |
| `ParameterComponent` | Name string, ValueKey string, Value interface, Resource interface |
| `Distance` | — |
| `Dosage` | Sequence *int, Text *string, Timing *Timing, AsNeeded interface |
| `DosageDoseAndRate` | Type *CodeableConcept, Dose interface, Rate interface |
| `Duration` | — |
| `Expression` | Description *string, Language *string, Expression *string, Reference *string |
| `Extension` | URL string, Value interface |
| `Money` | Value *float64, Currency *string |
| `Narrative` | Status *string, Div *string |
| `ParameterDefinition` | Name *string, Use *string, Min *int, Max *string |
| `Quantity` | Value *float64, Comparator *string, Unit *string, System *string |
| `Range` | Low *Quantity, High *Quantity |
| `Ratio` | Numerator *Quantity, Denominator *Quantity |
| `RelatedArtifact` | Type *string, Label *string, Display *string, Citation *string |
| `SampledData` | Origin *Quantity, Period *float64, Factor *float64, LowerLimit *float64 |
| `Signature` | Type []Coding, When *string, Who *Reference, OnBehalfOf *Reference |
| `SimpleQuantity` | — |
| `Timing` | Event []string, Repeat *TimingRepeat, Code *CodeableConcept |
| `TimingRepeat` | Bounds interface, Count *int, CountMax *int, Duration *float64 |
| `TriggerDefinition` | Type *string, EventName *string, EventTiming interface, EventData *DataRequirement |

---

## Bahasa Indonesia

33 struct di `src/datatype/`, mencerminkan kelas tipe data PHP field demi field.

```go
ident := &datatype.Identifier{
	System: "https://fhir.kemkes.go.id/id/nik",
	Value:  "3312345678901234",
	Use:    datatype.Ptr("official"),
}

name := &datatype.HumanName{
	Family: "Sitorus",
	Given:  []string{"John"},
	Use:    datatype.Ptr(datatype.HumanNameUse("official")),
}
```

### Kebiasaan yang berlaku

- **Field opsional berupa pointer** — `*string`, `*float64`, `*bool`, atau tipe bernama seperti
  `*datatype.HumanNameUse`. Inilah yang membedakan "tidak diisi" dari "nilai nol" di JSON, dan itu
  penting: `Period` dengan `Start: nil` adalah resource berbeda dari `Start: ""`.
- **`datatype.Ptr[T](v)`** ada supaya keharusan pointer tidak mengubah payload menjadi blok variabel
  sementara:

  ```go
  Value: datatype.Ptr(80.0), Unit: datatype.Ptr("beats/minute")
  ```
- **`ToArray()`** mengembalikan `map[string]interface{}` dan membuang nilai kosong; builder memanggilnya
  saat memasang tipe data.
- **Tanpa validasi.** `Identifier` menerima string apa pun di `Value`; server yang memutuskan apakah itu
  NIK yang sah.
- **Struct adalah nilai, dikirim lewat pointer** — `AddIdentifier(*datatype.Identifier)`. Memakai satu
  struct di dua builder aman karena builder menyalin keluarannya, tetapi mengubahnya setelah itu mengubah
  kedua payload.

Nama field di tabel sengaja dibiarkan Inggris: memang Inggris di spesifikasi FHIR, dan menerjemahkan
keterangan sementara namanya tetap akan menciptakan dua kosakata untuk satu field.
