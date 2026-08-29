# Features (Go)

![Go 1.21+](https://img.shields.io/badge/Go-1.21%2B-00ADD8?style=flat-square&logo=go&logoColor=white)
![FHIR R4](https://img.shields.io/badge/FHIR-R4-0077B6?style=flat-square)
![MIT](https://img.shields.io/badge/MIT-License-4ECDC4?style=flat-square)

---

## v1.0.0 Highlights

v1.0.0 is a **ground-up design** of the library's core API layer, built on three pillars:

1. **Typed DataTypes** — 32 immutable FHIR primitive structs (`Identifier`, `CodeableConcept`, `Reference`, etc.) with `ToArray()`, option-function setters, and automatic null/empty filtering.
2. **Fluent PayloadBuilders** — 38 builder structs with a polymorphic setter API for composing FHIR resource payloads step-by-step.
3. **Structured HTTP Layer** — `SSRequest` (HTTP client with retry/backoff) and `SSResponse` (parsed response wrapper) that eliminate raw map handling.

---

## Architecture Overview

```
DataType structs            PayloadBuilder              SSRequest                Satu Sehat API
───────────────────        ────────────────             ───────────────         ──────────────
Identifier                  NewPayloadBuilderPatient      client.Post(ctx, ...)     POST /fhir-r4/v1/Patient
HumanName ->AddIdentifier(  ->AddName(...)               response.IsSuccess()       GET /fhir-r4/v1/Patient/{id}
CodeableConcept  "official") ->SetGender("male")         response.GetResourceID()   PUT /fhir-r4/v1/Patient/{id}
Reference                   ->SetBirthDate("...")                         DELETE /fhir-r4/v1/Patient/{id}
Period                      ->SetActive(true)                                   (auto-retry on 401/429/5xx)
Quantity                    ->Build()                                                    OAuth2 Token
Range                       + 37 more builders                                 auto-refresh on expiry
Ratio                        auto-refresh token on 401                          managed by NewOAuth2Client()
Dosage                       exponential backoff (2^n sec, cap 60s)
...                          maxRetries: configurable (default 5)
```

---

## Package Components

### DataType Structs — 32 types

Package path: `github.com/ivanwilliammd/satusehat-integration-go/src/datatype`

All DataTypes use **option functions** (functional options pattern) for clean construction:

| # | Struct | Description | Option Functions |
|---|--------|-------------|------------------|
| 1 | DataType | Abstract base; ToArray(), typed helpers | With*, Set* |
| 2 | Address | FHIR Address type | WithAddressUse, WithAddressType, WithAddressLine, WithAddressCity, WithAddressDistrict, WithAddressPostalCode, WithAddressCountry |
| 3 | Age | Age quantity (extends Quantity) | Same as Quantity |
| 4 | Annotation | Clinical annotation/comment | WithAnnotationAuthor, WithAnnotationText, WithAnnotationTime |
| 5 | Attachment | Content attachment | WithAttachmentContentType, WithAttachmentLanguage, WithAttachmentData, WithAttachmentTitle, WithAttachmentCreation |
| 6 | CodeableConcept | Coding array + text | AddCoding(), SetText() |
| 7 | Coding | system, code, display | WithCodingSystem, WithCodingCode, WithCodingDisplay |
| 8 | ContactPoint | Phone/email/fax | WithContactPointSystem, WithContactPointValue, WithContactPointUse |
| 9 | Count | Count quantity (extends Quantity) | Same as Quantity |
| 10 | DataRequirement | Data requirements for queries | AddProfile(), SetSubject(), AddCodeFilter() |
| 11 | Distance | Distance quantity (extends Quantity) | Same as Quantity |
| 12 | Dosage | Medication dosage instructions | SetSequence(), SetText(), SetTiming(), SetSite(), SetRoute(), SetMethod(), SetAsNeeded(), AddDoseAndRate() |
| 13 | DosageDoseAndRate | Dosage dose and rate | SetType(), SetDose(), SetRate() |
| 14 | Duration | Duration quantity (extends Quantity) | Same as Quantity |
| 15 | Expression | Clinical expression | WithExpressionLanguage, WithExpressionExpression, WithExpressionReference |
| 16 | Extension | FHIR extension wrapper | SetUrl(), SetValue() |
| 17 | HumanName | Person name | WithHumanNameUse, WithHumanNameFamily, WithHumanNameGiven, WithHumanNamePrefix, WithHumanNameSuffix |
| 18 | Identifier | Identifier with system/value | WithIdentifierSystem, WithIdentifierValue, WithIdentifierUse, WithIdentifierType, WithIdentifierPeriod, WithIdentifierAssigner |
| 19 | Money | Monetary amount | WithMoneyValue, WithMoneyCurrency |
| 20 | Narrative | XHTML narrative | WithNarrativeStatus, WithNarrativeDiv |
| 21 | ParameterDefinition | Parameter definition | WithParameterDefinitionName, WithParameterDefinitionType, WithParameterDefinitionUse |
| 22 | Period | Start/end time period | WithPeriodStart, WithPeriodEnd |
| 23 | Quantity | Numeric value with unit | WithQuantityValue, WithQuantityComparator, WithQuantityUnit, WithQuantitySystem, WithQuantityCode |
| 24 | Range | Low/high range | WithRangeLow, WithRangeHigh |
| 25 | Ratio | Numerator/denominator | WithRatioNumerator, WithRatioDenominator |
| 26 | Reference | Reference to another resource | WithReferenceReference, WithReferenceDisplay |
| 27 | RelatedArtifact | Related resource artifact | SetDocument() |
| 28 | Signature | Digital signature | AddType(), SetWho(), SetOnBehalfOf(), SetSignature() |
| 29 | SimpleQuantity | Quantity with UCUM constraint | Same as Quantity |
| 30 | Timing | Event timing schedule | AddEvent(), SetRepeat(), SetCode() |
| 31 | TimingRepeat | Repeat timing pattern | SetBounds(), AddDayOfWeek(), AddTimeOfDay(), AddWhen(), SetCount() |
| 32 | TriggerDefinition | Event trigger | SetEventTiming() |

### Base DataType struct:

```go
package datatype

// DataType is the abstract base for all FHIR data types.
type DataType struct {
    // fields vary by implementation
}

// ToArray returns filtered object vars (removes nil/empty values).
func (d *DataType) ToArray() map[string]interface{}

// Typed setters for type coercion
func (d *DataType) Bool(v bool) *DataType
func (d *DataType) Str(v string) *DataType
func (d *DataType) Int(v int) *DataType
func (d *DataType) Float(v float64) *DataType
func (d *DataType) DT(v time.Time) *DataType
```

### PayloadBuilder structs — 38 builders

Package path: `github.com/ivanwilliammd/satusehat-integration-go/src/builder`

Each builder follows the functional builder pattern: `NewXxxBuilder()` → chained setters → `Build()` returning `map[string]interface{}`.

| # | Struct | Resource Type | Key Methods |
|---|--------|--------------|-------------|
| 1 | PayloadBuilderOrganization | Organization | SetName(), SetType(), AddAddress(), AddTelecom() |
| 2 | PayloadBuilderLocation | Location | SetStatus(), SetName(), SetMode(), SetManagingOrganization() |
| 3 | PayloadBuilderPractitioner | Practitioner | SetIdentifier(), SetActive(), AddName() |
| 4 | PayloadBuilderPractitionerRole | PractitionerRole | SetPractitioner(), SetOrganization(), SetStatus(), AddSpecialty() |
| 5 | PayloadBuilderPatient | Patient | SetNik(), SetName(), SetGender(), SetBirthDate(), SetMaritalStatus(), AddAddress() |
| 6 | PayloadBuilderEncounter | Encounter | SetStatus(), SetClass(), SetPatient(), SetParticipant(), AddDiagnosis() |
| 7 | PayloadBuilderCondition | Condition | SetClinicalStatus(), SetCode(), SetSubject(), SetEncounter(), AddEvidence() |
| 8 | PayloadBuilderObservation | Observation | SetStatus(), SetCode(), SetSubject(), SetValue(), SetComponent() |
| 9 | PayloadBuilderProcedure | Procedure | SetStatus(), SetCode(), SetSubject(), SetEncounter(), SetPerformed() |
| 10 | PayloadBuilderMedicationRequest | MedicationRequest | SetStatus(), SetIntent(), SetMedication(), SetSubject(), SetDosageInstruction() |
| 11 | PayloadBuilderBundle | Bundle | SetType(), AddEntry(), AddPatientEntry(), AddEncounterEntry() |
| 12 | PayloadBuilderCarePlan | CarePlan | SetStatus(), SetIntent(), SetSubject(), SetAuthor(), AddActivity() |
| 13 | PayloadBuilderComposition | Composition | SetStatus(), SetType(), SetSubject(), SetAuthor(), AddSection() |
| 14 | PayloadBuilderClinicalImpression | ClinicalImpression | SetStatus(), SetSubject(), SetEncounter(), SetAssessor(), AddFinding() |
| 15 | PayloadBuilderGoal | Goal | SetLifecycleStatus(), SetDescription(), SetSubject(), SetStartDate() |
| 16 | PayloadBuilderNutritionOrder | NutritionOrder | SetStatus(), SetSubject(), SetDateTime(), SetOralDiet() |
| 17 | PayloadBuilderAllergyIntolerance | AllergyIntolerance | SetClinicalStatus(), SetCode(), SetPatient(), SetReaction() |
| 18 | PayloadBuilderDevice | Device | SetUdiCarrier(), SetStatus(), SetType(), SetPatient() |
| 19 | PayloadBuilderDiagnosticReport | DiagnosticReport | SetStatus(), SetCode(), SetSubject(), AddResult() |
| 20 | PayloadBuilderDocumentReference | DocumentReference | SetStatus(), SetType(), SetSubject(), SetContent() |
| 21 | PayloadBuilderEpisodeOfCare | EpisodeOfCare | SetStatus(), SetType(), SetPatient(), SetManagingOrganization() |
| 22 | PayloadBuilderFamilyMemberHistory | FamilyMemberHistory | SetStatus(), SetPatient(), AddCondition() |
| 23 | PayloadBuilderGenomicStudy | GenomicStudy | SetStatus(), SetType(), SetSubject(), AddAnalyzer() |
| 24 | PayloadBuilderGroup | Group | SetType(), SetName(), AddMember() |
| 25 | PayloadBuilderImmunization | Immunization | SetStatus(), SetVaccineCode(), SetPatient(), SetOccurrenceDateTime() |
| 26 | PayloadBuilderMedication | Medication | SetCode(), SetStatus(), SetForm() |
| 27 | PayloadBuilderMedicationAdministration | MedicationAdministration | SetStatus(), SetMedication(), SetSubject(), SetEffective() |
| 28 | PayloadBuilderMedicationDispense | MedicationDispense | SetStatus(), SetMedication(), SetSubject(), SetWhenHandedOver() |
| 29 | PayloadBuilderMedicationStatement | MedicationStatement | SetStatus(), SetMedication(), SetSubject(), SetEffective() |
| 30 | PayloadBuilderMolecularSequence | MolecularSequence | SetType(), SetPatient(), SetSeqQuantity() |
| 31 | PayloadBuilderQuestionnaireResponse | QuestionnaireResponse | SetStatus(), SetSubject(), AddItem() |
| 32 | PayloadBuilderRelatedPerson | RelatedPerson | SetActive(), SetPatient(), AddName(), AddTelecom() |
| 33 | PayloadBuilderRiskAssessment | RiskAssessment | SetStatus(), SetSubject(), AddPrediction() |
| 34 | PayloadBuilderServiceRequest | ServiceRequest | SetStatus(), SetIntent(), SetCode(), SetSubject() |
| 35 | PayloadBuilderSpecimen | Specimen | SetType(), SetSubject(), AddCollection() |
| 36 | PayloadBuilderSubstance | Substance | SetCode(), SetDescription(), AddIngredient() |
| 37 | PayloadBuilderTask | Task | SetStatus(), SetIntent(), SetDescription(), SetOwner() |
| 38 | PayloadBuilderAccount | Account | SetStatus(), SetType(), SetName(), AddBalance() |

### Base Builder struct:

```go
package builder

type Builder struct {
    data map[string]interface{}
}

func (b *Builder) set(key string, value interface{})     // assign single key
func (b *Builder) push(key string, value interface{})    // append to slice
func (b *Builder) merge(additional map[string]interface{}) // deep merge
func (b *Builder) Build() map[string]interface{}          // return cleaned map
```

### SSRequest HTTP Client

Package path: `github.com/ivanwilliammd/satusehat-integration-go/src`

```go
type SSRequest struct {}

func NewSSRequest(oauth2 *OAuth2Client, config SSConfig) *SSRequest

func (r *SSRequest) Get(ctx context.Context, resourcePath string, idOrParams interface{}, params map[string]string) *SSResponse
func (r *SSRequest) Post(ctx context.Context, resourcePath string, payload interface{}) *SSResponse
func (r *SSRequest) Put(ctx context.Context, resourcePath string, payload interface{}) *SSResponse
func (r *SSRequest) Delete(ctx context.Context, resourcePath string, body interface{}) *SSResponse
```

- Auto-resolves base URL from OAuth2 environment (DEV/STAGING/PROD)
- Auto token refresh on 401 (exponential backoff)
- Auto retry on 429 (reads `Retry-After` header)
- Auto retry on 5xx (exponential backoff: 2, 4, 8, 16, 32s, cap 60s)
- Max retries configurable (default: 5)

### SSResponse Wrapper

Package path: `github.com/ivanwilliammd/satusehat-integration-go/src`

```go
type SSResponse struct {}

func (r *SSResponse) IsSuccess() bool      // true if 200-299
func (r *SSResponse) IsError() bool        // true if not 200-299
func (r *SSResponse) GetHttpCode() int
func (r *SSResponse) GetBody() map[string]interface{}
func (r *SSResponse) GetResourceID() string // extracts ID from response
func (r *SSResponse) GetErrorMessages() []string // extracts OperationOutcome messages
```

---

## OAuth & Auth

| Feature | Status | Notes |
|---------|--------|-------|
| OAuth2 auto token management | ✅ | Token resolved on every request |
| KYC SATUSEHAT Centang Biru | ✅ | Via `KYC` struct |
| Token persistence (database) | ✅ | Stored in DB, refreshed on expiry |
| Auto token refresh | ✅ | On 401 response, handled by SSRequest |

---

## FHIR Resources — 38 resources

All 38 resources supported via PayloadBuilder (fluent API). No legacy FHIR classes — pure builder pattern in Go.

| # | Resource | Builder Struct | Status |
|---|----------|---------------|--------|
| 1 | Patient | `builder.NewPayloadBuilderPatient()` | ✅ |
| 2 | Practitioner | `builder.NewPayloadBuilderPractitioner()` | ✅ |
| 3 | PractitionerRole | `builder.NewPayloadBuilderPractitionerRole()` | ✅ |
| 4 | Organization | `builder.NewPayloadBuilderOrganization()` | ✅ |
| 5 | Location | `builder.NewPayloadBuilderLocation()` | ✅ |
| 6 | Encounter | `builder.NewPayloadBuilderEncounter()` | ✅ |
| 7 | Condition | `builder.NewPayloadBuilderCondition()` | ✅ |
| 8 | Observation | `builder.NewPayloadBuilderObservation()` | ✅ |
| 9 | Procedure | `builder.NewPayloadBuilderProcedure()` | ✅ |
| 10 | MedicationRequest | `builder.NewPayloadBuilderMedicationRequest()` | ✅ |
| 11 | Bundle | `builder.NewPayloadBuilderBundle()` | ✅ |
| 12 | CarePlan | `builder.NewPayloadBuilderCarePlan()` | ✅ |
| 13 | Composition | `builder.NewPayloadBuilderComposition()` | ✅ |
| 14 | ClinicalImpression | `builder.NewPayloadBuilderClinicalImpression()` | ✅ |
| 15 | Goal | `builder.NewPayloadBuilderGoal()` | ✅ |
| 16 | NutritionOrder | `builder.NewPayloadBuilderNutritionOrder()` | ✅ |
| 17 | AllergyIntolerance | `builder.NewPayloadBuilderAllergyIntolerance()` | ✅ |
| 18 | Device | `builder.NewPayloadBuilderDevice()` | ✅ |
| 19 | DiagnosticReport | `builder.NewPayloadBuilderDiagnosticReport()` | ✅ |
| 20 | DocumentReference | `builder.NewPayloadBuilderDocumentReference()` | ✅ |
| 21 | EpisodeOfCare | `builder.NewPayloadBuilderEpisodeOfCare()` | ✅ |
| 22 | FamilyMemberHistory | `builder.NewPayloadBuilderFamilyMemberHistory()` | ✅ |
| 23 | GenomicStudy | `builder.NewPayloadBuilderGenomicStudy()` | ✅ |
| 24 | Group | `builder.NewPayloadBuilderGroup()` | ✅ |
| 25 | Immunization | `builder.NewPayloadBuilderImmunization()` | ✅ |
| 26 | Medication | `builder.NewPayloadBuilderMedication()` | ✅ |
| 27 | MedicationAdministration | `builder.NewPayloadBuilderMedicationAdministration()` | ✅ |
| 28 | MedicationDispense | `builder.NewPayloadBuilderMedicationDispense()` | ✅ |
| 29 | MedicationStatement | `builder.NewPayloadBuilderMedicationStatement()` | ✅ |
| 30 | MolecularSequence | `builder.NewPayloadBuilderMolecularSequence()` | ✅ |
| 31 | QuestionnaireResponse | `builder.NewPayloadBuilderQuestionnaireResponse()` | ✅ |
| 32 | RelatedPerson | `builder.NewPayloadBuilderRelatedPerson()` | ✅ |
| 33 | RiskAssessment | `builder.NewPayloadBuilderRiskAssessment()` | ✅ |
| 34 | ServiceRequest | `builder.NewPayloadBuilderServiceRequest()` | ✅ |
| 35 | Specimen | `builder.NewPayloadBuilderSpecimen()` | ✅ |
| 36 | Substance | `builder.NewPayloadBuilderSubstance()` | ✅ |
| 37 | Task | `builder.NewPayloadBuilderTask()` | ✅ |
| 38 | Account | `builder.NewPayloadBuilderAccount()` | ✅ |

### Vital Signs (Observation)

- Blood Pressure (Systolic/Diastolic) — LOINC `85354-9`
- Heart Rate — LOINC `8867-4`
- Temperature — LOINC `8310-5`
- SpO2 — LOINC `2708-6`
- Respiratory Rate — LOINC `9279-1`

---

## Terminology

| Feature | Status | Notes |
|---------|--------|-------|
| ICD-10 (Diagnosis) | ✅ | 18,547 codes via seeder |
| ICD-9CM (Procedure) | 🔲 | — |
| KFA v2 API | ✅ | Via `KFA` struct |
| LOINC (Lab & Radiology) | 🔲 | — |
| SNOMED-CT | 🔲 | — |
| Kode Wilayah Indonesia | ✅ | 91,592 entries via seeder |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-08-29 | Initial release: DataType (32 structs), SSRequest, SSResponse, PayloadBuilder (38 structs) |
| 0.x.x | TBD | Early development versions |
