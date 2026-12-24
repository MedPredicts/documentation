# Risk register

Owner: Ali Baimen. Version 1.0. **Probability, impact and cost are proposals for team review.** IDs R03 to R14 continue document 10; R18 and later are new. Reviewed at the end of every sprint.

Probability: L = 10%, M = 30%, H = 60%. Impact: L = no milestone moves, M = one task moves, H = a milestone or a research conclusion is affected. Cost = hours of extra work if the risk happens. Exposure = probability x cost.

## Project risks

| ID | Risk | P | I | Cost, h | Exposure, h | Owner | Response | Warning sign |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R18 | M2 bundle is published late; the end-to-end test, one-command start and reproduction wait for it | H | H | 16 | 9.6 | Ali | Mitigate: publish the v3 bundle after training, before the final test; parity work can start at once | Bundle not in ml-ai by the end of Week 4 |
| R03 | Three modules do not fit into 105 hours per student | M | H | 24 | 7.2 | Sanat | Avoid: M3 ends with a go/no-go report; M1 before extra PDF work | S2 velocity below 80% of plan |
| R21 | The v2 code and model exist only on a team computer and cannot be reproduced | M | H | 12 | 3.6 | Ali | Avoid: publish the new pipeline; keep v2 as a historical result | A clean clone cannot run the README |
| R14 | The model underestimates high SBP; in v2 all 42 test cases of 150 mmHg or more | H | H | 6 | 3.6 | Ali | Accept and disclose: report the group error; show the limit with every result | Negative bias in the group of 150 or more |
| R08 | A user takes the estimate for a measurement or diagnosis | M | H | 10 | 3.0 | Sanat | Mitigate: labels, limits, usability study with a stop criterion | Fewer than 4 of 5 participants explain it correctly |
| R22 | A member is absent or cannot explain a part at a defence | M | H | 8 | 2.4 | Sanat | Mitigate: peer review and practice questions before each defence | A practice question stays unanswered |
| R04 | Data leakage makes the error look too small | L | H | 20 | 2.0 | Ali | Avoid: scaling inside folds, separate test cycle, lock and tests | Test error much lower than cross-validation |
| R09 | Personal or row-level data appears in Git or logs | L | H | 12 | 1.2 | Oralkhan | Avoid: ignore rules, invented test data, no request logging | Data file or real value in a pull request |
| R19 | The MLP does not beat Ridge | H | L | 2 | 1.2 | Ali | Accept: report it as the answer to the research question | Interval of the difference includes zero |
| R10 | Results are applied to Kazakhstan without evidence | M | H | 4 | 1.2 | Ali | Avoid: limit stated in the model card and the interface; no local claim | A slide or text claims local validity |
| R23 | Supervisor or law requires changes for personal data, AI or medical device rules | L | M | 10 | 1.0 | Ali | Mitigate: agree Section 4 of the verification plan early | No supervisor answer by the end of Week 5 |
| R06 | Python and Java give different numbers | L | H | 8 | 0.8 | Oralkhan | Mitigate: scaling inside ONNX, SHA-256, 24 golden cases | Difference above 0.01 mmHg |

Total exposure is **36.8 hours**, about 12% of the 315 planned hours. The plan has no reserve, so the team should choose Should items that can be dropped. The first candidates are the M1 PDF and extra documentation.

## Financial risks

| ID | Risk | P | I | Cost, tenge | Exposure, tenge | Owner | Response |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F01 | Paid hosting is needed for the defence | L | M | 15,000 | 1,500 | Oralkhan | Avoid: run locally; one command starts the system |
| F02 | AI tool subscription is extended or goes over the limit | M | L | 10,000 | 3,000 | Sanat | Accept: monthly limit; the project must build and run without it |
| F03 | A laptop fails before a defence | L | H | 60,000 | 6,000 | All, own laptop | Mitigate: push daily; rehearse the demo on a second computer |
| F04 | A fine for unlabelled AI output if the prototype is opened to the public | L | M | 64,875 | 6,488 | Ali | Avoid: label the estimate; no public launch before the rules are agreed |

Total exposure is about **17,000 tenge**. F01 to F03 are rough team estimates: replace them with real prices. F04 is 15 MRP, the first fine for an individual reported by [Tengrinews](https://tengrinews.kz/kazakhstan_news/krupnyie-shtrafyi-poyavyatsya-kazahstane-otsutstvie-ii-589939/); whether it applies to a student prototype is an open question for the supervisor.

## Changes

| Date | Risk | Change | Reason |
| --- | --- | --- | --- |
| 2026-12-24 | all | Version 1.0 | PA2 |
| 2026-12-24 | R18 | Probability falls from H to L | The v3 bundle is in ml-ai pull request 1; the Java parity test remains |
| 2026-12-24 | R18 | Closed for M2 | Java parity passed on 24 of 24 cases with the published bundle; the end-to-end scenario passed |
| 2026-12-24 | R19 | Occurred, accepted | M2 test: MLP minus Ridge -0.011 mmHg, interval includes zero |
| 2026-12-24 | R14 | Occurred, disclosed | All 189 test cases of 150 mmHg or more are underestimated, by 31.8 mmHg on average |

The tables above keep the PA2 baseline values.
