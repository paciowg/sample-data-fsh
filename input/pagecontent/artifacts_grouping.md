<<<<<<< HEAD
=======
## Sample Data Resource Map
>>>>>>> 11958b7 (Update sample data depot navigation and guidance pages.)

<!--
Developer note: This page is intended to replace the previous reader-facing purpose of artifacts_grouping.md / "Artifacts by Group" with the Sample Data Resource Map concept. Keep the source filename and generated URL unless the team intentionally decides to rename them.
-->

This page provides a quick map of PACIO sample data resources by persona, topic, and resource family. For clinical context and scenario narrative, use the related persona pages.

> **Contributor note:** Before creating or updating sample data, review the [Examples Style Guide](style_guide.html), [Synthetic Persona Overview](synthetic_personas.html), and [AI-Assisted Contributor Guidance](ai_assisted_contributor_guidance.html) if appropriate. Contributors should make minimal changes to existing sample data and avoid broad cleanup, unrelated renaming, reformatting, duplicate narrative content, or clinical rewrites to existing data unless specifically requested. Resource map updates should stay brief and link-oriented; clinical narrative belongs on persona pages.

### How to Use This Page

Use this page to find related resources, identify existing examples before creating new ones, and understand which resource families support each sample data area. This page should be brief and link-oriented. It should not duplicate full clinical narratives from persona pages or duplicate the generated Artifact Index.

The links below intentionally point to authored context pages, worked examples, and the generated Artifact Index rather than attempting to reproduce every generated resource page.

### Persona-Based Resource Groups

#### Betsy Smith-Johnson Resources

Resources supporting the Betsy Smith-Johnson Home Health to Emergency Department Scenario.

Related links:

- [Betsy Smith-Johnson Home Health to Emergency Department Scenario](pacio_persona_betsySmithJohnson.html)
- [Synthetic Persona Overview](synthetic_personas.html)
- [Artifact Index](artifacts.html)

Primary resource families:

- Core persona resources: `Patient`, related person, care team, and demographic context.
- Transition of care resources: `DocumentReference`, `Composition`, `Bundle`, `CarePlan`, and `ServiceRequest`.
- Assessment and questionnaire resources: `Questionnaire`, `QuestionnaireResponse`, and `Observation`.
- Medication resources: `MedicationRequest`, `MedicationStatement`, `MedicationAdministration`, and medication lists.
- Pressure ulcer and wound care resources: `Condition`, `Observation`, `DeviceRequest`, and wound-care planning resources.
- Documents and bundles: exchange-ready document and bundle examples.

### Topic-Based Resource Groups

#### Questionnaires and Assessments

Questionnaire and questionnaire response examples used to support assessment-driven workflows.

Related links:

- [Artifact Index](artifacts.html)
- [PROMIS-10 QR to Observation Conversion](promis10_qr_observation_conversion.html)

Related resources may include:

- `Questionnaire`
- `QuestionnaireResponse`
- `Observation`

#### PROMIS-10 QR to Observation Conversion

Worked example showing how a PROMIS-10 `QuestionnaireResponse` is represented as a set of derived `Observation` resources.

Related links:

- [PROMIS-10 QR to Observation Conversion](promis10_qr_observation_conversion.html)
- [Artifact Index](artifacts.html)

Related resources may include:

- `Questionnaire`
- `QuestionnaireResponse`
- `Observation`
- `Bundle`

#### Medication Resources

Medication-related examples used to support medication list, medication request, medication statement, and medication risk workflows.

Related links:

- [Artifact Index](artifacts.html)
- [Betsy Smith-Johnson Home Health to Emergency Department Scenario](pacio_persona_betsySmithJohnson.html)

Related resources may include:

- `MedicationRequest`
- `MedicationStatement`
- `MedicationAdministration`
- `List`

#### Transition of Care Resources

Transition of care examples used to represent patient movement and exchange of supporting clinical information across care settings.

Related links:

- [Artifact Index](artifacts.html)
- [Betsy Smith-Johnson Home Health to Emergency Department Scenario](pacio_persona_betsySmithJohnson.html)

Related resources may include:

- `DocumentReference`
- `Composition`
- `Bundle`
- `CarePlan`
- `ServiceRequest`

#### Shared Infrastructure Resources

Reusable organizations, locations, practitioners, and practitioner roles used across sample data personas and scenarios.

Related links:

- [Artifact Index](artifacts.html)
- [Examples Style Guide: Shared Infrastructure Resource Files](style_guide.html#shared-infrastructure-resource-files)
- [Synthetic Persona Overview](synthetic_personas.html)


Related resources may include:

- `Organization`
- `Location`
- `Practitioner`
- `PractitionerRole`

#### Documents and Bundles

Document and bundle examples used to package or reference clinical information for exchange.

Related links:

- [Artifact Index](artifacts.html)
- [Betsy Smith-Johnson Home Health to Emergency Department Scenario](pacio_persona_betsySmithJohnson.html)

Related resources may include:

### Document references
* [Discharge summary document from hospital](DocumentReference-BSJ1-documentReference-ED-dischargeSummary-01.html)
* [Discharge summary document from SNF](DocumentReference-BSJ1-documentReference-SNF-dischargeSummary-01.html)

### Locations
* [Metro Hospital Emergency Department](Location-org-Loc-ED-Metro-Hospital.html)
* [Motor City Nursing Facility](Location-org-Loc-Motor-City-Skilled-Nursing-Facility.html)
* [Motown Home Health](Location-org-Loc-Motown-Home-Health.html)
* [Michigan Primary Health Care Associates](Location-org-Loc-Michigan-Primary-Health-Care-A.html)
* [Renaissance Pharmacy](Location-org-Loc-Renaissance-Pharmacy.html)
* [The Vernon Center](Location-org-Loc-The-Vernon-Center.html)

### Nutrition order
* [Nutrition order - SNF discharge diet](NutritionOrder-betsysmith-johnson01-SNFDischargeDiet.html)

### Observations
* [Hemoglobin](Observation-betsysmith-johnson01-Lab-Hemoglobin-01.html)

### Organizations
* [Neuro Care Inc.](Organization-org-Neuro-Care-Inc.html)
* [Metro Hospital Emergency Department](Organization-org-ED-Metro-Hospital.html)
* [Motor City Skilled Nursing Facility](Organization-org-Motor-City-Skilled-Nursing-Facility.html)
* [Motown Home Health](Organization-org-Motown-Home-Health.html)
* [Michigan Primary Health Care Associates](Organization-org-Michigan-Primary-Health-Care-A.html)
* [The Vernon Center](Organization-org-The-Vernon-Center.html)

### Questionnaire
<!-- * [Zarit Burden Interview](Questionnaire-questionnaire-ZBI22.html) --> 


### Questionnaire response
<!-- * [Zarit Burden Interview responses](QuestionnaireResponse-BSJ1-QuestionnaireResponse-GlobalAlliant-01.html) -->
* [Stroke scale responses](QuestionnaireResponse-betsysmith-johnson01-qr-strokescale-01.html)

### Related persons
* [Charles Johnson, Betsy Smith-Johnson's son and healthcare agent](RelatedPerson-relatedPerson-CharlesJohnson01.html)
* [Lisa Johnson, Betsy Smith-Johnson's daughter in-law, Charles' wife](RelatedPerson-relatedPerson-LisaJohnson01.html)
* [Howard Thompson, witness](RelatedPerson-relatedPerson-HowardThompson-01.html)
* [Tanya Williams, witness](RelatedPerson-relatedPerson-TanyaWilliams-01.html)

### Service requests
* [Request for medication reconciliation at SNF](ServiceRequest-betsysmith-johnson01-MedRecOrder.html)
* [Request for follow-up visit with primary care provider](ServiceRequest-betsysmith-johnson01-PCPFollowUp.html)
* [Request for occupational therapy assessment for SNF discharge](ServiceRequest-betsysmith-johnson01-SNFDischargeCallOTRefer.html)
* [Request for SNF discharge order by physician](ServiceRequest-betsysmith-johnson01-SNFDischargeCallOrder.html)
* [Request for speech therapy assessment for SNF discharge](ServiceRequest-betsysmith-johnson01-SNFDischargeCallSLPRefer.html)
* [Request for blood chemistry for SNF discharge](ServiceRequest-betsysmith-johnson01-SNFDischargeLabOrderBMP.html)
* [Request for complete blood count without differential for SNF discharge](ServiceRequest-betsysmith-johnson01-SNFDischargeLabOrderCBC.html)
* [Request for physical therapy assessment for SNF discharge](ServiceRequest-betsysmith-johnson01-SNFDischargePTRefer.html)
* [Request for consulting clinical pharmacist for medication reconciliation at SNF](ServiceRequest-betsysmith-johnson01-ServiceRequest-med-rec-order-01.html)

### Vital signs
* [Panel of vital signs collected](Observation-betsysmith-johnson01-vital-signs-01.html)
* [Body weight](Observation-betsysmith-johnson01-observation-bodyweight-01.html)
* [Body height](Observation-betsysmith-johnson01-observation-bodyheight-01.html)
* [Body mass index](Observation-betsysmith-johnson01-observation-bmi-01.html)
* [Blood pressure](Observation-betsysmith-johnson01-observation-bp-01.html)
* [Heart rate](Observation-betsysmith-johnson01-observation-heartrate-01.html)
* [Respiratory rate](Observation-betsysmith-johnson01-observation-respirationrate-01.html)
* [Body temperature](Observation-betsysmith-johnson01-observation-bodytemp-01.html)
* [Pulse oximetry](Observation-betsysmith-johnson01-observation-oxygensat-01.html)

## Persona: Wilma Marina

### Wilma Marina clinical resources

* [Patient: patient-wilmamarina01](Patient-patient-wilmamarina01.html)
* [RelatedPerson: relatedPerson-CharlesMarina01](RelatedPerson-relatedPerson-CharlesMarina01.html)
* [RelatedPerson: relatedPerson-LisaMarina01](RelatedPerson-relatedPerson-LisaMarina01.html)
* [AllergyIntolerance: wilmamarina01-AllergyACE](AllergyIntolerance-wilmamarina01-AllergyACE.html)
* [Condition: wilmamarina01-Condition-Depression-01](Condition-wilmamarina01-Condition-Depression-01.html)
* [Condition: wilmamarina01-Condition-Diabetes-01](Condition-wilmamarina01-Condition-Diabetes-01.html)
* [Condition: wilmamarina01-Condition-Hyperlipidemia-01](Condition-wilmamarina01-Condition-Hyperlipidemia-01.html)
* [Condition: wilmamarina01-Condition-Hyperglycemia-01](Condition-wilmamarina01-Condition-Hyperglycemia-01.html)
* [Condition: wilmamarina01-Condition-PressureUlcer-Stage2-20260415](Condition-wilmamarina01-Condition-PressureUlcer-Stage2-20260415.html)
* [DiagnosticReport: wilmamarina01-lipid-panel-01](DiagnosticReport-wilmamarina01-lipid-panel-01.html)
* [Observation: wilmamarina01-observation-cholesterol-01](Observation-wilmamarina01-observation-cholesterol-01.html)
* [Observation: wilmamarina01-observation-triglyceride-01](Observation-wilmamarina01-observation-triglyceride-01.html)
* [Observation: wilmamarina01-observation-hdl-01](Observation-wilmamarina01-observation-hdl-01.html)
* [Observation: wilmamarina01-observation-ldl-01](Observation-wilmamarina01-observation-ldl-01.html)
* [Observation: wilmamarina01-A1C-01](Observation-wilmamarina01-A1C-01.html)
* [Observation: wilmamarina01-A1C-02](Observation-wilmamarina01-A1C-02.html)
* [Observation: wilmamarina01-A1C-03](Observation-wilmamarina01-A1C-03.html)
* [QuestionnaireResponse: wilmamarina01-qr-phq9-snf-admission-01](QuestionnaireResponse-wilmamarina01-qr-phq9-snf-admission-01.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44250-9](Observation-wilmamarina01-qr-phq9-snf-admission-01-44250-9.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44255-8](Observation-wilmamarina01-qr-phq9-snf-admission-01-44255-8.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44259-0](Observation-wilmamarina01-qr-phq9-snf-admission-01-44259-0.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44254-1](Observation-wilmamarina01-qr-phq9-snf-admission-01-44254-1.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44251-7](Observation-wilmamarina01-qr-phq9-snf-admission-01-44251-7.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44258-2](Observation-wilmamarina01-qr-phq9-snf-admission-01-44258-2.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44252-5](Observation-wilmamarina01-qr-phq9-snf-admission-01-44252-5.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44253-3](Observation-wilmamarina01-qr-phq9-snf-admission-01-44253-3.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44260-8](Observation-wilmamarina01-qr-phq9-snf-admission-01-44260-8.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-44261-6](Observation-wilmamarina01-qr-phq9-snf-admission-01-44261-6.html)
* [Observation: wilmamarina01-qr-phq9-snf-admission-01-c650aa67](Observation-wilmamarina01-qr-phq9-snf-admission-01-c650aa67.html)
* [QuestionnaireResponse: wilmamarina01-qr-phq9-snf-discharge-01](QuestionnaireResponse-wilmamarina01-qr-phq9-snf-discharge-01.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44250-9](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44250-9.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44255-8](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44255-8.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44259-0](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44259-0.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44254-1](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44254-1.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44251-7](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44251-7.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44258-2](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44258-2.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44252-5](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44252-5.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44253-3](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44253-3.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44260-8](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44260-8.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-44261-6](Observation-wilmamarina01-qr-phq9-snf-discharge-01-44261-6.html)
* [Observation: wilmamarina01-qr-phq9-snf-discharge-01-c650aa67](Observation-wilmamarina01-qr-phq9-snf-discharge-01-c650aa67.html)
* [Bundle: wilmamarina01-SMP-Bundle-0-HomeMeds](Bundle-wilmamarina01-SMP-Bundle-0-HomeMeds.html)
* [List: wm1-smp-medListNew-0](List-wm1-smp-medListNew-0.html)
* [MedicationRequest: wm1-smp-medrx-sertraline-0-15](MedicationRequest-wm1-smp-medrx-sertraline-0-15.html)
* [MedicationRequest: wm1-smp-medrx-jardiance-0-10](MedicationRequest-wm1-smp-medrx-jardiance-0-10.html)
* [MedicationRequest: wm1-smp-medrx-lipitor-0-11](MedicationRequest-wm1-smp-medrx-lipitor-0-11.html)
* [MedicationStatement: wm1-smp-medstmt-sertraline-0-15](MedicationStatement-wm1-smp-medstmt-sertraline-0-15.html)
* [MedicationStatement: wm1-smp-medstmt-jardiance-0-10](MedicationStatement-wm1-smp-medstmt-jardiance-0-10.html)
* [MedicationStatement: wm1-smp-medstmt-lipitor-0-11](MedicationStatement-wm1-smp-medstmt-lipitor-0-11.html)
* [List: wm1-smp-medListNew-5](List-wm1-smp-medListNew-5.html)
* [MedicationRequest: wm1-smp-medrx-jardiance-5-1](MedicationRequest-wm1-smp-medrx-jardiance-5-1.html)
* [MedicationRequest: wm1-smp-medrx-sertraline-5-2](MedicationRequest-wm1-smp-medrx-sertraline-5-2.html)
* [MedicationRequest: wm1-smp-medrx-lipitor-5-3](MedicationRequest-wm1-smp-medrx-lipitor-5-3.html)
* [MedicationStatement: wm1-smp-medstmt-jardiance-5-1](MedicationStatement-wm1-smp-medstmt-jardiance-5-1.html)
* [MedicationStatement: wm1-smp-medstmt-sertraline-5-2](MedicationStatement-wm1-smp-medstmt-sertraline-5-2.html)
* [MedicationStatement: wm1-smp-medstmt-lipitor-5-3](MedicationStatement-wm1-smp-medstmt-lipitor-5-3.html)
* [Goal: wm1-goal-attend-wedding-20260226](Goal-wm1-goal-attend-wedding-20260226.html)
* [CarePlan: wm1-careplan-discharge-20260226](CarePlan-wm1-careplan-discharge-20260226.html)
* [CarePlan: wm1-careplan-discharge-update-20260415](CarePlan-wm1-careplan-discharge-update-20260415.html)
* [DeviceRequest: wm1-deviceRequest-walker-20260226](DeviceRequest-wm1-deviceRequest-walker-20260226.html)
* [DeviceRequest: wm1-deviceRequest-wheelchair-20260226](DeviceRequest-wm1-deviceRequest-wheelchair-20260226.html)
* [DeviceRequest: wm1-deviceRequest-negativePressureWoundPump-20260415](DeviceRequest-wm1-deviceRequest-negativePressureWoundPump-20260415.html)
* [Device: wm1-device-walker-20260226](Device-wm1-device-walker-20260226.html)
* [Device: wm1-device-wheelchair-20260226](Device-wm1-device-wheelchair-20260226.html)
* [Device: wm1-device-negativePressureWoundPump-20260415](Device-wm1-device-negativePressureWoundPump-20260415.html)
* [Observation: wm1-Braden-Assessment-20260227](Observation-wm1-Braden-Assessment-20260227.html)
* [Observation: wm1-Braden-SensoryPerception-20260227](Observation-wm1-Braden-SensoryPerception-20260227.html)
* [Observation: wm1-Braden-Moisture-20260227](Observation-wm1-Braden-Moisture-20260227.html)
* [Observation: wm1-Braden-Activity-20260227](Observation-wm1-Braden-Activity-20260227.html)
* [Observation: wm1-Braden-Mobility-20260227](Observation-wm1-Braden-Mobility-20260227.html)
* [Observation: wm1-Braden-Nutrition-20260227](Observation-wm1-Braden-Nutrition-20260227.html)
* [Observation: wm1-Braden-FrictionShear-20260227](Observation-wm1-Braden-FrictionShear-20260227.html)
* [Observation: wm1-Braden-TotalScore-20260227](Observation-wm1-Braden-TotalScore-20260227.html)
* [Observation: wm1-Braden-Assessment-20260415](Observation-wm1-Braden-Assessment-20260415.html)
* [Observation: wm1-Braden-SensoryPerception-20260415](Observation-wm1-Braden-SensoryPerception-20260415.html)
* [Observation: wm1-Braden-Moisture-20260415](Observation-wm1-Braden-Moisture-20260415.html)
* [Observation: wm1-Braden-Activity-20260415](Observation-wm1-Braden-Activity-20260415.html)
* [Observation: wm1-Braden-Mobility-20260415](Observation-wm1-Braden-Mobility-20260415.html)
* [Observation: wm1-Braden-Nutrition-20260415](Observation-wm1-Braden-Nutrition-20260415.html)
* [Observation: wm1-Braden-FrictionShear-20260415](Observation-wm1-Braden-FrictionShear-20260415.html)
* [Observation: wm1-Braden-TotalScore-20260415](Observation-wm1-Braden-TotalScore-20260415.html)
* [Condition: wilmamarina01-Condition-InfectedSkinUlcer-20260714](Condition-wilmamarina01-Condition-InfectedSkinUlcer-20260714.html)
* [Observation: wm1-vital-signs-20260707](Observation-wm1-vital-signs-20260707.html)
* [Observation: wm1-body-temperature-20260707](Observation-wm1-body-temperature-20260707.html)
* [Observation: wm1-vital-signs-20260714](Observation-wm1-vital-signs-20260714.html)
* [Observation: wm1-body-temperature-20260714](Observation-wm1-body-temperature-20260714.html)
* [Practitioner: Practitioner-NichelleLorna](Practitioner-Practitioner-NichelleLorna.html)
* [PractitionerRole: PractitionerRole-RN-NichelleLorna](PractitionerRole-PractitionerRole-RN-NichelleLorna.html)
- `DocumentReference`
- `Composition`
- `Bundle`
