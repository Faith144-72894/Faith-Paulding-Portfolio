# Salesforce implementation lab

Status: proposed procedure, not executed or verified against current vendor UI. Use synthetic data and authorized sandbox only. Review pricing, permissions and version-specific documentation first.

## AI TPM extension: Salesforce Agentforce service workflow (planned)

**Scenario:** A fictional enterprise wants to answer routine customer inquiries using an AI service agent while preserving human ownership of sensitive or unresolved cases.

**Proposed implementation scope:** Salesforce administration and CRM data model; permission sets; a synthetic case and approved knowledge base; Agentforce Service Agent; Flow/Omni-Channel human handoff. Verify sandbox entitlements and current vendor documentation before configuration.

| Program milestone | Acceptance evidence |
|---|---|
| Define case taxonomy and access boundaries | Approved synthetic data schema, use-case scope and access matrix |
| Configure agent and grounding | Versioned prompt/action definitions and a labeled evaluation dataset |
| Validate service workflow | Test routine answers, unsupported requests, permission boundaries and human handoff |
| Review readiness | Document evaluation outcomes, critical failures, rollback, ownership and operating cost |
| Pilot and measure | Baseline resolution time, escalation accuracy, answer quality, adoption and cost per resolved case |

Proposed acceptance gates: no unauthorized data access, no unsupported high-risk actions, correct handoff when the agent cannot resolve the case, and a stakeholder-approved answer-quality threshold. No results have been measured. This is a planned sandbox lab, not a deployed Agentforce solution.

Vendor reference: [Salesforce — Get to Know Agentforce Service Agent](https://help.salesforce.com/s/articleView?id=service.bots_service_asa_about.htm&language=en_US&type=5).

## 01. Open sandbox Setup

![Original instructional step card](screens/01.svg)

**Action:** Open sandbox Setup.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 02. select Object Manager

![Original instructional step card](screens/02.svg)

**Action:** select Object Manager.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 03. create custom Application Request object

![Original instructional step card](screens/03.svg)

**Action:** create custom Application Request object.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 04. add status and owner fields

![Original instructional step card](screens/04.svg)

**Action:** add status and owner fields.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 05. configure permission set

![Original instructional step card](screens/05.svg)

**Action:** configure permission set.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 06. open Flow Builder

![Original instructional step card](screens/06.svg)

**Action:** open Flow Builder.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 07. create record-triggered flow

![Original instructional step card](screens/07.svg)

**Action:** create record-triggered flow.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 08. debug with synthetic record

![Original instructional step card](screens/08.svg)

**Action:** debug with synthetic record.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

## 09. activate only in sandbox

![Original instructional step card](screens/09.svg)

**Action:** activate only in sandbox.

**Evidence:** Capture the actual interface or terminal output after completing this action. Record version, settings (redact credentials), result and any error. Do not mark passed until observed.

