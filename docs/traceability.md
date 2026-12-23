# Traceability: requirement, use case, component, acceptance test

Owner: Sanat Bogenbayev. Use cases are in [use-case.png](../diagrams/use-case.png). Test names are shortened; the files are in `frontend/tests`, `frontend/src` and `backend/src/test`.

| Requirement | Use case | Component | Acceptance test | Evidence | Status |
| --- | --- | --- | --- | --- | --- |
| FR-01 | UC-A | HomePage, ResultPanel | AT-01 | demo.spec: complete demo journey; api.spec: server demo is labelled | Implemented |
| FR-02 | UC-B | api/contract.ts, Field | AT-02 | api.spec: only server-supplied ranges; metadata failure blocks form | Implemented |
| FR-03 | UC-B | validation.ts; backend prediction/validation | AT-03 | validation.test; demo.spec: empty required fields; OnnxInvalidInputApiTest | Implemented |
| FR-04 | UC-C | api/http.ts, usePrediction | AT-04 | api.spec: typed real adapter sends the exact payload | Implemented |
| FR-05 | UC-D | usePrediction | AT-05 | demo.spec: cancel and editing in flight; leaving an in-flight prediction | Implemented |
| FR-06 | UC-D | api/errors.ts, ResultPanel | AT-06 | api.spec: 6 failure cases; server field validation | Implemented |
| FR-07 | UC-C | ResultPanel | AT-07 | api.spec: trained current estimate | Implemented |
| FR-08 | UC-E | pdf/report.ts | AT-08 | report.test; api.spec: real PDF exports the existing response | Implemented |
| FR-09 | UC-A | i18n | AT-09 | i18n.test; api.spec: selected UI language | Implemented |
| FR-10 | UC-C | OnnxPredictionModel | AT-10 | backend-model.integration.spec; OnnxBundleIntegrationTest | Implemented for M2 |
| FR-11 | none (excluded) | AuthPage, AccountPage, HistoryPage | AT-11 | demo.spec: unavailable account actions | Implemented |
| FR-12 | UC-F | new: module catalogue | AT-12 | new Vitest and Playwright tests | Planned, Weeks 7-8 |
| FR-13 | UC-F | PredictionPage; UnavailablePredictionModel | AT-13 | api.spec: MODEL_UNAVAILABLE; OnnxUnavailableApiTest | Implemented for M2 |
| FR-14 | UC-C | ResultPanel, InformationPage | AT-14 | api.spec: v3 result shows its measured error; report.test | In review |
| NFR-01 | all | http.ts, NoStoreInterceptor | AT-15 | storage checks in api.spec and demo.spec | Implemented |
| NFR-02 | UC-C | contract.ts, OnnxModelLoader | AT-13, AT-04 | api.test; OnnxPredictionModelTest | Implemented |
| NFR-03 | all | Field, ResultPanel | AT-16 | demo.spec: keyboard navigation; new axe test | Partly: keyboard yes, axe planned (Week 9) |
| NFR-04 | all | styles.css | AT-17 | demo.spec: long translated headings | Implemented |
| NFR-05 | UC-D | environment.ts, http.ts | AT-18 | environment.test; api.spec: timeout failure | Implemented |
| NFR-06 | none | ml-ai | AT-19 | reproduction log | Planned |
| NFR-07 | UC-A, UC-C | i18n texts | AT-20 | usability study notes | Texts done, study planned (Week 9) |
| NFR-08 | none | CorsProperties | AT-23 | CorsPropertiesTest; configuration review | CORS done, deployment not planned yet |
| NFR-09 | UC-C | backend | AT-21 | latency script output | Planned |
| NFR-10 | none | GitHub Actions | AT-22 | PR history | Backend CI on main; frontend CI in review; reviews not consistent |

"Implemented" means that code and an automated test exist in a repository. "In review" means a branch that is not merged. AT-10 passed on 24 December 2026 with the published bundle `MedPredict-SBP-mlp-v3`: 4 of 4 browser scenarios, and 24 of 24 parity cases with a largest difference of 0.000011 mmHg. It is run by hand; CI does not have the bundle.
