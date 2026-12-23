# PA1 — Task board (capstone plan ↔ Jira MED)

Live board: [Jira MED, board 2](https://medpredict.atlassian.net/jira/software/projects/MED/boards/2). Jira is the source of truth. Keys and owners below come from the Jira register of 24 Oct 2026 (see [Jira_сверка_2026-10-22.md](../Jira_сверка_2026-10-22.md) and the pre-defence report, Table 14). Tasks marked **NEW** must still be created in Jira.

## 1. Capstone tasks (Weeks 1–10)

| Week | Task | Jira | Owner | Linked |
| --- | --- | --- | --- | --- |
| W1–2 | PA1 report, charter, scope and MVP | **NEW** | Sanat (lead), all | PA1 |
| W2–3 | Two additional user discussions (practising clinician, lecturer) | **NEW** | Ali | Report §2, E6 |
| W3–4 | Publish ML code, pinned dependencies and configs in `ml-ai` | [MED-29](https://medpredict.atlassian.net/browse/MED-29) + **NEW** (publication) | Ali | O1, SC1 |
| W3–4 | M2 data card (NHANES) published | [MED-41](https://medpredict.atlassian.net/browse/MED-41) | Ali | O1 |
| W3–4 | Publish ONNX provider and M2 contract in `backend` | [MED-43](https://medpredict.atlassian.net/browse/MED-43) | Oralkhan | O3 |
| W3–4 | CI on GitHub Actions (frontend + backend) | [MED-40](https://medpredict.atlassian.net/browse/MED-40) | Oralkhan, Sanat | O5, SC4 |
| W5–6 | New frozen M2 test lock; final baselines vs MLP with bootstrap | [MED-42](https://medpredict.atlassian.net/browse/MED-42) | Ali | O2, SC2 |
| W5–6 | M1: data card, frozen split, baselines, MLP | [MED-28](https://medpredict.atlassian.net/browse/MED-28), [MED-30](https://medpredict.atlassian.net/browse/MED-30), [MED-31](https://medpredict.atlassian.net/browse/MED-31), [MED-32](https://medpredict.atlassian.net/browse/MED-32) | Ali | O2, SC2 |
| W5–6 | Reproduce M1/M2 from README on a clean machine | [MED-50](https://medpredict.atlassian.net/browse/MED-50) | Oralkhan | SC1 |
| W6–7 | M1 ONNX export and backend integration | [MED-33](https://medpredict.atlassian.net/browse/MED-33), [MED-34](https://medpredict.atlassian.net/browse/MED-34) | Ali, Oralkhan | O3 |
| W7 | Python–Java parity ≥ 20 vectors per model, in CI | [MED-35](https://medpredict.atlassian.net/browse/MED-35), [MED-37](https://medpredict.atlassian.net/browse/MED-37) | Oralkhan | SC3, SC5 |
| W7–8 | Module selection UI (M1/M2) | [MED-44](https://medpredict.atlassian.net/browse/MED-44) | Sanat | O4 |
| W7–8 | Result display, model information page, PDF, prototype alignment | [MED-36](https://medpredict.atlassian.net/browse/MED-36), [MED-25](https://medpredict.atlassian.net/browse/MED-25) | Sanat | O4 |
| W9 | Usability study (5 participants) | [MED-49](https://medpredict.atlassian.net/browse/MED-49) | Sanat, Ali | O6, SC7 |
| W9 | End-to-end check and accessibility (axe, keyboard) | [MED-38](https://medpredict.atlassian.net/browse/MED-38) | Sanat | SC8 |
| W9 | Latency measurement and budget | [MED-39](https://medpredict.atlassian.net/browse/MED-39) | Oralkhan | SC6 |
| W9 | M3 go/no-go report on longitudinal data | [MED-45](https://medpredict.atlassian.net/browse/MED-45) | Ali | Scope |
| W9–10 | Final experiment report | [MED-51](https://medpredict.atlassian.net/browse/MED-51) | Ali | SC2 |
| W9–10 | Update requirements, architecture and guide | [MED-52](https://medpredict.atlassian.net/browse/MED-52), [MED-16](https://medpredict.atlassian.net/browse/MED-16) | Sanat, Oralkhan | Docs |
| W10 | Defence presentation and demo scenario | [MED-53](https://medpredict.atlassian.net/browse/MED-53) | Sanat | Final |

## 2. Out of MVP scope (keep in Jira, do not plan for this course)

| Jira | Task | Decision |
| --- | --- | --- |
| [MED-46](https://medpredict.atlassian.net/browse/MED-46), [MED-47](https://medpredict.atlassian.net/browse/MED-47), [MED-48](https://medpredict.atlassian.net/browse/MED-48) | M3 model, sequence contract, M3 UI | Won't (only if MED-45 gives GO) |
| [MED-55](https://medpredict.atlassian.net/browse/MED-55) | AI assistant discussion | Could, after Week 8 |
| [MED-3](https://medpredict.atlassian.net/browse/MED-3) | Unassigned subtask 2.1 | Close or describe |

## 3. Missing in Jira (create)

1. **PA1 report and charter** — owner Sanat.
2. **Two additional user discussions** — owner Ali.
3. **Publish ML source code in `ml-ai`** — owner Ali (MED-29 covers only the local environment).
4. Assign owners to MED-54/MED-55 and set capstone due dates on all tasks above.
