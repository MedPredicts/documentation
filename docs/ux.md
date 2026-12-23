# UX: key scenarios

Owner: Sanat Bogenbayev. Source design: [Figma](https://www.figma.com/design/zOkk0fppNrBrjWDblCDwyF/Untitled?node-id=0-1).

| Scenario | Steps | Requirement | Mockup or screen |
| --- | --- | --- | --- |
| Get an M2 estimate | Open the form, enter five indicators, send, read value, unit, version, error and warning | FR-02, 04, 07, 14 | [form](../ux/screenshots/02-prediction-empty.png), [M2 v3 result](../ux/screenshots/11-m2-v3-result.png) |
| Correct an input error | Send an empty or wrong field, focus moves to it, correct it, send again | FR-03, FR-06 | [validation](../ux/screenshots/03-validation.png) |
| Use the demo mode | Fill in the example, send, see the fixed value with the demo label | FR-01 | [demo result](../ux/screenshots/04-fixed-demo-result.png) |
| Export to PDF | Open a result, download the PDF, no new request is sent | FR-08 | [result panel](../ux/screenshots/08-mobile-result-panel.png) |
| Choose M1 or M2 (planned) | Pick a module, its form loads, the old input and result are cleared | FR-12, FR-13 | [mockup](../ux/mockups/module-selection.png) |

The M2 v3 result is from 24 December 2026 with the trained model and an invented input. The other screenshots are from October and show the demo mode. The module selection mockup is editable in [module-selection.html](../ux/mockups/module-selection.html); its numbers are placeholders.
