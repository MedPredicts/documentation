# MedPredict — Project Charter (Capstone Project 2026)

| Item | Value |
| --- | --- |
| Title | MedPredict — Development of an Intelligent System for Predicting Medical Indicators Based on Neural Networks |
| Programme | 6B06102 Software Engineering, Astana IT University, group SE-2409 |
| Team | Sanat Bogenbayev · Ali Baimen · Oralkhan Seilkhan |
| Project type | Team, research-oriented |
| Version | 1.0 for PA1 (Week 2) |
| Full report | [PA1_MedPredict_Report.docx](PA1_MedPredict_Report.docx) |

## 1. Problem

Medical-indicator models are evaluated in notebooks, but the number a user sees is produced by a different program. Units, feature order, preprocessing, target meaning and model version can change silently on the way, and a neural network is not automatically better than simple baselines on tabular data. There is no simple, transparent and reproducible tool in which students and researchers can compare a neural network with honest baselines on a defined medical indicator **and** use the resulting model through a web interface that keeps units, meaning, version and limitations intact.

MedPredict is an educational research prototype. It does **not** diagnose, recommend treatment or replace a measurement.

## 2. Stakeholders

| Stakeholder | Role | Main interest |
| --- | --- | --- |
| Medical students, trainee nurses | Primary users; interview and usability participants | Clear units, warnings and explanations |
| Researchers / data-science students | Primary users | Reproducible protocol, baselines, honest metrics |
| Instructor and committee | Assess PA1–PA5 and defence | Repository evidence, measurable results |
| Team | Builds and evaluates | Bounded scope, verifiable contribution |

Patients and clinicians making treatment decisions are **not** target users.

## 3. Aim and objectives

**Aim:** design, implement and evaluate a reproducible web system that compares neural networks with baselines for two numerical medical indicators and delivers the selected models without changing their units, meaning or limitations.

| ID | Objective | Owner | Week |
| --- | --- | --- | --- |
| O1 | Publish ML pipeline; second member reproduces M1/M2 test metrics within ±0.01 from the README | Ali | W5 |
| O2 | Report MAE/RMSE/R² of mean, Ridge, gradient boosting, MLP on frozen test with 95% bootstrap interval of MAE(MLP) − MAE(Ridge) | Ali | W6 |
| O3 | Serve M1 and M2 via Spring Boot + ONNX Runtime Java; Python–Java difference ≤ 0.01 on ≥ 20 vectors per model | Oralkhan | W7 |
| O4 | Web UI: module selection, metadata-driven form, validation, result with unit/version/limits, PDF, RU/KK/EN | Sanat | W8 |
| O5 | CI on every PR; every merged PR approved by another member | Oralkhan, Sanat | W4–W10 |
| O6 | 5-participant study: ≥ 4/5 state the result is an estimate, not a measurement or diagnosis | Sanat, Ali | W9 |

## 4. Scope

**MVP (MedPredict v1.0):** the user selects M1 or M2, enters indicators with units, gets a model estimate from the Java backend labelled with unit, meaning, model version and limitations, and can export a PDF. The experiment is reproducible from the published `ml-ai` repository.

| Priority | Item |
| --- | --- |
| Must | Published reproducible ML code, data cards, model cards (M1, M2) |
| Must | M2 current-SBP estimate and M1 diabetes progression served via ONNX Runtime Java with checksum/metadata validation |
| Must | Module selection, metadata-driven form, client + server validation, contextual result |
| Must | Explicit demo mode, no real→demo fallback; CI and reviewed merges |
| Should | PDF export, RU/KK/EN, accessibility, model information page |
| Could | Documentation-only AI assistant (no medical advice), only after Week 8 |
| Won't | M3 training (go/no-go decision only); diagnosis/treatment; clinical or external validation; accounts, history, database of indicators; mobile app; device integration; real patient data |

## 5. Research question, baseline, metrics

- **RQ1:** On a frozen participant-level test set, does a compact MLP reduce MAE (M2 survey-weighted, mmHg; M1 target scale) compared with Ridge and histogram gradient boosting?
- **RQ2:** Does ONNX inference in Java reproduce Python predictions within 0.01 target units?
- **Baselines:** training mean, Ridge, histogram gradient boosting.
- **Metrics:** MAE (primary), RMSE, R², signed error by SBP range, subgroup errors, 1,000-replicate paired bootstrap 95% interval; Python–Java max absolute difference.

## 6. Success criteria (verified in Week 10)

| ID | Criterion |
| --- | --- |
| SC1 | M1/M2 reproduced by a second member from README; metrics match within ±0.01 |
| SC2 | Full baseline-vs-MLP report with bootstrap interval, subgroup errors and explicit answer to RQ1 |
| SC3 | Python–Java max difference ≤ 0.01 on ≥ 20 reference vectors per model, checked in CI |
| SC4 | 100% of PRs merged after Week 3 pass CI and have ≥ 1 approval by another member |
| SC5 | All invalid-input cases → HTTP 400 with field code; 0 demo fallbacks |
| SC6 | p95 end-to-end latency ≤ 500 ms for 30 warm requests (budget to confirm with supervisor) |
| SC7 | Usability study, 5 participants: ≥ 4/5 complete the M2 task unaided and ≥ 4/5 identify the value as an estimate |
| SC8 | No critical axe-core violations in RU/KK/EN; full flow by keyboard only |

## 7. Prior-work snapshot (start of capstone)

| Component | State |
| --- | --- |
| M2 current SBP | Trained locally on NHANES 2017–March 2020 (3,318 participants; 2,324/497/497). MLP weighted test MAE 11.225 mmHg vs Ridge 11.268; all 42 cases ≥ 150 mmHg underestimated. ONNX + Java provider local, not yet published |
| M1 diabetes progression | Offline benchmark done locally; Ridge (alpha = 10) selected, final MAE 39.466; not integrated |
| M3 glucose forecasting | CGMacros audit: NO_GO for causal forecasting; no model |
| Frontend | Published: form, validation, cancellation, RU/KK/EN, PDF, demo; 96 unit tests |
| Backend | Published: REST contract, validation, demo profile |
| Docs | Documents 01–11, draw.io diagrams, Figma, Jira, supervisor feedback |

## 8. Individual responsibilities

| Member | Responsibility | Evidence expected |
| --- | --- | --- |
| Sanat Bogenbayev | Frontend (React/TypeScript), UI/UX, localisation, PDF, accessibility, usability study, documentation lead | Frontend PRs, Figma, Playwright/axe reports, study notes |
| Ali Baimen | Datasets, baselines and MLP, evaluation protocol, literature, interviews, model cards | ml-ai commits, experiment reports, interview transcripts |
| Oralkhan Seilkhan | Spring Boot API, validation, ONNX serving, parity and latency tests, CI | Backend PRs, CI workflows, parity and latency reports |

## 9. Evidence of relevance (summary)

Three interviews on 21 Oct 2026 (two medical students, one trainee nurse) — see [02_Интервью.md](../02_Интервью.md); supervisor feedback on 24 Oct 2026 — see [11_Журнал_отзывов_руководителя.md](../11_Журнал_отзывов_руководителя.md); NHANES data analysis. Two more discussions with practising clinicians are planned for Weeks 2–3. Details and the verified-vs-assumption table are in Section 2 of the PA1 report.
