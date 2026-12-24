# Scallion

Scallion estimates your biological age from a blood panel you already have, shows which markers are driving it, and suggests one thing to do about it today.

Built by a four-person team in one weekend at HackRice 16, where it won Best Use of MathWorks and Best Use of Backboard.io.

**Live app:** [scallion.us](https://scallion.us) · **Write-up:** [Devpost](https://devpost.com/software/scallion)

> Every result is an estimate, not a diagnosis.

![PhenoAge waterfall: age, cohort offset and nine markers add up to the estimate](media/phenoage_waterfall.png)

## What it does

- **Labs:** redacts a lab PDF in the browser, extracts the values, and computes PhenoAge (Levine 2018) with a breakdown by marker.
- **Camera:** reads pulse and breathing from a 30-second webcam capture and estimates a fitness age.
- **Meals:** shows a typical glucose curve for a meal, with and without a 30-minute walk.
- **Circle:** measures social connection from message metadata. Message content is parsed on the device and discarded.
- **Coach:** a voice coach that can only say numbers the engine produced.

## How it fits together

| Directory | Job | Stack |
|---|---|---|
| `matlab/` | PhenoAge, population norms, meal simulation and surrogate model; exports JSON for the app | MATLAB, SimBiology |
| `web/` | The app | Expo, React Native, TypeScript |
| `social/` | WhatsApp and Gmail metadata parsers and connection metrics | TypeScript |
| `api/` | Lab extraction, storage, identity checks and coach tools | FastAPI, TimescaleDB |
| `presage-worker/` | Webcam pulse and breathing capture | Node |

The meal model is a sweep of 432 SimBiology simulations. A Gaussian-process surrogate fitted to it has a peak-glucose RMSE of 1.2 mg/dL (R² 0.9997) under 5-fold cross-validation. That measures agreement with the simulator, not with real patients.

![Surrogate predictions against the full simulation](media/surrogate_validation.png)

## More

- [Interfaces between the parts](docs/contracts.md)
- [How the team split the work](docs/team-kit.md)
