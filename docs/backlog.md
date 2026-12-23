# Prioritised product backlog

Owner: Sanat Bogenbayev. Order is the priority: 1 is the most important. The Must items that block other work come first. Jira stays the source of truth for status: [board](https://medpredict.atlassian.net/jira/software/projects/MED/boards/2). Hours are in [project-plan.md](project-plan.md).

| # | Item | Requirements | Jira | Owner | When | Depends on item |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Publish the M2 bundle and 20+ reference vectors | FR-10, NFR-06 | [MED-29](https://medpredict.atlassian.net/browse/MED-29), [MED-42](https://medpredict.atlassian.net/browse/MED-42) | Ali | W4 | none |
| 2 | Run M2 end to end with the published bundle | FR-10 | [MED-43](https://medpredict.atlassian.net/browse/MED-43) | Oralkhan | W4-5 | 1 |
| 3 | Show MAE and limitations with the result | FR-14 | [MED-36](https://medpredict.atlassian.net/browse/MED-36) | Sanat | W4-5 | none |
| 4 | CI and review on every pull request | NFR-10 | [MED-40](https://medpredict.atlassian.net/browse/MED-40) | Oralkhan, Sanat | W4 | none |
| 5 | Final M2 experiment on a new test lock | NFR-06 | [MED-42](https://medpredict.atlassian.net/browse/MED-42) | Ali | W5-6 | 1 |
| 6 | M1 data card, baselines and MLP | FR-12 | [MED-28](https://medpredict.atlassian.net/browse/MED-28), [MED-30](https://medpredict.atlassian.net/browse/MED-30), [MED-31](https://medpredict.atlassian.net/browse/MED-31), [MED-32](https://medpredict.atlassian.net/browse/MED-32) | Ali | W5-6 | none |
| 7 | Reproduce M1 and M2 from the README | NFR-06 | [MED-50](https://medpredict.atlassian.net/browse/MED-50) | Oralkhan | W5-6 | 5, 6 |
| 8 | Export M1 and serve it from the API | FR-12 | [MED-33](https://medpredict.atlassian.net/browse/MED-33), [MED-34](https://medpredict.atlassian.net/browse/MED-34) | Ali, Oralkhan | W7-8 | 6 |
| 9 | Parity and API tests for both modules | FR-10, FR-03 | [MED-35](https://medpredict.atlassian.net/browse/MED-35), [MED-37](https://medpredict.atlassian.net/browse/MED-37) | Oralkhan | W7-8 | 8 |
| 10 | Module selection M1/M2 | FR-12, FR-13 | [MED-44](https://medpredict.atlassian.net/browse/MED-44) | Sanat | W7-8 | 8 |
| 11 | Result and model pages for both modules | FR-07, FR-14 | [MED-36](https://medpredict.atlassian.net/browse/MED-36), [MED-25](https://medpredict.atlassian.net/browse/MED-25) | Sanat | W7-8 | 10 |
| 12 | Accessibility check with axe | NFR-03 | [MED-38](https://medpredict.atlassian.net/browse/MED-38) | Sanat | W9 | 10 |
| 13 | Latency measurement | NFR-09 | [MED-39](https://medpredict.atlassian.net/browse/MED-39) | Oralkhan | W9 | 8 |
| 14 | Usability study with 5 participants | NFR-07 | [MED-49](https://medpredict.atlassian.net/browse/MED-49) | Sanat, Ali | W9 | 11 |
| 15 | Documentation, final report and demo | all | [MED-51](https://medpredict.atlassian.net/browse/MED-51), [MED-52](https://medpredict.atlassian.net/browse/MED-52), [MED-53](https://medpredict.atlassian.net/browse/MED-53) | all | W9-10 | 12-14 |

Not planned in this course: MED-46, MED-47, MED-48 (M3 model and UI), accounts and history (FR-11). MED-55 (AI assistant) only after Week 8.
