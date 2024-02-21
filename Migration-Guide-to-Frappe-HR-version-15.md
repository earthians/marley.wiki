# Migration Guide to Frappe Health version 15

## Service/Medication Request

In a Patient Encounter, if any procedures, investigations, or therapy are prescribed, upon submission of the encounter, Service Requests will be created based on the prescriptions.

### How does this change affect you?

Previously service orders were maintained inside the child table in Patient Encounter and from version-15 onwards for this purpose a separate doc Service Request is introduced

Similarly Medication handling has been moved to Medication Request from Drug Prescription child table of Patient Encounter

Note: Medication won't temporarily affect the normal flow of Drug Prescriptions, i.e., you can simply add Items as before the upgrade without selecting Medications (this might get removed in one of the future minor versions).

### Documentation
[Service and Medication Request](https://frappehealth.com/docs/v15/user/manual/en/healthcare/servicemedicationrequest)

## Patient Appointment

To bill an Appointment order, the visit_charge_item and amount are fetched in the following order:

1. First, as configured in Healthcare Practitioner master (you’ll need to set the charges if you're setting an billing Item at this level)
2. Then, in Appointment Type master based on Medical Department
3. Finally, from the Healthcare Settings (billing Item only)

## Diagnostic Module

In one of the future versions, <b>Lab Test</b> and <b>Lab Test Template</b> will be phased out and for that introduced HL7 <b>Observation</b>, <b>Observation Template</b> and <b>Diagnostic Report</b> as better replacements. We recommend you start using the new Diagnostic Module.

Note: The existing Lab Tests will be migrated as Observations

### Documentations
[Observation](https://frappehealth.com/docs/v15/user/manual/en/healthcare/observation)

[Observation Template](https://frappehealth.com/docs/v15/user/manual/en/healthcare/observation-template)

[Diagnostic Report](https://frappehealth.com/docs/v15/user/manual/en/healthcare/diagnostic-report)

