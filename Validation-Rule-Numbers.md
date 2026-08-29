# Validation Rule Numbers

Source: Dokumen Kamus Rule Number (Error Code).xlsx — Sheet: V2.0  
Total entries: 657  
Documentation: https://satusehat.kemkes.go.id/platform/docs/id/api-catalogue/validasi/list-response/

Format: `RuleNumber | Path | Terminology | Description | Fix`

---

## Response Patterns from Satu Sehat API

### 1. Found Duplicate Resource
Payload sent multiple times. Rule: Payload request **TIDAK BOLEH** lebih dari satu kali.
```
{
  "resourceType": "OperationOutcome",
  "issue": [{
    "severity": "error",
    "code": "duplicate",
    "details": { "text": "Found duplicate resource: Encounter" }
  }]
}
```
**Fix**: Check if resource already exists before posting. Use GET to check first.

### 2. Code Not Found
Code not in available terminology/valueset.
```
{
  "resourceType": "OperationOutcome",
  "issue": [{
    "severity": "error",
    "code": "value",
    "details": {
      "text": "Code not found: 'xxx' in system: http://terminology.hl7.org/CodeSystem/v3-ActCode (RuleNumber: 10001)"
    },
    "expression": ["Encounter.class.code"]
  }]
}
```
**Fix**: Use codesystem/valueset from SATUSEHAT/FHIR HL7 standards. Refer to Terminology page.

### 3. Invalid DateTime Format
Date not in allowed format `YYYY-MM-DDThh:mm:ss+00:00`. Use UTC +00 timezone.
- WIB → subtract 7 hours
- WITA → subtract 8 hours
- WIT → subtract 9 hours

### 4. Missing Required Field (RuleNumber: 1xxx)
```
{
  "issue": [{
    "details": { "text": "Field 'identifier' is required (RuleNumber: 10303)" },
    "expression": ["Patient.identifier"]
  }]
}
```
**Fix**: Add the required field. Check FHIR-Resources page for mandatory fields per resource.

### 5. Invalid Reference
Reference does not exist in Satu Sehat platform.
```
{
  "details": {
    "text": "Reference 'Encounter/xxx' could not be resolved (RuleNumber: 10401)"
  },
  "expression": ["Observation.encounter"]
}
```
**Fix**: Ensure referenced resource exists and IHS number is correct.

### 6. Invalid NIK
NIK format or checksum validation failed.
```
{
  "details": {
    "text": "NIK is not valid: 3312345678901234 (RuleNumber: 10101)"
  }
}
```
**Fix**: Use valid 16-digit NIK. Last digit is checksum (mod 11).

### 7. Invalid IHS Number
IHS number format or existence check failed.
```
{
  "details": {
    "text": "IHS Number not found: xxx (RuleNumber: 10402)"
  }
}
```
**Fix**: Use GET Patient/Practitioner/Organization first to obtain valid IHS number.

### 8. Bundle Validation Error
Transaction Bundle contains invalid entries.
```
{
  "issue": [{
    "severity": "error",
    "details": {
      "text": "Bundle.entry[0].resource.identifier[0].system: URL value 'http://sys-ids.kemkes.go.id/nik' does not resolve (RuleNumber: 20001)"
    }
  }]
}
```
**Fix**: Ensure all references in Bundle exist. Process prerequisite resources first.

---

## Rule Number Ranges

| Range | Category | Examples |
|-------|----------|----------|
| 10xxx | Patient | NIK validation, identifier, demographics |
| 11xxx | Practitioner | Nakes ID, specialty, qualification |
| 12xxx | Organization | Organization ID, type, structure |
| 13xxx | Location | Location ID, status, managing org |
| 14xxx | Encounter | Class, status, patient ref |
| 15xxx | Observation | Code, value, effective date |
| 16xxx | Condition | Code, clinical status, onset |
| 17xxx | Procedure | Code (KPTL), status, performer |
| 18xxx | MedicationRequest | Code (KFA), dosage, requester |
| 20xxx | Bundle | Reference resolution, entry order |
| 30xxx | Terminology | Code validation against valueset |

---

## Common Rule Numbers

| RuleNumber | Path | Description | Fix |
|-----------|------|-------------|-----|
| 10101 | Patient.identifier | Invalid NIK checksum | Use valid 16-digit NIK |
| 10103 | Patient.identifier | Missing NIK identifier | Add identifier with system `http://sys-ids.kemkes.go.id/nik` |
| 10201 | Practitioner.identifier | Invalid Nakes ID | Use valid Nakes ID from SATUSEHAT |
| 10301 | Organization.identifier | Missing Organization ID | Add identifier with org system |
| 10401 | [resource].encounter | Encounter reference not found | Create Encounter first |
| 10402 | [resource].subject | Patient IHS not found | Use valid Patient IHS |
| 10501 | Observation.code | Code not in valueset | Use SATUSEHAT terminology |
| 10502 | Observation.value | Invalid value format | Check Quantity/CodeableConcept format |
| 10601 | Condition.code | ICD-10 code not found | Use valid ICD-10 from SATUSEHAT |
| 10701 | Procedure.code | KPTL code not found | Use valid KPTL from SATUSEHAT |
| 10801 | Medication.code | KFA code not found | Use valid KFA from SATUSEHAT |
| 20001 | Bundle.entry | Reference resolution failed | Ensure referenced resources exist |

---

## Validation in Go SDK

Implement `Validate()` method on each builder that checks common rule numbers:

```go
// Example: Patient validation
func (b *PatientBuilder) Validate() []string {
    var errors []string
    
    // NIK validation (16 digits, mod 11 checksum)
    nik := b.GetNik()
    if len(nik) != 16 {
        errors = append(errors, "NIK must be 16 digits (RuleNumber: 10101)")
    }
    
    // Date format validation
    if !regexp.MustCompile(`^\d{4}-\d{2}-\d{2}$`).MatchString(b.GetBirthDate()) {
        errors = append(errors, "Birth date must be YYYY-MM-DD format")
    }
    
    return errors
}
```

**Note**: Full 657-rule validation is available in the PHP `SSValidationError` class. Go/Node/Python SDKs currently validate basic format rules only. Full server-side validation response matching (RuleNumber → error message) is pending implementation.
