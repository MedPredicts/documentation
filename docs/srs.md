# Software Requirements Specification (PA2)

Owner: Sanat Bogenbayev. Baseline for tag `pa2`. IDs FR-01 to FR-13 and NFR-01 to NFR-09 keep the meaning they have in [document 06](../06_Спецификация_требований.md); FR-14 and NFR-10 are new. Where the two documents differ, this one applies.

## 1. Purpose and scope

MedPredict is an educational research prototype. A user enters indicators, a Java server runs a trained model, and the browser shows the estimate with its unit, version, error and limitations. Version 1.0 has two modules: M1 (diabetes progression) and M2 (current systolic blood pressure, SBP). It does not diagnose, advise on treatment or replace a measurement.

Users: medical students, trainee nurses, data-science students and researchers. Patients are not a target group.

Interfaces: `GET /api/v1/model/info` and `POST /api/v1/predictions`, see the [API contract](https://github.com/MedPredicts/frontend/blob/main/docs/api-contract.md).

Priorities use MoSCoW. Status is as of 24 December 2026.

## 2. Functional requirements

| ID | Requirement | Priority | Acceptance criterion | Test | Status |
| --- | --- | --- | --- | --- | --- |
| FR-01 | Show the purpose, the active mode and the limitations | Must | The start page and the form name the mode; a demo value is labelled as a fixed example; every result carries the non-diagnostic warning | AT-01 | Implemented |
| FR-02 | Build the form from server metadata | Must | No input or POST before a valid GET /model/info; field order, labels, types and units equal the metadata; a failed GET offers an explicit retry | AT-02 | Implemented |
| FR-03 | Validate input on the client and on the server | Must | Missing, non-numeric, out-of-range and unknown values are rejected; the message is linked to its field; the server returns HTTP 400 with the field name | AT-03 | Implemented |
| FR-04 | Send one explicit request and check the response | Must | One click creates one POST; numbers stay JSON numbers; a response with a wrong unit or shape is not shown as a result | AT-04 | Implemented |
| FR-05 | Cancel a request and ignore stale responses | Must | Cancel, edit or leaving the page hides the old result; a late response is dropped; the entered values stay | AT-05 | Implemented |
| FR-06 | Explain errors without a demo fallback | Must | Network, timeout, server and contract errors are distinguished; input is kept; the real mode never shows the demo value | AT-06 | Implemented |
| FR-07 | Show the result in context | Must | Value, unit, model version, submitted inputs and warning are visible; editing the form hides the result | AT-07 | Implemented |
| FR-08 | Export the received result to PDF | Should | The PDF repeats language, inputs, units, result and warning; no second POST is sent | AT-08 | Implemented |
| FR-09 | Support Russian, Kazakh and English | Should | All client texts are translated; input survives a language change; Accept-Language reaches the backend | AT-09 | Implemented |
| FR-10 | Estimate current SBP with the trained M2 model | Must | The onnx profile returns a value from the checksum-verified bundle; Python and Java differ by at most 0.01 mmHg on 20 or more vectors | AT-10 | Implemented for M2 |
| FR-11 | Keep account and history disabled | Won't | The pages explain that the function is unavailable; no control simulates success | AT-11 | Implemented |
| FR-12 | Choose module M1 or M2 | Must | The user sees the name, target and unit of each module; switching loads other metadata and clears input and result | AT-12 | Planned, Weeks 7-8 |
| FR-13 | Show that a model is unavailable | Must | HTTP 503 MODEL_UNAVAILABLE blocks the form and is explained; no number is shown | AT-13 | Implemented for M2 |
| FR-14 | Show the measured model error | Must | The M2 result and PDF show the test MAE and the failure at SBP of 150 mmHg or more, only for the exact model version | AT-14 | In review |

## 3. Non-functional requirements

| ID | Requirement | Priority | Acceptance criterion | Test | Status |
| --- | --- | --- | --- | --- | --- |
| NFR-01 | Privacy: indicators are not stored | Must | Nothing in localStorage, sessionStorage, URL or logs; responses use Cache-Control: no-store | AT-15 | Implemented |
| NFR-02 | Integrity: every boundary is checked | Must | Client rejects malformed responses; server checks SHA-256, metadata and tensor shapes at start-up | AT-13, AT-04 | Implemented |
| NFR-03 | Accessibility of the main flow | Must | The flow is completed by keyboard; no critical axe-core violations in RU, KK, EN | AT-16 | Partly: keyboard yes, axe planned (Week 9) |
| NFR-04 | Responsive layout | Should | No horizontal overflow at 320, 390 and 1440 px in three languages | AT-17 | Implemented |
| NFR-05 | Bounded waiting | Must | A request stops after 15 s by default; no automatic POST retry | AT-18 | Implemented |
| NFR-06 | Reproducible experiments | Must | A second member reproduces the M1 and M2 metrics within 0.01 from the README | AT-19 | Planned |
| NFR-07 | Honest meaning | Must | 4 of 5 participants say that the value is an estimate, not a measurement or diagnosis | AT-20 | Texts done, study planned (Week 9) |
| NFR-08 | Secure deployment | Should | HTTPS, exact CORS origins and no secrets in VITE_* variables | AT-23 | CORS done, deployment not planned yet |
| NFR-09 | Response time | Must | p95 of 500 ms or less for 30 warm requests on the documented machine | AT-21 | Planned |
| NFR-10 | Checked changes | Must | Every pull request passes CI and has an approving review by another member | AT-22 | Backend CI on main; frontend CI in review; reviews not consistent |

## 4. Check against ISO/IEC/IEEE 29148:2018

| Clause | What we took from it | Applicability |
| --- | --- | --- |
| 5.2.5 Characteristics of individual requirements | Each requirement has one main obligation and a criterion that a test or observation can check | Applied. FR-12 stays broad until the M1 contract is agreed |
| 5.2.6 Characteristics of a set of requirements | IDs kept from the October SRS; excluded functions are listed (FR-11); no two requirements conflict | Applied |
| 5.2.8 Requirements attributes | ID, priority, status, use case, component, acceptance test; owner is in the backlog | Applied; rationale is given by the PA1 evidence table |
| 9.6 SRS content | Purpose, scope, users, functions, interfaces, quality requirements, verification | Tailored: no database section, because no user data is stored |
| Stakeholder and system requirements documents | A separate StRS and SyRS | Not applied: one small web system; PA1 Sections 1-2 cover stakeholder needs |

Source: ISO/IEC/IEEE 29148:2018, *Systems and software engineering: Life cycle processes: Requirements engineering*, https://www.iso.org/standard/72089.html. The clause titles were checked against the published table of contents.

Tests are listed in [traceability.md](traceability.md), the ordered work in [backlog.md](backlog.md).
