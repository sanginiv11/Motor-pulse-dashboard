# MotorPulse

[**Open the live dashboard ↗**](https://ravishankarjha1.github.io/MotorPulse/#overview) · [Run locally](#run-locally) · [Gallery](#dashboard-gallery) · [Validation](#model-validation) · [Technical guide](docs/technical-guide.md)

MotorPulse simulates a conveyor drive and classifies its operating condition from eight sensor channels. Watch the 3D motor, compare the simulated fault with the model’s prediction, and track power consumption as the load changes.

[![MotorPulse dashboard showing the 3D conveyor drive, simulated sensor readings and fault probabilities](docs/motorpulse-dashboard.png)](https://motor-pulse-dashboard.onrender.com/)

*Captured from the deployed app on Render. The free service may take about a minute to wake up after inactivity.*

## Try a fault scenario

1. In **Overview**, watch the automatic sequence or switch to manual mode and select **Belt Slip**.
2. Compare motor RPM with belt speed. Increase the noise and watch how the probabilities change in **AI diagnosis**.
3. Open **Power & energy** to inspect energy use and estimated cost. Use **Export last 60s** to download recent readings as CSV.

The simulator covers healthy operation, belt misalignment, excessive load, mechanical imbalance, belt slip and bearing degradation.

## Dashboard gallery

These screenshots show the local simulator. Select any image to open it at full size.

| Healthy drive | Power and energy |
| --- | --- |
| [![Healthy motor and predicted class probabilities](docs/images/overview.jpg)](docs/images/overview.jpg) | [![Power readings, cost estimates and metering assumptions](docs/images/energy.jpg)](docs/images/energy.jpg) |
| **Fault index** | **Model validation** |
| [![Fault descriptions and scenario controls](docs/images/index.jpg)](docs/images/index.jpg) | [![Replay metrics and session confusion matrix](docs/images/model.jpg)](docs/images/model.jpg) |

## How it works

```mermaid
flowchart LR
    A["8 simulated channels · 1 kHz"] --> B["256 ms windows"]
    B --> C["143 features"]
    C --> D["Extra Trees + XGBoost"]
    D --> E["Fault probabilities"]
    A --> F["Electrical power"]
    F --> G["Energy and cost"]
```

The models vote with equal weight. The dashboard smooths their predictions, so the displayed diagnosis can lag a scenario change. Power calculations use the electrical samples directly.

[Explore the pipeline and API](docs/technical-guide.md)

## Model validation

Across **1,440 non-overlapping windows**, the classifier matched the simulated condition **95.6%** of the time. Agreement fell from 100% with no added noise to 82.5% at the highest noise setting.

| Simulator noise setting | Agreement |
| --- | ---: |
| 0.0 | 100% |
| 0.1 | 100% |
| 0.3 | 99.7% |
| 0.6 | 82.5% |

The test used [source data](data/combined_dataset.csv) available during training. It checks the reconstructed feature pipeline against the supplied models. Performance on independent physical motors is unknown. The severity control selects a point in the replay and has no calibrated physical units.

[Replay results and confusion matrix](reports/pipeline_validation.json) · [Validation script](tests/validate_pipeline.py) · [Source notice](SOURCE_NOTICE.txt)

## Run locally

Use Python 3.12 or 3.13 and a browser with WebGL for the 3D view. The repository includes the dataset and trained models.

```bash
git clone https://github.com/sanginiv11/Motor-pulse-dashboard.git
cd Motor-pulse-dashboard
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`. Open [localhost:5000](http://127.0.0.1:5000/) once the server starts.

### Tests

```bash
python -m unittest discover -s tests
npm test
```

The frontend checks require Node.js and the active Python environment. They exercise chart updates, controls and 3D geometry.

[Reproduce the replay test](docs/technical-guide.md#reproduce-the-replay-report) · [Deploy on Render](docs/technical-guide.md#render-deployment)

---

[Sangini Verma](https://github.com/sanginiv11) · [Ravi Jha](https://github.com/RaviShankarJha1) · Electronics & Telecommunication Engineering · Symbiosis Institute of Technology, Pune
