# FHIR DataTypes

Package: `github.com/ivanwilliammd/satusehat-integration-go/src/datatype`

All DataTypes implement a `ToMap() map[string]interface{}` method that returns nil-filtered FHIR JSON.

---

## Identity & Person

### Identifier
```go
import "github.com/ivanwilliammd/satusehat-integration-go/src/datatype"

identifier := datatype.Identifier{
    System: "http://sys-ids.kemkes.go.id/nik",
    Value:  "3312345678901234",
    Use:    "official",
    Type: datatype.CodeableConcept{
        Coding: []datatype.Coding{{
            System:  "http://terminology.kemkes.go.id/CodeSystem/identifier-type",
            Code:    "NIK",
            Display: "National ID",
        }},
        Text: "NIK",
    },
    Period: datatype.Period{
        Start: "2020-01-01T00:00:00+00:00",
    },
}
identifierMap := identifier.ToMap()
// Output: {"system":"...","value":"3312345678901234","use":"official","type":{"coding":[...],"text":"NIK"},"period":{"start":"2020-01-01T00:00:00+00:00"}}
```

### HumanName
```go
name := datatype.HumanName{
    Use:    "official",
    Family: "Doe",
    Given:  []string{"John", "Michael"},
    Prefix: []string{"Dr."},
    Suffix: []string{"SpPD"},
}
nameMap := name.ToMap()
// Output: {"use":"official","family":"Doe","given":["John","Michael"],"prefix":["Dr."],"suffix":["SpPD"]}
```

### Address
```go
address := datatype.Address{
    Use:         "home",
    Type:       "physical",
    Line:       []string{"Jl. Sudirman No. 123"},
    City:       "Jakarta",
    District:   "Menteng",
    PostalCode: "10310",
    Country:    "ID",
}
```

### ContactPoint
```go
phone := datatype.ContactPoint{
    System: "phone",
    Value:  "+6281234567890",
    Use:    "mobile",
}
```

---

## Coding & Concept

### Coding
```go
gender := datatype.Coding{
    System:  "http://hl7.org/fhir/administrative-gender",
    Code:    "male",
    Display: "Male",
}
```

### CodeableConcept
```go
// With coding
gender := datatype.CodeableConcept{
    Coding: []datatype.Coding{{
        System:  "http://hl7.org/fhir/administrative-gender",
        Code:    "male",
        Display: "Male",
    }},
    Text: "Male",
}

// Fluent multiple codings
conditionCode := datatype.NewCodeableConcept().
    AddCoding(datatype.Coding{
        System:  "http://terminology.kemkes.go.id/CodeSystem/clinical-term",
        Code:    "A00.1",
        Display: "Cholera due to Vibrio cholerae 01, biovar eltor",
    }).
    AddCoding(datatype.Coding{
        System:  "http://hl7.org/fhir/sid/icd-10",
        Code:    "A00.1",
        Display: "Cholera due to Vibrio cholerae 01, biovar eltor",
    }).
    SetText("A00.1 - Cholera due to Vibrio cholerae")
```

---

## Medical / Clinical

### Quantity
```go
quantity := datatype.Quantity{
    Value:     120.5,
    Comparator: ">=",
    Unit:      "mmHg",
    System:    "http://unitsofmeasure.org",
    Code:      "mm[Hg]",
}
```

### SimpleQuantity
Constrained Quantity (UCUM units). Same interface as Quantity.

### Range
```go
range := datatype.Range{
    Low: datatype.Quantity{Value: 90, Unit: "mmHg"},
    High: datatype.Quantity{Value: 140, Unit: "mmHg"},
}
```

### Ratio
```go
ratio := datatype.Ratio{
    Numerator:   datatype.Quantity{Value: 1, Unit: "tab"},
    Denominator: datatype.Quantity{Value: 1, Unit: "day"},
}
```

### Dosage
```go
dosage := datatype.NewDosage().
    SetSequence(1).
    SetText("Take 1 tablet 3 times daily after meals").
    SetTiming(timing).
    SetSite(siteConcept).
    SetRoute(routeConcept).
    SetMethod(methodConcept).
    SetAsNeeded(false).
    AddDoseAndRate(doseAndRate)
```

### DosageDoseAndRate
```go
doseAndRate := datatype.NewDosageDoseAndRate().
    SetType(typeConcept).
    SetDose(doseQuantity).
    SetRate(rateRange)
```

### Timing
```go
timing := datatype.NewTiming().
    AddEvent("2024-01-15T08:00:00+00:00").
    SetRepeat(repeat).
    SetCode(timingCodeConcept)
```

### TimingRepeat
```go
repeat := datatype.NewTimingRepeat().
    SetBounds(period).
    AddDayOfWeek("mon").
    AddDayOfWeek("wed").
    AddDayOfWeek("fri").
    AddTimeOfDay("08:00:00").
    AddTimeOfDay("12:00:00").
    AddTimeOfDay("18:00:00").
    AddWhen("CM").
    SetCount(10)
```

### Annotation
```go
note := datatype.Annotation{
    AuthorString: "Dr. Smith",
    Text:         "Patient shows improvement after medication adjustment",
    Time:         "2024-01-15T10:30:00+00:00",
}
```

---

## Temporal

### Period
```go
period := datatype.Period{
    Start: "2024-01-01T00:00:00+00:00",
    End:   "2024-12-31T23:59:59+00:00",
}
```

### Age, Duration, Distance, Count
All extend Quantity with the same interface.

---

## Document / Content

### Narrative
```go
div := `<div xmlns="http://www.w3.org/1999/xhtml"><p>Patient in stable condition.</p></div>`
narrative := datatype.Narrative{
    Status: "generated",
    Div:    div,
}
```

### Attachment
```go
attachment := datatype.Attachment{
    ContentType: "application/pdf",
    Language:    "id-ID",
    Data:        base64.StdEncoding.EncodeToString(pdfBytes),
    Title:       "Lab Results",
    Creation:    "2024-01-15T10:00:00+00:00",
}
```

### Signature
```go
signature := datatype.NewSignature().
    AddType(datatype.Coding{
        System:  "http://iso.org/sig-type",
        Code:    "author",
        Display: "Author",
    }).
    SetWho(datatype.Reference{Reference: "Practitioner/123"}).
    SetOnBehalfOf(datatype.Reference{Reference: "Organization/456"}).
    SetSignature(base64.StdEncoding.EncodeToString(sigData))
```

---

## Reference & Linkage

### Reference
```go
ref := datatype.Reference{
    Reference: "Patient/abc-123-uuid",
    Display:   "John Doe",
}
// ToMap(): {"reference":"Patient/abc-123-uuid","display":"John Doe"}
```

### RelatedArtifact
```go
artifact := datatype.NewRelatedArtifact(
    "citation",
    "Guidelines for COVID-19 treatment",
).SetDocument(datatype.Attachment{
    ContentType: "application/pdf",
    URL:         "https://example.com/guidelines.pdf",
})
```

---

## Infrastructure

### Extension
```go
ext := datatype.Extension{
    URL: "http://hl7.org/fhir/StructureDefinition/patient-nationality",
    Value: datatype.Value{
        Type:  "string",
        Value: "Indonesia",
    },
}
```

### Expression
```go
expr := datatype.Expression{
    Language:  "text/cql",
    Expression: "Patient.gender",
    Reference: "http://example.org/Expression/patient-gender",
}
```

### TriggerDefinition
```go
trigger := datatype.NewTriggerDefinition("named-event").
    SetEventTiming("$patient-every-month")
```

### ParameterDefinition
```go
param := datatype.ParameterDefinition{
    Name: "Patient",
    Type: "Patient",
    Use:  "in",
}
```

### DataRequirement
```go
req := datatype.NewDataRequirement("Observation").
    AddProfile("http://hl7.org/fhir/StructureDefinition/Observation").
    SetSubject("Patient/123").
    AddCodeFilter(datatype.CodeFilter{
        Code: []map[string]string{{
            "system": "http://loinc.org",
            "code":  "8867-4",
        }},
        Property: "code",
    })
```

### Money
```go
amount := datatype.Money{
    Value:    150000.00,
    Currency: "IDR",
}
// ToMap(): {"value":150000.00,"currency":"IDR"}
```

---

## All 28 DataType Structs

| # | Struct | Fields | Description |
|---|--------|--------|-------------|
| 1 | `Identifier` | System, Value, Use, Type, Period, Assigner | Identifier with system/value |
| 2 | `HumanName` | Use, Family, Given, Prefix, Suffix | Person name |
| 3 | `Address` | Use, Type, Line, City, District, PostalCode, Country | FHIR Address |
| 4 | `ContactPoint` | System, Value, Use, Rank | Phone/email/fax |
| 5 | `Coding` | System, Code, Display | Single coding tuple |
| 6 | `CodeableConcept` | Coding[], Text | Coding array + text |
| 7 | `Reference` | Reference, Display, Type | Reference to another resource |
| 8 | `Period` | Start, End | Start/end time period |
| 9 | `Quantity` | Value, Comparator, Unit, System, Code | Numeric value with unit |
| 10 | `SimpleQuantity` | Quantity (UCUM constrained) | UCUM-unit quantity |
| 11 | `Range` | Low, High | Low/high range |
| 12 | `Ratio` | Numerator, Denominator | Numerator/denominator |
| 13 | `Age` | Quantity | Age quantity |
| 14 | `Duration` | Quantity | Duration quantity |
| 15 | `Distance` | Quantity | Distance quantity |
| 16 | `Count` | Quantity | Count quantity |
| 17 | `Money` | Value, Currency | Monetary amount |
| 18 | `Narrative` | Status, Div | XHTML narrative |
| 19 | `Annotation` | AuthorString, Text, Time | Clinical annotation |
| 20 | `Attachment` | ContentType, Language, Data, Title, Creation, Hash, Size, URL | Content attachment |
| 21 | `Signature` | Type[], When, Who, OnBehalfOf, Signature | Digital signature |
| 22 | `Dosage` | Sequence, Text, Timing, Site, Route, Method, AsNeeded, DoseAndRate[] | Medication dosage |
| 23 | `DosageDoseAndRate` | Type, Dose, Rate | Dosage dose and rate |
| 24 | `Timing` | Event[], Repeat, Code | Event timing |
| 25 | `TimingRepeat` | Bounds, Count, CountMax, Duration, DurationMax, DurationUnit, Frequency, FrequencyMax, Period, PeriodMax, PeriodUnit, DayOfWeek[], TimeOfDay[], When[], Offset | Repeat pattern |
| 26 | `Extension` | URL, Value | FHIR extension |
| 27 | `RelatedArtifact` | Type, Display, Document, Citation | Related artifact |
| 28 | `Expression` | Language, Expression, Reference | Clinical expression |
