# Architecture

Owner: Oralkhan Seilkhan. Version 1.1, 24 December 2026. Code: backend `29b2c9c`, frontend `421da24`, model `MedPredict-SBP-mlp-v3`. The old diagrams of 21 October are in `architecture/diagrams/`.

MedPredict has three parts: a React site, a Spring Boot API and a Python pipeline that trains the model. The API checks the input, runs the model in Java and returns an estimate.

Decisions: [ADR-001, ONNX in Java](adr/ADR-001.md) and [ADR-002, no stored data and SHA-256](adr/ADR-002.md).

## 1. Context

![System context](../diagrams/context.png)

[drawio](../diagrams/context.drawio)

**Purpose:** shows what is inside MedPredict and what is outside.

| Element | What it does |
| --- | --- |
| Student or researcher | Enters values and reads the estimate |
| Web application | Form, result, errors, PDF |
| REST API | Checks input, runs the model, checks SHA-256 at start |
| M2 bundle | Model file and its metadata |
| M1 module | Planned for Weeks 7-8, not in the API yet |
| ML pipeline, NHANES | Training on public data |

**Alternative:** one Python application for training and answers. Rejected, because changes in training could break the running site.

**Code:** repositories `frontend`, `backend`, `ml-ai`.

## 2. Components

![Components](../diagrams/component.png)

[drawio](../diagrams/component.drawio)

**Purpose:** shows which part does what and where the model can be changed.

| Element | What it does |
| --- | --- |
| `usePrediction` | Keeps the state of the form and the request |
| `validation.ts` | Checks input in the browser |
| `api/http.ts`, `api/contract.ts` | Send requests and check responses |
| `PredictionController` | Receives requests |
| `InputValidator` | Checks input again on the server |
| `PredictionServiceImpl` | Runs the steps and checks the result |
| `PredictionModel` | Interface for any model |
| `OnnxPredictionModel`, `OnnxModelLoader` | Run the model; load and check its files |
| `GlobalExceptionHandler` | Returns errors 400, 503 and 500 |

The service knows only the `PredictionModel` interface. We can change the model without changing the service.

**Alternative:** call ONNX from the controller. Rejected, because it is harder to test and replace.

**Code:** `frontend/src`, `backend/src/main/java/kz/medpredict/prediction`.

## 3. Deployment

![Deployment](../diagrams/deployment.png)

[drawio](../diagrams/deployment.drawio)

**Purpose:** shows programs, files, ports and protocols.

| Element | Port and protocol | What it does |
| --- | --- | --- |
| Browser | HTTP client | Runs the React application |
| Vite server | 5173, HTTP | Gives the site files, passes `/api` to the backend |
| Backend | 8080, HTTP and JSON | API and model |
| Model folder | files | Read once at start, path in `MEDPREDICT_MODEL_DIRECTORY` |

**Alternative:** paid hosting. Rejected for the demo: it costs money and needs HTTPS, which we do not have yet.

**Code:** `frontend/vite.config.ts`, `backend/src/main/resources/application.properties`.

## 4. Sequence

![Prediction request](../diagrams/sequence.png)

[drawio](../diagrams/sequence.drawio)

**Purpose:** shows the order of checks and the answers 200, 400 and 503.

| Case | Answer | What the user sees |
| --- | --- | --- |
| Model is missing or SHA-256 is wrong | 503 `MODEL_UNAVAILABLE` | A message, no number |
| A value is wrong | 400 `VALIDATION_ERROR` with the field name | An error at the field |
| Input is correct | 200 | Estimate, unit, version, limits |

The model is checked first, because the input limits are in its metadata. The service checks the input once more; this step is not in the diagram.

**Alternative:** check input only in the browser. Rejected, because anyone can call the API without our site.

**Code:** `PredictionController`, `PredictionCreateRequestValidator`, `PredictionServiceImpl`, `OnnxPredictionModel`. Tests: `OnnxInvalidInputApiTest`, `OnnxUnavailableApiTest`.

## 5. ISO/IEC/IEEE 42010:2022

This is our own check against clause 6, not a certification.

| Clause | Topic | Where | Used |
| --- | --- | --- | --- |
| 6.1 | Identification | Start of this document | Yes |
| 6.2, 6.4 | Stakeholders and concerns | Table below | Yes |
| 6.3, 6.5 | Perspectives and aspects | - | No, the system is small |
| 6.6 | Viewpoints | Context, component, deployment, sequence | Partly, no separate documents |
| 6.7, 6.8 | Views and their parts | Sections 1-4 | Yes |
| 6.9 | Links between views | Component names equal class and file names; ports and error codes equal the code | Yes, checked by hand |
| 6.10 | Decisions and reasons | ADR-001, ADR-002 | Yes |

| Who | Question | Where is the answer | Requirements |
| --- | --- | --- | --- |
| User | Is this a real model result? | Context, sequence | FR-06, FR-07, FR-14 |
| User | Are my values saved? | ADR-002 | NFR-01 |
| Developer | Where is each check? How to change the model? | Component | FR-03, FR-12, NFR-02 |
| ML owner | Does Java give the same number as Python? | ADR-001 | FR-10 |
| Supervisor, commission | How does it start and work? | Deployment, sequence | NFR-06, NFR-10 |

## 6. Not done yet

- M1 in the API and module selection.
- HTTPS and a server for public use.
- Parity test in CI.
- Response time measurement (Week 9).

Source: [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html). Clause numbers were checked in the public preview.
