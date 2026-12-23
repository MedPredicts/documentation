# MTR demo script (about 5 minutes)

Owner: Sanat Bogenbayev. One scenario: M2 from the form to the PDF through the real backend.

## Before the defence

1. Put `model.onnx` and `metadata.json` in one folder. Start the backend:
   `MEDPREDICT_MODEL_DIRECTORY=/path/to/m2-bundle sh mvnw spring-boot:run -Dspring-boot.run.profiles=onnx`
2. Check http://127.0.0.1:8080/api/v1/health/ready. It must say `READY` and `"demo":false`.
3. Start the frontend: `npm ci`, then `npm run dev`, and open http://127.0.0.1:5173.
4. Run one estimate and download one PDF as a rehearsal. Keep a screen recording as a backup, and say so if you show it.

## Demo

| Step | Show | Say | Speaker |
| --- | --- | --- | --- |
| 1 | `/health/ready` | The trained model is loaded. This is not the demo mode. | Oralkhan |
| 2 | Form | The fields, units and limits come from the server metadata. | Sanat |
| 3 | Send with an empty age field | The error is linked to the field and focus moves there. | Sanat |
| 4 | Age 52, male, BMI 27.4, cholesterol 5.6, glucose 5.9, send | The browser sends one request; Java runs the ONNX model. | Sanat, Oralkhan |
| 5 | Result | Value, unit, model version, MAE 11.2 mmHg. At SBP of 150 or more the model underestimated all 42 test cases. | Sanat, Ali |
| 6 | Switch to Kazakh, download the PDF | The PDF uses the received result and sends no new request. | Sanat |
| 7 | Stop the backend, reload the form | The form closes with an explanation. The demo value never replaces the model. | Oralkhan |
| 8 | GitHub Actions and test results | Tests run on every pull request. | Oralkhan, Sanat |

## Questions Sanat should be able to answer

AI tools are not allowed during the answers, so learn these from the code.

| Question | Short answer | Where to look |
| --- | --- | --- |
| Why is the form built from metadata? | The model owns its fields, units and limits. A new model needs no new form, and the units cannot drift apart. | `src/api/contract.ts`, `parseModelInfo` |
| How do you cancel a request? | `AbortController`. A late response is ignored, so an old number never appears after an edit. | `src/hooks/usePrediction.ts` |
| Why check the response again in the browser? | A wrong unit or a missing number must not look like a result. | `parsePrediction` |
| Why is there no fallback to the demo? | A fixed example could be mistaken for a model estimate. | `src/api/http.ts`, `MODEL_UNAVAILABLE` |
| Why is the MAE shown only for one version? | The error was measured for `MedPredict-SBP-mlp-v2`. Another version has another error. | `isKnownSbpResult` in `src/config/indicator.ts` |
| Is 11.2 mmHg an interval for my result? | No. It is the average error on 497 test participants. | `src/i18n/en.ts`, `sbpV2Quality` |
| How are three languages handled? | One dictionary per language with the same type, so a missing text is a compile error. The language also goes to the server. | `src/i18n` |
| How did you calculate SV and CV? | SV = EV - PV, CV = EV - AC, from the hour baseline. | `docs/plan-baseline.xlsx` |
