# PayloadBuilder

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

One builder per resource — **141** — in `src/builder/`, each created by a `New<Resource>Builder()`
constructor and shaped by exported setters (`Set…`, `Add…`, `Push…`) that return the builder so calls
chain.

```go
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

// Patient male [map[family:Sitorus given:[John] use:official]]
```

### Conventions

- **`Build()` returns `map[string]interface{}`**, ready for `Post`; `BuildJSON()` returns `[]byte` when the
  payload has to be stored or logged.
- **Setters write only when called** — the builder never invents a value, so a field missing from the map
  was deliberately not set.
- **Data types are pointers** (`*datatype.Identifier`), with the same field names as the PHP package.
- **Optional fields are pointers.** `Identifier.Use` is `*string`, `HumanName.Use` is
  `*datatype.HumanNameUse`; take the address of a local variable rather than relying on an untyped string
  literal. This is what makes "not set" distinguishable from "set to the zero value" in the JSON.
- **`NewBundleBuilder("transaction")`** takes the bundle type as an optional argument; entries are added
  with `AddEntry(resource, fullURL)`.
- **Seven builders target names that are not FHIR R4 resources** (`BillingStatus`, `ChargeItemResponse`,
  `GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide`) — marked
  `not in R4` below; a real R4 server rejects them.

---

## Bahasa Indonesia

Satu builder per resource — **141** — di `src/builder/`, masing-masing dibuat lewat konstruktor
`New<Resource>Builder()` dan dibentuk oleh setter yang diekspor (`Set…`, `Add…`, `Push…`) yang
mengembalikan builder sehingga bisa dirangkai.

```go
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

// Patient male [map[family:Sitorus given:[John] use:official]]
```

### Kebiasaan yang berlaku

- **`Build()` mengembalikan `map[string]interface{}`**, siap dikirim ke `Post`; `BuildJSON()`
  mengembalikan `[]byte` bila payload perlu disimpan atau dicatat di log.
- **Setter hanya menulis saat dipanggil** — builder tidak pernah mengarang nilai, jadi field yang tidak ada
  di map memang sengaja tidak diisi.
- **Tipe data berupa pointer** (`*datatype.Identifier`), dengan nama field yang sama seperti paket PHP.
- **Field opsional berupa pointer.** `Identifier.Use` bertipe `*string`, `HumanName.Use` bertipe
  `*datatype.HumanNameUse`; ambil alamat variabel lokal, jangan mengandalkan literal string tanpa tipe.
  Inilah yang membuat "tidak diisi" bisa dibedakan dari "diisi nilai nol" di JSON.
- **`NewBundleBuilder("transaction")`** menerima tipe bundle sebagai argumen opsional; entri ditambahkan
  dengan `AddEntry(resource, fullURL)`.
- **Tujuh builder menyasar nama yang bukan resource FHIR R4** (`BillingStatus`, `ChargeItemResponse`,
  `GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide`) —
  bertanda `not in R4` di bawah; server R4 sungguhan menolaknya.

---

## Builder index

| # | Resource | Constructor | Sample setters | Spec |
|---|---|---|---|---|
| 1 | Account | `builder.NewAccountBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/account.html) |
| 2 | ActivityDefinition | `builder.NewActivityDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/activitydefinition.html) |
| 3 | AdverseEvent | `builder.NewAdverseEventBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/adverseevent.html) |
| 4 | AllergyIntolerance | `builder.NewAllergyIntoleranceBuilder()` | `SetId()`, `AddIdentifier()`, `SetClinicalStatus()` | [R4](https://hl7.org/fhir/R4/allergyintolerance.html) |
| 5 | Appointment | `builder.NewAppointmentBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/appointment.html) |
| 6 | AppointmentResponse | `builder.NewAppointmentResponseBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/appointmentresponse.html) |
| 7 | AuditEvent | `builder.NewAuditEventBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/auditevent.html) |
| 8 | Basic | `builder.NewBasicBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/basic.html) |
| 9 | BillingStatus | `builder.NewBillingStatusBuilder()` | `SetID()`, `AddIdentifier()`, `SetStatus()` | **not in R4** |
| 10 | Binary | `builder.NewBinaryBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/binary.html) |
| 11 | BiologicallyDerivedProduct | `builder.NewBiologicallyDerivedProductBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/biologicallyderivedproduct.html) |
| 12 | BodyStructure | `builder.NewBodyStructureBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/bodystructure.html) |
| 13 | Bundle | `builder.NewBundleBuilder()` | `SetId()`, `SetType()`, `SetTimestamp()` | [R4](https://hl7.org/fhir/R4/bundle.html) |
| 14 | CapabilityStatement | `builder.NewCapabilityStatementBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/capabilitystatement.html) |
| 15 | CarePlan | `builder.NewCarePlanBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/careplan.html) |
| 16 | CareTeam | `builder.NewCareTeamBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/careteam.html) |
| 17 | CatalogEntry | `builder.NewCatalogEntryBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/catalogentry.html) |
| 18 | ChargeItem | `builder.NewChargeItemBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/chargeitem.html) |
| 19 | ChargeItemDefinition | `builder.NewChargeItemDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/chargeitemdefinition.html) |
| 20 | ChargeItemResponse | `builder.NewChargeItemResponseBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | **not in R4** |
| 21 | Claim | `builder.NewClaimBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/claim.html) |
| 22 | ClaimResponse | `builder.NewClaimResponseBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/claimresponse.html) |
| 23 | ClinicalImpression | `builder.NewClinicalImpressionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/clinicalimpression.html) |
| 24 | Communication | `builder.NewCommunicationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/communication.html) |
| 25 | CommunicationRequest | `builder.NewCommunicationRequestBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/communicationrequest.html) |
| 26 | Composition | `builder.NewCompositionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/composition.html) |
| 27 | Condition | `builder.NewConditionBuilder()` | `SetId()`, `AddIdentifier()`, `SetClinicalStatus()` | [R4](https://hl7.org/fhir/R4/condition.html) |
| 28 | Consent | `builder.NewConsentBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/consent.html) |
| 29 | Contract | `builder.NewContractBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/contract.html) |
| 30 | Coverage | `builder.NewCoverageBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/coverage.html) |
| 31 | CoverageEligibilityRequest | `builder.NewCoverageEligibilityRequestBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/coverageeligibilityrequest.html) |
| 32 | CoverageEligibilityResponse | `builder.NewCoverageEligibilityResponseBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/coverageeligibilityresponse.html) |
| 33 | DetectedIssue | `builder.NewDetectedIssueBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/detectedissue.html) |
| 34 | Device | `builder.NewDeviceBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/device.html) |
| 35 | DeviceDefinition | `builder.NewDeviceDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/devicedefinition.html) |
| 36 | DeviceRequest | `builder.NewDeviceRequestBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/devicerequest.html) |
| 37 | DeviceUseStatement | `builder.NewDeviceUseStatementBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/deviceusestatement.html) |
| 38 | DeviceMetric | `builder.NewDeviceMetricBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/devicemetric.html) |
| 39 | DiagnosticReport | `builder.NewDiagnosticReportBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/diagnosticreport.html) |
| 40 | DocumentReference | `builder.NewDocumentReferenceBuilder()` | `SetId()`, `AddIdentifier()`, `SetMasterIdentifier()` | [R4](https://hl7.org/fhir/R4/documentreference.html) |
| 41 | DocumentManifest | `builder.NewDocumentManifestBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/documentmanifest.html) |
| 42 | EffectEvidenceSynthesis | `builder.NewEffectEvidenceSynthesisBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/effectevidencesynthesis.html) |
| 43 | Encounter | `builder.NewEncounterBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/encounter.html) |
| 44 | Endpoint | `builder.NewEndpointBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/endpoint.html) |
| 45 | EnrollmentRequest | `builder.NewEnrollmentRequestBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/enrollmentrequest.html) |
| 46 | EnrollmentResponse | `builder.NewEnrollmentResponseBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/enrollmentresponse.html) |
| 47 | EpisodeOfCare | `builder.NewEpisodeOfCareBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/episodeofcare.html) |
| 48 | EventDefinition | `builder.NewEventDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/eventdefinition.html) |
| 49 | Evidence | `builder.NewEvidenceBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/evidence.html) |
| 50 | EvidenceVariable | `builder.NewEvidenceVariableBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/evidencevariable.html) |
| 51 | ExampleScenario | `builder.NewExampleScenarioBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/examplescenario.html) |
| 52 | ExplanationOfBenefit | `builder.NewExplanationOfBenefitBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/explanationofbenefit.html) |
| 53 | FamilyMemberHistory | `builder.NewFamilyMemberHistoryBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/familymemberhistory.html) |
| 54 | Flag | `builder.NewFlagBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/flag.html) |
| 55 | GenomicStudy | `builder.NewGenomicStudyBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | **not in R4** |
| 56 | Goal | `builder.NewGoalBuilder()` | `SetId()`, `AddIdentifier()`, `SetLifecycleStatus()` | [R4](https://hl7.org/fhir/R4/goal.html) |
| 57 | Group | `builder.NewGroupBuilder()` | `SetMetaProfile()`, `SetId()`, `AddIdentifier()` | [R4](https://hl7.org/fhir/R4/group.html) |
| 58 | GuidanceResponse | `builder.NewGuidanceResponseBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/guidanceresponse.html) |
| 59 | HealthcareService | `builder.NewHealthcareServiceBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/healthcareservice.html) |
| 60 | ImagingManifest | `builder.NewImagingManifestBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | **not in R4** |
| 61 | ImagingSelection | `builder.NewImagingSelectionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | **not in R4** |
| 62 | ImagingStudy | `builder.NewImagingStudyBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/imagingstudy.html) |
| 63 | Immunization | `builder.NewImmunizationBuilder()` | `SetMetaProfile()`, `SetId()`, `AddIdentifier()` | [R4](https://hl7.org/fhir/R4/immunization.html) |
| 64 | ImmunizationEvaluation | `builder.NewImmunizationEvaluationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/immunizationevaluation.html) |
| 65 | ImmunizationRecommendation | `builder.NewImmunizationRecommendationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/immunizationrecommendation.html) |
| 66 | InsurancePlan | `builder.NewInsurancePlanBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/insuranceplan.html) |
| 67 | Invoice | `builder.NewInvoiceBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/invoice.html) |
| 68 | Library | `builder.NewLibraryBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/library.html) |
| 69 | Linkage | `builder.NewLinkageBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/linkage.html) |
| 70 | List | `builder.NewListBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/list.html) |
| 71 | Location | `builder.NewLocationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/location.html) |
| 72 | Measure | `builder.NewMeasureBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/measure.html) |
| 73 | MeasureReport | `builder.NewMeasureReportBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/measurereport.html) |
| 74 | Media | `builder.NewMediaBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/media.html) |
| 75 | Medication | `builder.NewMedicationBuilder()` | `SetId()`, `AddIdentifier()`, `SetCode()` | [R4](https://hl7.org/fhir/R4/medication.html) |
| 76 | MedicationAdministration | `builder.NewMedicationAdministrationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicationadministration.html) |
| 77 | MedicationDispense | `builder.NewMedicationDispenseBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicationdispense.html) |
| 78 | MedicationRequest | `builder.NewMedicationRequestBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicationrequest.html) |
| 79 | MedicationStatement | `builder.NewMedicationStatementBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicationstatement.html) |
| 80 | MedicationKnowledge | `builder.NewMedicationKnowledgeBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicationknowledge.html) |
| 81 | MedicinalProduct | `builder.NewMedicinalProductBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproduct.html) |
| 82 | MedicinalProductAuthorization | `builder.NewMedicinalProductAuthorizationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductauthorization.html) |
| 83 | MedicinalProductContraindication | `builder.NewMedicinalProductContraindicationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductcontraindication.html) |
| 84 | MedicinalProductIndication | `builder.NewMedicinalProductIndicationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductindication.html) |
| 85 | MedicinalProductIngredient | `builder.NewMedicinalProductIngredientBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductingredient.html) |
| 86 | MedicinalProductInteraction | `builder.NewMedicinalProductInteractionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductinteraction.html) |
| 87 | MedicinalProductManufactured | `builder.NewMedicinalProductManufacturedBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductmanufactured.html) |
| 88 | MedicinalProductPackaged | `builder.NewMedicinalProductPackagedBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductpackaged.html) |
| 89 | MedicinalProductPharmaceutical | `builder.NewMedicinalProductPharmaceuticalBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductpharmaceutical.html) |
| 90 | MedicinalProductUndesirableEffect | `builder.NewMedicinalProductUndesirableEffectBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/medicinalproductundesirableeffect.html) |
| 91 | MessageDefinition | `builder.NewMessageDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/messagedefinition.html) |
| 92 | MessageHeader | `builder.NewMessageHeaderBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/messageheader.html) |
| 93 | MolecularSequence | `builder.NewMolecularSequenceBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/molecularsequence.html) |
| 94 | NutritionOrder | `builder.NewNutritionOrderBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/nutritionorder.html) |
| 95 | Observation | `builder.NewObservationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/observation.html) |
| 96 | ObservationDefinition | `builder.NewObservationDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/observationdefinition.html) |
| 97 | OperationOutcome | `builder.NewOperationOutcomeBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/operationoutcome.html) |
| 98 | Organization | `builder.NewOrganizationBuilder()` | `SetId()`, `AddIdentifier()`, `SetActive()` | [R4](https://hl7.org/fhir/R4/organization.html) |
| 99 | OrganizationAffiliation | `builder.NewOrganizationAffiliationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/organizationaffiliation.html) |
| 100 | Patient | `builder.NewPatientBuilder()` | `SetMetaProfile()`, `SetId()`, `AddIdentifier()` | [R4](https://hl7.org/fhir/R4/patient.html) |
| 101 | PaymentNotice | `builder.NewPaymentNoticeBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/paymentnotice.html) |
| 102 | PaymentReconciliation | `builder.NewPaymentReconciliationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/paymentreconciliation.html) |
| 103 | Person | `builder.NewPersonBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/person.html) |
| 104 | PlanDefinition | `builder.NewPlanDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/plandefinition.html) |
| 105 | Practitioner | `builder.NewPractitionerBuilder()` | `SetId()`, `AddIdentifier()`, `SetActive()` | [R4](https://hl7.org/fhir/R4/practitioner.html) |
| 106 | PractitionerRole | `builder.NewPractitionerRoleBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/practitionerrole.html) |
| 107 | Procedure | `builder.NewProcedureBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/procedure.html) |
| 108 | Provenance | `builder.NewProvenanceBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/provenance.html) |
| 109 | PurificationDecision | `builder.NewPurificationDecisionBuilder()` | `SetID()`, `AddIdentifier()`, `SetStatus()` | **not in R4** |
| 110 | Questionnaire | `builder.NewQuestionnaireBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/questionnaire.html) |
| 111 | QuestionnaireResponse | `builder.NewQuestionnaireResponseBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/questionnaireresponse.html) |
| 112 | RelatedPerson | `builder.NewRelatedPersonBuilder()` | `SetId()`, `AddIdentifier()`, `SetActive()` | [R4](https://hl7.org/fhir/R4/relatedperson.html) |
| 113 | RequestGroup | `builder.NewRequestGroupBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/requestgroup.html) |
| 114 | ResearchDefinition | `builder.NewResearchDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/researchdefinition.html) |
| 115 | ResearchElementDefinition | `builder.NewResearchElementDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/researchelementdefinition.html) |
| 116 | ResearchSubject | `builder.NewResearchSubjectBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/researchsubject.html) |
| 117 | ResearchStudy | `builder.NewResearchStudyBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/researchstudy.html) |
| 118 | ResourceGuide | `builder.NewResourceGuideBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | **not in R4** |
| 119 | RiskAssessment | `builder.NewRiskAssessmentBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/riskassessment.html) |
| 120 | RiskEvidenceSynthesis | `builder.NewRiskEvidenceSynthesisBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/riskevidencesynthesis.html) |
| 121 | Schedule | `builder.NewScheduleBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/schedule.html) |
| 122 | SearchParameter | `builder.NewSearchParameterBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/searchparameter.html) |
| 123 | ServiceRequest | `builder.NewServiceRequestBuilder()` | `SetId()`, `AddIdentifier()`, `SetRequisition()` | [R4](https://hl7.org/fhir/R4/servicerequest.html) |
| 124 | Slot | `builder.NewSlotBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/slot.html) |
| 125 | Specimen | `builder.NewSpecimenBuilder()` | `SetId()`, `SetStatus()`, `SetType()` | [R4](https://hl7.org/fhir/R4/specimen.html) |
| 126 | SpecimenDefinition | `builder.NewSpecimenDefinitionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/specimendefinition.html) |
| 127 | Subscription | `builder.NewSubscriptionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/subscription.html) |
| 128 | Substance | `builder.NewSubstanceBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/substance.html) |
| 129 | SubstanceNucleicAcid | `builder.NewSubstanceNucleicAcidBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/substancenucleicacid.html) |
| 130 | SubstancePolymer | `builder.NewSubstancePolymerBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/substancepolymer.html) |
| 131 | SubstanceProtein | `builder.NewSubstanceProteinBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/substanceprotein.html) |
| 132 | SubstanceSourceMaterial | `builder.NewSubstanceSourceMaterialBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/substancesourcematerial.html) |
| 133 | SubstanceSpecification | `builder.NewSubstanceSpecificationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/substancespecification.html) |
| 134 | SubstanceReferenceInformation | `builder.NewSubstanceReferenceInformationBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/substancereferenceinformation.html) |
| 135 | SupplyDelivery | `builder.NewSupplyDeliveryBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/supplydelivery.html) |
| 136 | SupplyRequest | `builder.NewSupplyRequestBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/supplyrequest.html) |
| 137 | Task | `builder.NewTaskBuilder()` | `SetID()`, `AddIdentifier()`, `SetInstantiatesCanonical()` | [R4](https://hl7.org/fhir/R4/task.html) |
| 138 | TestReport | `builder.NewTestReportBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/testreport.html) |
| 139 | TestScript | `builder.NewTestScriptBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/testscript.html) |
| 140 | VerificationResult | `builder.NewVerificationResultBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/verificationresult.html) |
| 141 | VisionPrescription | `builder.NewVisionPrescriptionBuilder()` | `SetId()`, `AddIdentifier()`, `SetStatus()` | [R4](https://hl7.org/fhir/R4/visionprescription.html) |
