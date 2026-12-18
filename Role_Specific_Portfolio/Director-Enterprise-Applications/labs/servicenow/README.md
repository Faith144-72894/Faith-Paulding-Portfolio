# ServiceNow implementation lab

Status: proposed procedure, not executed or verified against current vendor UI. Use synthetic data and authorized sandbox only. Review pricing, permissions and version-specific documentation first.

## AI TPM extension: ServiceNow Now Assist for ITSM (planned)

**Scenario:** A fictional IT service desk needs faster incident triage and consistent handoff notes without bypassing service owners or approval controls.

**Proposed implementation scope:** synthetic incident records; scoped workflows, access roles and approval; Now Assist for ITSM incident summarization and resolution-note assistance; service owner review with exception escalation. Verify sandbox product entitlements and current vendor documentation before configuration.

| Program milestone | Acceptance evidence |
|---|---|
| Define incident types and owners | Approved synthetic record schema, triage requirements and access matrix |
| Configure AI-assisted workflow | Versioned configuration and documented human approval points |
| Evaluate summaries and suggestions | Compare generated output with labeled source records; test omissions, invented details and unauthorized access |
| Review readiness | Record quality, critical failures, escalation outcomes, operating risks and rollback |
| Pilot and measure | Baseline time to triage, handoff accuracy, resolution time, adoption and cost per incident |

Proposed acceptance gates: zero critical confidentiality or access-control failures, no invented critical incident facts, appropriate escalation, and an approved quality threshold. No results have been measured. This is a planned sandbox lab, not a deployed Now Assist solution.

Vendor reference: [ServiceNow — Use generative AI skills for ITSM](https://www.servicenow.com/docs/r/it-service-management/now-assist-for-it-service-management-itsm/using-now-assist-for-itsm.html).

## 01. Open personal developer instance

![Original instructional step card](screens/01.svg)

**Action:** Open personal developer instance.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 02. select application development workspace

![Original instructional step card](screens/02.svg)

**Action:** select application development workspace.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 03. create scoped application

![Original instructional step card](screens/03.svg)

**Action:** create scoped application.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 04. define request table

![Original instructional step card](screens/04.svg)

**Action:** define request table.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 05. configure fields and roles

![Original instructional step card](screens/05.svg)

**Action:** configure fields and roles.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 06. open Flow Designer

![Original instructional step card](screens/06.svg)

**Action:** open Flow Designer.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 07. add record trigger and approval

![Original instructional step card](screens/07.svg)

**Action:** add record trigger and approval.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 08. test synthetic request

![Original instructional step card](screens/08.svg)

**Action:** test synthetic request.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 09. inspect execution details

![Original instructional step card](screens/09.svg)

**Action:** inspect execution details.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

