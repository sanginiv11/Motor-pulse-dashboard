# MotorPulse

[**Open the live dashboard ↗**](https://motor-pulse-dashboard.onrender.com/) · [Run locally](#run-locally) · [Validation report](reports/pipeline_validation.json)

MotorPulse simulates a conveyor drive and classifies its operating condition from eight sensor channels. Watch the 3D motor, compare the simulated fault with the model’s prediction, and track power consumption as the load changes.

[![MotorPulse dashboard showing the 3D conveyor drive, simulated sensor readings and fault probabilities](docs/motorpulse-dashboard.png)](https://motor-pulse-dashboard.onrender.com/)

*Captured from the deployed app on Render. The free service may take about a minute to wake up after inactivity.*

## Try a fault scenario

1. In **Overview**, watch the automatic sequence or switch to manual mode and select **Belt Slip**.
2. Compare motor RPM with belt speed. Increase the noise and watch how the probabilities change in **AI diagnosis**.
3. Open **Power & energy** to inspect energy use and estimated cost. Use **Export last 60s** to download recent readings as CSV.

The simulator covers healthy operation, belt misalignment, excessive load, mechanical imbalance, belt slip and bearing degradation.

## How it works

| Stage | Implementation |
| --- | --- |
| Signal replay | The [simulator](motor/simulator.py) replays voltage, current, power factor, motor RPM, belt speed, temperature, load and vibration at 1,000 samples per second. |
| Feature extraction | Each 256-sample window produces [143 features](motor_ai/preprocessing.py), including RMS, crest factor, dominant frequency and correlations between channels. |
| Fault classification | The [inference module](motor_ai/inference.py) averages class probabilities from Extra Trees and XGBoost. |
| Energy tracking | The [power analyzer](motor/power_analytics.py) computes electrical power and accumulates energy use and cost by operating condition. |
| Dashboard | [Flask](app.py) serves the data to [JavaScript charts](static/js/main.js) and a [Three.js conveyor model](static/js/twin.js). |

## What the replay test showed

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

Use Python 3.12 or 3.13. The repository includes the dataset and trained models.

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

### Render deployment

Use `pip install -r requirements.txt` as the build command. Start Gunicorn with one worker so all requests share the same in-memory simulation.

```bash
gunicorn --workers 1 --threads 4 --timeout 0 "app:create_app()"
```

[Health endpoint](https://motor-pulse-dashboard.onrender.com/api/health) · [Python dependencies](requirements.txt)

---

[Sangini Verma](https://github.com/sanginiv11) · Electronics & Telecommunication Engineering · Symbiosis Institute of Technology, Pune
