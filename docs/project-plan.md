# Project plan, Weeks 4-10

Compiled by Sanat Bogenbayev. **Draft until each owner confirms their own hours.** Sanat's hours are Sanat's proposal; the hours for Ali and Oralkhan are placeholders proposed for discussion.

Capacity: the course gives 150 hours per student. Seven of ten weeks remain, so 105 hours per student and 315 hours in total are planned. There is no hidden reserve; if a task grows, Should items (PDF for M1, extra documentation) move first.

## Sprints and milestones

| Sprint | Weeks | Milestone | Sanat, h | Ali, h | Oralkhan, h | Total, h |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | Week 4 | PA2: plan fixed, provider and CI published | 17 | 30 | 24 | 71 |
| S2 | Weeks 5-6 | MTR: M2 works end to end; M1 experiment done | 18 | 40 | 30 | 88 |
| S3 | Weeks 7-8 | M1 and M2 selectable in one application | 30 | 8 | 26 | 64 |
| S4 | Weeks 9-10 | Study, accessibility and latency measured; v1.0 and defence | 40 | 27 | 25 | 92 |
| Total |  |  | 105 | 105 | 105 | 315 |

## Tasks and effort

| Sprint | Task | Jira | Owner | Hours | Depends on |
| --- | --- | --- | --- | --- | --- |
| S1 | SRS, traceability, backlog, UX, PA2 package | new | Sanat | 13 | none |
| S1 | Frontend CI and reviews | [MED-40](https://medpredict.atlassian.net/browse/MED-40) | Sanat | 4 | none |
| S1 | Evaluation protocol, test plan, risk register | new | Ali | 10 | none |
| S1 | Publish ML code and M2 bundle | [MED-29](https://medpredict.atlassian.net/browse/MED-29) | Ali | 12 | none |
| S1 | M1 and M2 data cards | [MED-28](https://medpredict.atlassian.net/browse/MED-28), [MED-41](https://medpredict.atlassian.net/browse/MED-41) | Ali | 8 | none |
| S1 | Architecture description, diagrams, ADRs | new | Oralkhan | 12 | none |
| S1 | ONNX provider published | [MED-43](https://medpredict.atlassian.net/browse/MED-43) | Oralkhan | 8 | none |
| S1 | Backend CI | [MED-40](https://medpredict.atlassian.net/browse/MED-40) | Oralkhan | 4 | none |
| S2 | M2 result with error and limitations, end-to-end test | [MED-36](https://medpredict.atlassian.net/browse/MED-36) | Sanat | 10 | M2 bundle |
| S2 | Progress report and demo scenario | new | Sanat | 8 | Jira data |
| S2 | Final M2 experiment with bootstrap | [MED-42](https://medpredict.atlassian.net/browse/MED-42) | Ali | 16 | ML code, protocol |
| S2 | M2 model card, 20+ parity vectors | [MED-42](https://medpredict.atlassian.net/browse/MED-42) | Ali | 6 | final experiment |
| S2 | M1 baselines and MLP | [MED-30](https://medpredict.atlassian.net/browse/MED-30), [MED-31](https://medpredict.atlassian.net/browse/MED-31), [MED-32](https://medpredict.atlassian.net/browse/MED-32) | Ali | 18 | M1 data card |
| S2 | One-command start and first latency run | [MED-39](https://medpredict.atlassian.net/browse/MED-39) | Oralkhan | 12 | M2 bundle |
| S2 | API tests for every invalid input | [MED-37](https://medpredict.atlassian.net/browse/MED-37) | Oralkhan | 8 | ONNX provider |
| S2 | Reproduce M2 and M1 metrics | [MED-50](https://medpredict.atlassian.net/browse/MED-50) | Oralkhan | 10 | ML code |
| S3 | Module selection M1/M2 | [MED-44](https://medpredict.atlassian.net/browse/MED-44) | Sanat | 16 | M1 in API |
| S3 | Result, model page and PDF for both modules | [MED-36](https://medpredict.atlassian.net/browse/MED-36), [MED-25](https://medpredict.atlassian.net/browse/MED-25) | Sanat | 14 | module selection |
| S3 | M1 ONNX export | [MED-33](https://medpredict.atlassian.net/browse/MED-33) | Ali | 8 | M1 experiment |
| S3 | M1 in the API | [MED-34](https://medpredict.atlassian.net/browse/MED-34) | Oralkhan | 16 | M1 export |
| S3 | Parity test for both modules in CI | [MED-35](https://medpredict.atlassian.net/browse/MED-35) | Oralkhan | 10 | M1 in API |
| S4 | Accessibility check | [MED-38](https://medpredict.atlassian.net/browse/MED-38) | Sanat | 10 | module selection |
| S4 | Usability study: tasks, sessions, notes | [MED-49](https://medpredict.atlassian.net/browse/MED-49) | Sanat | 14 | both modules |
| S4 | Requirements and user guide update | [MED-52](https://medpredict.atlassian.net/browse/MED-52) | Sanat | 8 | feature freeze |
| S4 | Defence presentation and demo | [MED-53](https://medpredict.atlassian.net/browse/MED-53) | Sanat | 8 | release v1.0 |
| S4 | Usability study: analysis | [MED-49](https://medpredict.atlassian.net/browse/MED-49) | Ali | 6 | sessions |
| S4 | M3 go/no-go report | [MED-45](https://medpredict.atlassian.net/browse/MED-45) | Ali | 5 | none |
| S4 | Final experiment report | [MED-51](https://medpredict.atlassian.net/browse/MED-51) | Ali | 16 | M1 and M2 results |
| S4 | Latency measurement | [MED-39](https://medpredict.atlassian.net/browse/MED-39) | Oralkhan | 6 | both modules |
| S4 | Architecture and API docs update, consistency check | [MED-52](https://medpredict.atlassian.net/browse/MED-52), [MED-16](https://medpredict.atlassian.net/browse/MED-16) | Oralkhan | 8 | feature freeze |
| S4 | Release v1.0, clean-machine run, reviews | new | Oralkhan | 11 | all |

Tasks marked "new" must be created in Jira.

Critical chain: M2 bundle, end-to-end M2 (MTR), M1 experiment, M1 in the API, module selection, usability study, release.

## How progress is measured

The baseline is the hour estimate above, fixed before Sprint 2. After each sprint:

- PV is the planned hours up to today, EV is the planned hours of finished tasks, AC is the hours really spent.
- SV = EV - PV and CV = EV - AC. A negative value means late or over budget.
- Velocity is EV per sprint.

[plan-baseline.xlsx](plan-baseline.xlsx) calculates these values and the burndown chart from two columns: "Done, %" and "Actual hours".
