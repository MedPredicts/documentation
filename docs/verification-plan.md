# Verification and evaluation plan

Owner: Ali Baimen. Version 1.0, draft for team review. Model quality is defined in [evaluation-protocol.md](evaluation-protocol.md). Requirement and test IDs (FR, NFR, AT) come from the SRS and the traceability table.

## 1. What is checked

Three questions are kept apart, because a pass in one proves nothing about the others:

1. Is the software correct? Sections 2 and 3.
2. How large is the model error? Evaluation protocol.
3. Do people understand the result? Usability study, Section 2.

## 2. Test levels

| Level | What is checked | Tool | Pass criterion | Owner | When |
| --- | --- | --- | --- | --- | --- |
| Unit, ML | Reading of NHANES files, cohort rules, scaling, metrics, test lock | pytest | All pass | Ali | Every pull request |
| Unit, backend | Validation, metadata, error mapping | JUnit | All pass | Oralkhan | Every pull request |
| Unit, frontend | Form rules, response checks, translations, PDF | Vitest | All pass | Sanat | Every pull request |
| API (AT-03, AT-13) | Missing, wrong, unknown and out-of-range input; missing model | MockMvc | HTTP 400 with the field name; 503 without a number | Oralkhan | Every pull request |
| Parity (AT-10) | Python against ONNX against Java, 20 or more cases | pytest, JUnit | Difference of 0.01 mmHg or less for every case | Ali, Oralkhan | Every new bundle |
| End to end (AT-02 to AT-08) | Form, API, trained model, result, PDF | Playwright | Core scenario passes with `demo: false` | Sanat, Oralkhan | Before MTR and each release |
| Reproduction (AT-19) | M1 and M2 metrics on a second computer | `medpredict evaluate --reproduce` | Weighted MAE within 0.01 | Oralkhan | Weeks 5-6 |
| Latency (AT-21) | 30 warm requests on a documented machine | Script | p95 of 500 ms or less, failures counted | Oralkhan | First run Week 5, final Week 9 |
| Accessibility (AT-16) | Keyboard flow; axe in RU, KK and EN | Playwright, axe-core | No critical violations | Sanat | Week 9 |
| Usability (AT-20) | 5 participants explain the result in their own words | Moderated tasks | 4 of 5 say it is an estimate, not a measurement or diagnosis | Sanat, Ali | Week 9 |

## 3. Rules

- Test inputs are invented. No participant rows appear in tests, logs or screenshots.
- A failed test is fixed or listed as a known defect. It is not deleted or weakened to pass.
- Results are recorded with date, commit, machine and command.
- The demo value 134.2 is never used as evidence of model quality.

## 4. National requirements

**Status: proposed by Ali, not yet agreed with the supervisor.** This is a student reading, not legal advice. Record the supervisor's decision and its date here.

| Requirement | Why it may apply | What the project does | To agree |
| --- | --- | --- | --- |
| Law of the RK No. 94-V of 21 May 2013 on personal data and its protection [1], amended in 2026 [2] | Health values become personal data when they can be linked to a person | No name, account or stored input; no values in logs; `Cache-Control: no-store`; public NHANES data; interview and study notes without contact details | Is written consent needed for the usability study and for the published interviews with names? |
| Law of the RK No. 230-VIII of 17 November 2025 on artificial intelligence, in force since 18 January 2026 [3] | The product gives a user the output of a trained model | The result is labelled as a model estimate, with version, error and limits | Which duties apply to a student prototype? |
| Health Code of the RK No. 360-VI, Article 258, and Order No. ҚР ДСМ-281/2020 on medical device classes [4] | The order treats stand-alone software as an active medical device when it is a medical device | The stated purpose is education and research; no diagnosis, treatment or risk category is given | Does the stated purpose keep the prototype outside medical devices? |
| NCHS Data User Agreement [5] | Condition of using NHANES, not a national law | Statistical use only; no attempt to identify or link participants; no row-level data in Git | none |

If the purpose changes to use with patients, this section must be reviewed before any release.

## Sources

[1] Law No. 94-V, https://adilet.zan.kz/rus/docs/Z1300000094
[2] Overview of the 2026 amendments, https://www.morganlewis.com/ru/pubs/2026/07/republic-of-kazakhstan-data-protection-law-amendments-in-2026
[3] Law No. 230-VIII, https://prg.kz/Document?doc_id=34207749
[4] Order No. ҚР ДСМ-281/2020, https://adilet.zan.kz/rus/docs/V2000021808
[5] NCHS Data User Agreement, https://www.cdc.gov/nchs/policy/data-user-agreement.html
