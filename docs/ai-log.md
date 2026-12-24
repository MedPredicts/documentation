# AI use log

Required by the Capstone Project rules: tool, purpose, parts of the work, and key prompts. Undisclosed AI use gives 0 for the assignment.

**AI tools used by the team: Claude Code and Claude (Anthropic).** No other AI tools were used.

| Period | Member | Tool | Purpose | Parts of the work | Human check |
| --- | --- | --- | --- | --- | --- |
| Oct 2026 (pre-defence) | Team | Claude Code | Drafting and editing project documentation; Russian Markdown conversion of Word documents; consistency checks between documents, Jira and repositories | Documents 01–11, `Jira_сверка_2026-10-22.md`, README files, project report of 24 Oct 2026 | Team reviewed content; interview answers, experiment numbers and supervisor feedback come from team records, not from AI |
| Oct 2026 (pre-defence) | Team | Claude Code | Coding assistance | Frontend, backend and ML code (exact commits to be listed by each member below) | Code reviewed in pull requests and covered by tests |
| 2026-12-18 | Sanat Bogenbayev | Claude Code | Structure PA1 against the rubric; condense team documents into the English PA1 report; map Jira tasks to the capstone plan; check that cited DOIs resolve | `pa1/PA1_MedPredict_Report.docx`, `pa1/project-charter.md`, `pa1/task-board.md`, this file, README PA1 section | Facts, numbers and sources taken from team documents and verified publications; team reviews every section |
| 2026-12-23 | Sanat Bogenbayev | Claude Code | Compare the PA2 and MTR criteria with the team plan and the repositories; draft Sanat's PA2 sections; use case diagram and module selection mockup; model error on the result page, tests and frontend CI; MTR demo script | `docs/srs.md`, `docs/traceability.md`, `docs/backlog.md`, `docs/project-plan.md`, `docs/plan-baseline.xlsx`, `docs/ux.md`, `diagrams/use-case.*`, `ux/mockups/`, `pa2/`, `mtr/`; frontend [pull request 5](https://github.com/MedPredicts/frontend/pull/5) | To be reviewed by Sanat; hours to be confirmed by each owner |
| 2026-12-24 | Sanat Bogenbayev | Claude Code | Update the interface texts to model v3; run the end-to-end and Java parity checks with the published bundle; record the results | Frontend pull request 5; `mtr/MTR_Progress_Report.docx`, `mtr/demo-script.md`, `docs/srs.md`, `docs/traceability.md` | To be reviewed by Sanat |
| 2026-12-24 | Ali Baimen | Claude (Anthropic) | Read the PA2 and MTR task list and the four repositories; draft Ali's PA2 sections, two diagrams and the risk register; write the ml-ai code, tests, data cards and model cards; run the M1 experiment and a rehearsal of M2 on invented data; guide Ali through the M2 run on his computer and fix a file reading error; write the results into the documents | `docs/evaluation-protocol.md`, `docs/verification-plan.md`, `docs/risk-register.md`, `diagrams/model-bundle-class.*`, `diagrams/ml-pipeline-activity.*`, Ali's parts of `pa2/PA2_MedPredict_Report.docx`; the ml-ai repository | To be reviewed by Ali. M2 was trained and tested by Ali on NHANES. Metrics come from running the code, not from generated text |
| 2026-12-22 to 2026-12-24 | Oralkhan Seilkhan | Claude Code | Help with the ONNX integration, backend CI, API tests and Docker files; draft Oralkhan's PA2 sections, four diagrams and two decision records; run the backend tests, the Java parity check and the wrong-checksum check with the published bundle | Backend pull requests 3-5 and branch `med-40-onePointInit`; `docs/architecture.md`, `docs/adr/`, `diagrams/context.*`, `component.*`, `deployment.*`, `sequence.*`, Oralkhan's parts of `pa2/PA2_MedPredict_Report.docx` | To be reviewed by Oralkhan. Test numbers come from running the code, not from generated text |
| 2026-12-24 | Sanat Bogenbayev | Claude Code | Assemble the final PA2 and MTR reports with Oralkhan's part; rerun the backend, parity and end-to-end tests; mark finished tasks from repository evidence and calculate SV, velocity and burndown; compare Jira tasks with the repositories, move six finished tasks of Sanat to Done and take the board screenshot | `pa2/PA2_MedPredict_Report.docx`, `mtr/MTR_Progress_Report.docx`, `mtr/assets/burndown.png`, `docs/plan-baseline.xlsx`, statuses in `docs/srs.md`, `docs/traceability.md`, `docs/risk-register.md` | To be reviewed by Sanat; finished tasks to be confirmed by each owner |

## Key prompts

| Date | Member | Prompt (short) |
| --- | --- | --- |
| 2026-12-18 | Sanat | "Prepare PA1 (Problem Definition and Related Work) for our diploma capstone from the assignment, our project report and the documentation repository, very clean." |
| 2026-12-18 | Sanat | "Black text on a white background, no coloured fills." · "Remove the supervisor, add the MedPredict logo." · "Push and set the pa1 tag." |
| 2026-12-18 | Sanat | "Are these Jira tasks enough? Our AI log — everything is Claude Code." |
| 2026-12-23 | Sanat | "Tomorrow is the capstone defence. Finish the second and third assignments. Check the criteria against our plan, then do my part." · "Do only my part." (translated from Russian) |
| 2026-12-24 | Ali | "Look at these requirements and tell me what I have to do." · "Provide me everything that I need to do, read this GitHub and give me code." |
| 2026-12-22 | Oralkhan | "Use SOLID principles in the project and remove all comments that you added." (translated from Russian) |
| 2026-12-24 | Oralkhan | "Ali finished his part. What is the next task?" · "The defence is today, but do everything very carefully." (translated from Russian) |
| 2026-12-24 | Sanat | "Oralkhan published their part on GitHub. Write the final report for the second assignment and the midterm." (translated from Russian) |
| _add_ | _member_ | _key prompts used for code and pre-defence documents_ |

## Rules we follow

- AI does not generate experimental results, interview answers, references or contribution records.
- Every reference is checked to exist (DOI or official URL) before it is cited.
- Each member must be able to explain any part of the work produced with AI help.
