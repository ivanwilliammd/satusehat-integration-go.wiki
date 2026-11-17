# FHIR resources

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

Measured from the source tree:

```
141  builders      src/builder/        func New<Resource>Builder(
142  parsers       src/parser/         func New<Resource>Parser(
```

The two counts differ by one, and the reason matters more than the number:

- **`List` has a builder and no parser** (`ListResourceBuilder` builds, `NewListParser` does not exist) —
  a List can be sent but not read back through the same element names.
- **`DeviceDispense` has a parser and no builder** — a response can be read, the payload has to be
  assembled by hand.
- **`ListResource` appears as a second parser** next to `List`, mirroring the PHP class name.

Seven builders target names that are not FHIR R4 resources — `BillingStatus`, `ChargeItemResponse`,
`GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide` — marked
`not in R4` below. They exist because SATUSEHAT's own catalogue used them; a real R4 server rejects them.

---

## Bahasa Indonesia

Diukur dari kode sumber:

```
141  builder       src/builder/        func New<Resource>Builder(
142  parser        src/parser/         func New<Resource>Parser(
```

Selisih satu itu alasannya lebih penting daripada angkanya:

- **`List` punya builder tanpa parser** (`ListResourceBuilder` menyusun, `NewListParser` tidak ada) —
  List bisa dikirim tetapi tidak bisa dibaca kembali dengan nama elemen yang sama.
- **`DeviceDispense` punya parser tanpa builder** — respons bisa dibaca, payload harus disusun tangan.
- **`ListResource` muncul sebagai parser kedua** di samping `List`, mengikuti nama kelas PHP.

Tujuh builder menyasar nama yang bukan resource FHIR R4 — `BillingStatus`, `ChargeItemResponse`,
`GenomicStudy`, `ImagingManifest`, `ImagingSelection`, `PurificationDecision`, `ResourceGuide` — bertanda
`not in R4` di bawah. Semuanya ada karena katalog SATUSEHAT sendiri memakainya; server R4 sungguhan
menolaknya.

---

## Resource index

| # | Resource | Builder | Parser | Spec |
|---|---|---|---|---|
| 1 | Account | `builder.NewAccountBuilder()` | yes | [R4](https://hl7.org/fhir/R4/account.html) |
| 2 | ActivityDefinition | `builder.NewActivityDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/activitydefinition.html) |
| 3 | AdverseEvent | `builder.NewAdverseEventBuilder()` | yes | [R4](https://hl7.org/fhir/R4/adverseevent.html) |
| 4 | AllergyIntolerance | `builder.NewAllergyIntoleranceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/allergyintolerance.html) |
| 5 | Appointment | `builder.NewAppointmentBuilder()` | yes | [R4](https://hl7.org/fhir/R4/appointment.html) |
| 6 | AppointmentResponse | `builder.NewAppointmentResponseBuilder()` | yes | [R4](https://hl7.org/fhir/R4/appointmentresponse.html) |
| 7 | AuditEvent | `builder.NewAuditEventBuilder()` | yes | [R4](https://hl7.org/fhir/R4/auditevent.html) |
| 8 | Basic | `builder.NewBasicBuilder()` | yes | [R4](https://hl7.org/fhir/R4/basic.html) |
| 9 | BillingStatus | `builder.NewBillingStatusBuilder()` | yes | **not in R4** |
| 10 | Binary | `builder.NewBinaryBuilder()` | yes | [R4](https://hl7.org/fhir/R4/binary.html) |
| 11 | BiologicallyDerivedProduct | `builder.NewBiologicallyDerivedProductBuilder()` | yes | [R4](https://hl7.org/fhir/R4/biologicallyderivedproduct.html) |
| 12 | BodyStructure | `builder.NewBodyStructureBuilder()` | yes | [R4](https://hl7.org/fhir/R4/bodystructure.html) |
| 13 | Bundle | `builder.NewBundleBuilder()` | yes | [R4](https://hl7.org/fhir/R4/bundle.html) |
| 14 | CapabilityStatement | `builder.NewCapabilityStatementBuilder()` | yes | [R4](https://hl7.org/fhir/R4/capabilitystatement.html) |
| 15 | CarePlan | `builder.NewCarePlanBuilder()` | yes | [R4](https://hl7.org/fhir/R4/careplan.html) |
| 16 | CareTeam | `builder.NewCareTeamBuilder()` | yes | [R4](https://hl7.org/fhir/R4/careteam.html) |
| 17 | CatalogEntry | `builder.NewCatalogEntryBuilder()` | yes | [R4](https://hl7.org/fhir/R4/catalogentry.html) |
| 18 | ChargeItem | `builder.NewChargeItemBuilder()` | yes | [R4](https://hl7.org/fhir/R4/chargeitem.html) |
| 19 | ChargeItemDefinition | `builder.NewChargeItemDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/chargeitemdefinition.html) |
| 20 | ChargeItemResponse | `builder.NewChargeItemResponseBuilder()` | yes | **not in R4** |
| 21 | Claim | `builder.NewClaimBuilder()` | yes | [R4](https://hl7.org/fhir/R4/claim.html) |
| 22 | ClaimResponse | `builder.NewClaimResponseBuilder()` | yes | [R4](https://hl7.org/fhir/R4/claimresponse.html) |
| 23 | ClinicalImpression | `builder.NewClinicalImpressionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/clinicalimpression.html) |
| 24 | Communication | `builder.NewCommunicationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/communication.html) |
| 25 | CommunicationRequest | `builder.NewCommunicationRequestBuilder()` | yes | [R4](https://hl7.org/fhir/R4/communicationrequest.html) |
| 26 | Composition | `builder.NewCompositionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/composition.html) |
| 27 | Condition | `builder.NewConditionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/condition.html) |
| 28 | Consent | `builder.NewConsentBuilder()` | yes | [R4](https://hl7.org/fhir/R4/consent.html) |
| 29 | Contract | `builder.NewContractBuilder()` | yes | [R4](https://hl7.org/fhir/R4/contract.html) |
| 30 | Coverage | `builder.NewCoverageBuilder()` | yes | [R4](https://hl7.org/fhir/R4/coverage.html) |
| 31 | CoverageEligibilityRequest | `builder.NewCoverageEligibilityRequestBuilder()` | yes | [R4](https://hl7.org/fhir/R4/coverageeligibilityrequest.html) |
| 32 | CoverageEligibilityResponse | `builder.NewCoverageEligibilityResponseBuilder()` | yes | [R4](https://hl7.org/fhir/R4/coverageeligibilityresponse.html) |
| 33 | DetectedIssue | `builder.NewDetectedIssueBuilder()` | yes | [R4](https://hl7.org/fhir/R4/detectedissue.html) |
| 34 | Device | `builder.NewDeviceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/device.html) |
| 35 | DeviceDefinition | `builder.NewDeviceDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/devicedefinition.html) |
| 36 | DeviceMetric | `builder.NewDeviceMetricBuilder()` | yes | [R4](https://hl7.org/fhir/R4/devicemetric.html) |
| 37 | DeviceRequest | `builder.NewDeviceRequestBuilder()` | yes | [R4](https://hl7.org/fhir/R4/devicerequest.html) |
| 38 | DeviceUseStatement | `builder.NewDeviceUseStatementBuilder()` | yes | [R4](https://hl7.org/fhir/R4/deviceusestatement.html) |
| 39 | DiagnosticReport | `builder.NewDiagnosticReportBuilder()` | yes | [R4](https://hl7.org/fhir/R4/diagnosticreport.html) |
| 40 | DocumentManifest | `builder.NewDocumentManifestBuilder()` | yes | [R4](https://hl7.org/fhir/R4/documentmanifest.html) |
| 41 | DocumentReference | `builder.NewDocumentReferenceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/documentreference.html) |
| 42 | EffectEvidenceSynthesis | `builder.NewEffectEvidenceSynthesisBuilder()` | yes | [R4](https://hl7.org/fhir/R4/effectevidencesynthesis.html) |
| 43 | Encounter | `builder.NewEncounterBuilder()` | yes | [R4](https://hl7.org/fhir/R4/encounter.html) |
| 44 | Endpoint | `builder.NewEndpointBuilder()` | yes | [R4](https://hl7.org/fhir/R4/endpoint.html) |
| 45 | EnrollmentRequest | `builder.NewEnrollmentRequestBuilder()` | yes | [R4](https://hl7.org/fhir/R4/enrollmentrequest.html) |
| 46 | EnrollmentResponse | `builder.NewEnrollmentResponseBuilder()` | yes | [R4](https://hl7.org/fhir/R4/enrollmentresponse.html) |
| 47 | EpisodeOfCare | `builder.NewEpisodeOfCareBuilder()` | yes | [R4](https://hl7.org/fhir/R4/episodeofcare.html) |
| 48 | EventDefinition | `builder.NewEventDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/eventdefinition.html) |
| 49 | Evidence | `builder.NewEvidenceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/evidence.html) |
| 50 | EvidenceVariable | `builder.NewEvidenceVariableBuilder()` | yes | [R4](https://hl7.org/fhir/R4/evidencevariable.html) |
| 51 | ExampleScenario | `builder.NewExampleScenarioBuilder()` | yes | [R4](https://hl7.org/fhir/R4/examplescenario.html) |
| 52 | ExplanationOfBenefit | `builder.NewExplanationOfBenefitBuilder()` | yes | [R4](https://hl7.org/fhir/R4/explanationofbenefit.html) |
| 53 | FamilyMemberHistory | `builder.NewFamilyMemberHistoryBuilder()` | yes | [R4](https://hl7.org/fhir/R4/familymemberhistory.html) |
| 54 | Flag | `builder.NewFlagBuilder()` | yes | [R4](https://hl7.org/fhir/R4/flag.html) |
| 55 | GenomicStudy | `builder.NewGenomicStudyBuilder()` | yes | **not in R4** |
| 56 | Goal | `builder.NewGoalBuilder()` | yes | [R4](https://hl7.org/fhir/R4/goal.html) |
| 57 | Group | `builder.NewGroupBuilder()` | yes | [R4](https://hl7.org/fhir/R4/group.html) |
| 58 | GuidanceResponse | `builder.NewGuidanceResponseBuilder()` | yes | [R4](https://hl7.org/fhir/R4/guidanceresponse.html) |
| 59 | HealthcareService | `builder.NewHealthcareServiceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/healthcareservice.html) |
| 60 | ImagingManifest | `builder.NewImagingManifestBuilder()` | yes | **not in R4** |
| 61 | ImagingSelection | `builder.NewImagingSelectionBuilder()` | yes | **not in R4** |
| 62 | ImagingStudy | `builder.NewImagingStudyBuilder()` | yes | [R4](https://hl7.org/fhir/R4/imagingstudy.html) |
| 63 | Immunization | `builder.NewImmunizationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/immunization.html) |
| 64 | ImmunizationEvaluation | `builder.NewImmunizationEvaluationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/immunizationevaluation.html) |
| 65 | ImmunizationRecommendation | `builder.NewImmunizationRecommendationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/immunizationrecommendation.html) |
| 66 | InsurancePlan | `builder.NewInsurancePlanBuilder()` | yes | [R4](https://hl7.org/fhir/R4/insuranceplan.html) |
| 67 | Invoice | `builder.NewInvoiceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/invoice.html) |
| 68 | Library | `builder.NewLibraryBuilder()` | yes | [R4](https://hl7.org/fhir/R4/library.html) |
| 69 | Linkage | `builder.NewLinkageBuilder()` | yes | [R4](https://hl7.org/fhir/R4/linkage.html) |
| 70 | List | `builder.NewListBuilder()` | — | [R4](https://hl7.org/fhir/R4/list.html) |
| 71 | Location | `builder.NewLocationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/location.html) |
| 72 | Measure | `builder.NewMeasureBuilder()` | yes | [R4](https://hl7.org/fhir/R4/measure.html) |
| 73 | MeasureReport | `builder.NewMeasureReportBuilder()` | yes | [R4](https://hl7.org/fhir/R4/measurereport.html) |
| 74 | Media | `builder.NewMediaBuilder()` | yes | [R4](https://hl7.org/fhir/R4/media.html) |
| 75 | Medication | `builder.NewMedicationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medication.html) |
| 76 | MedicationAdministration | `builder.NewMedicationAdministrationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicationadministration.html) |
| 77 | MedicationDispense | `builder.NewMedicationDispenseBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicationdispense.html) |
| 78 | MedicationKnowledge | `builder.NewMedicationKnowledgeBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicationknowledge.html) |
| 79 | MedicationRequest | `builder.NewMedicationRequestBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicationrequest.html) |
| 80 | MedicationStatement | `builder.NewMedicationStatementBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicationstatement.html) |
| 81 | MedicinalProduct | `builder.NewMedicinalProductBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproduct.html) |
| 82 | MedicinalProductAuthorization | `builder.NewMedicinalProductAuthorizationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductauthorization.html) |
| 83 | MedicinalProductContraindication | `builder.NewMedicinalProductContraindicationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductcontraindication.html) |
| 84 | MedicinalProductIndication | `builder.NewMedicinalProductIndicationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductindication.html) |
| 85 | MedicinalProductIngredient | `builder.NewMedicinalProductIngredientBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductingredient.html) |
| 86 | MedicinalProductInteraction | `builder.NewMedicinalProductInteractionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductinteraction.html) |
| 87 | MedicinalProductManufactured | `builder.NewMedicinalProductManufacturedBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductmanufactured.html) |
| 88 | MedicinalProductPackaged | `builder.NewMedicinalProductPackagedBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductpackaged.html) |
| 89 | MedicinalProductPharmaceutical | `builder.NewMedicinalProductPharmaceuticalBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductpharmaceutical.html) |
| 90 | MedicinalProductUndesirableEffect | `builder.NewMedicinalProductUndesirableEffectBuilder()` | yes | [R4](https://hl7.org/fhir/R4/medicinalproductundesirableeffect.html) |
| 91 | MessageDefinition | `builder.NewMessageDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/messagedefinition.html) |
| 92 | MessageHeader | `builder.NewMessageHeaderBuilder()` | yes | [R4](https://hl7.org/fhir/R4/messageheader.html) |
| 93 | MolecularSequence | `builder.NewMolecularSequenceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/molecularsequence.html) |
| 94 | NutritionOrder | `builder.NewNutritionOrderBuilder()` | yes | [R4](https://hl7.org/fhir/R4/nutritionorder.html) |
| 95 | Observation | `builder.NewObservationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/observation.html) |
| 96 | ObservationDefinition | `builder.NewObservationDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/observationdefinition.html) |
| 97 | OperationOutcome | `builder.NewOperationOutcomeBuilder()` | yes | [R4](https://hl7.org/fhir/R4/operationoutcome.html) |
| 98 | Organization | `builder.NewOrganizationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/organization.html) |
| 99 | OrganizationAffiliation | `builder.NewOrganizationAffiliationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/organizationaffiliation.html) |
| 100 | Patient | `builder.NewPatientBuilder()` | yes | [R4](https://hl7.org/fhir/R4/patient.html) |
| 101 | PaymentNotice | `builder.NewPaymentNoticeBuilder()` | yes | [R4](https://hl7.org/fhir/R4/paymentnotice.html) |
| 102 | PaymentReconciliation | `builder.NewPaymentReconciliationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/paymentreconciliation.html) |
| 103 | Person | `builder.NewPersonBuilder()` | yes | [R4](https://hl7.org/fhir/R4/person.html) |
| 104 | PlanDefinition | `builder.NewPlanDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/plandefinition.html) |
| 105 | Practitioner | `builder.NewPractitionerBuilder()` | yes | [R4](https://hl7.org/fhir/R4/practitioner.html) |
| 106 | PractitionerRole | `builder.NewPractitionerRoleBuilder()` | yes | [R4](https://hl7.org/fhir/R4/practitionerrole.html) |
| 107 | Procedure | `builder.NewProcedureBuilder()` | yes | [R4](https://hl7.org/fhir/R4/procedure.html) |
| 108 | Provenance | `builder.NewProvenanceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/provenance.html) |
| 109 | PurificationDecision | `builder.NewPurificationDecisionBuilder()` | yes | **not in R4** |
| 110 | Questionnaire | `builder.NewQuestionnaireBuilder()` | yes | [R4](https://hl7.org/fhir/R4/questionnaire.html) |
| 111 | QuestionnaireResponse | `builder.NewQuestionnaireResponseBuilder()` | yes | [R4](https://hl7.org/fhir/R4/questionnaireresponse.html) |
| 112 | RelatedPerson | `builder.NewRelatedPersonBuilder()` | yes | [R4](https://hl7.org/fhir/R4/relatedperson.html) |
| 113 | RequestGroup | `builder.NewRequestGroupBuilder()` | yes | [R4](https://hl7.org/fhir/R4/requestgroup.html) |
| 114 | ResearchDefinition | `builder.NewResearchDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/researchdefinition.html) |
| 115 | ResearchElementDefinition | `builder.NewResearchElementDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/researchelementdefinition.html) |
| 116 | ResearchStudy | `builder.NewResearchStudyBuilder()` | yes | [R4](https://hl7.org/fhir/R4/researchstudy.html) |
| 117 | ResearchSubject | `builder.NewResearchSubjectBuilder()` | yes | [R4](https://hl7.org/fhir/R4/researchsubject.html) |
| 118 | ResourceGuide | `builder.NewResourceGuideBuilder()` | yes | **not in R4** |
| 119 | RiskAssessment | `builder.NewRiskAssessmentBuilder()` | yes | [R4](https://hl7.org/fhir/R4/riskassessment.html) |
| 120 | RiskEvidenceSynthesis | `builder.NewRiskEvidenceSynthesisBuilder()` | yes | [R4](https://hl7.org/fhir/R4/riskevidencesynthesis.html) |
| 121 | Schedule | `builder.NewScheduleBuilder()` | yes | [R4](https://hl7.org/fhir/R4/schedule.html) |
| 122 | SearchParameter | `builder.NewSearchParameterBuilder()` | yes | [R4](https://hl7.org/fhir/R4/searchparameter.html) |
| 123 | ServiceRequest | `builder.NewServiceRequestBuilder()` | yes | [R4](https://hl7.org/fhir/R4/servicerequest.html) |
| 124 | Slot | `builder.NewSlotBuilder()` | yes | [R4](https://hl7.org/fhir/R4/slot.html) |
| 125 | Specimen | `builder.NewSpecimenBuilder()` | yes | [R4](https://hl7.org/fhir/R4/specimen.html) |
| 126 | SpecimenDefinition | `builder.NewSpecimenDefinitionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/specimendefinition.html) |
| 127 | Subscription | `builder.NewSubscriptionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/subscription.html) |
| 128 | Substance | `builder.NewSubstanceBuilder()` | yes | [R4](https://hl7.org/fhir/R4/substance.html) |
| 129 | SubstanceNucleicAcid | `builder.NewSubstanceNucleicAcidBuilder()` | yes | [R4](https://hl7.org/fhir/R4/substancenucleicacid.html) |
| 130 | SubstancePolymer | `builder.NewSubstancePolymerBuilder()` | yes | [R4](https://hl7.org/fhir/R4/substancepolymer.html) |
| 131 | SubstanceProtein | `builder.NewSubstanceProteinBuilder()` | yes | [R4](https://hl7.org/fhir/R4/substanceprotein.html) |
| 132 | SubstanceReferenceInformation | `builder.NewSubstanceReferenceInformationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/substancereferenceinformation.html) |
| 133 | SubstanceSourceMaterial | `builder.NewSubstanceSourceMaterialBuilder()` | yes | [R4](https://hl7.org/fhir/R4/substancesourcematerial.html) |
| 134 | SubstanceSpecification | `builder.NewSubstanceSpecificationBuilder()` | yes | [R4](https://hl7.org/fhir/R4/substancespecification.html) |
| 135 | SupplyDelivery | `builder.NewSupplyDeliveryBuilder()` | yes | [R4](https://hl7.org/fhir/R4/supplydelivery.html) |
| 136 | SupplyRequest | `builder.NewSupplyRequestBuilder()` | yes | [R4](https://hl7.org/fhir/R4/supplyrequest.html) |
| 137 | Task | `builder.NewTaskBuilder()` | yes | [R4](https://hl7.org/fhir/R4/task.html) |
| 138 | TestReport | `builder.NewTestReportBuilder()` | yes | [R4](https://hl7.org/fhir/R4/testreport.html) |
| 139 | TestScript | `builder.NewTestScriptBuilder()` | yes | [R4](https://hl7.org/fhir/R4/testscript.html) |
| 140 | VerificationResult | `builder.NewVerificationResultBuilder()` | yes | [R4](https://hl7.org/fhir/R4/verificationresult.html) |
| 141 | VisionPrescription | `builder.NewVisionPrescriptionBuilder()` | yes | [R4](https://hl7.org/fhir/R4/visionprescription.html) |
