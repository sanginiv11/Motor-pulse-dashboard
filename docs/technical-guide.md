# MotorPulse technical guide

[Back to the dashboard overview](../README.md) · [Flask routes](../app.py) · [Feature definitions](../motor_ai/preprocessing.py)

## From samples to predictions

| Stage | Implementation |
| --- | --- |
| Signal replay | The [simulator](../motor/simulator.py) replays voltage, current, power factor, motor RPM, belt speed, temperature, load and vibration at 1,000 samples per second. |
| Feature extraction | Each 256-sample window produces [143 features](../motor_ai/preprocessing.py), including RMS, crest factor, dominant frequency and correlations between channels. |
| Fault classification | The [inference module](../motor_ai/inference.py) averages class probabilities from Extra Trees and XGBoost. |
| Energy tracking | The [power analyzer](../motor/power_analytics.py) computes electrical power and accumulates energy use and cost by operating condition. |
| Dashboard | [Flask](../app.py) serves the data to [JavaScript charts](../static/js/main.js) and a [Three.js conveyor model](../static/js/twin.js). |


At 1 kHz, each 256-sample input covers 256 ms. The extractor computes 16 statistics for each of eight channels and 15 additional features, for 143 inputs in total. The simulator label is used to check predictions. It is excluded from model inputs.

## Local API

Start the app from the [setup instructions](../README.md#run-locally). Use the local instance for experiments because controls affect everyone connected to the same worker.

| Request | Purpose |
| --- | --- |
| GET `/api/meta` | Read channel order, sample rate, classes and reports. |
| GET `/api/stream?cursor=0` | Fetch up to 100 rows. Pass the returned cursor on the next call. A true `gap` means rows were skipped. |
| GET `/api/summary` | Inspect the current prediction, energy ledger and session confusion matrix. |
| GET `/api/export` | Download up to 60 seconds of readings as CSV. |
| GET `/api/health` | Check simulation health and tick count. |
| POST `/api/control` | Set mode, fault, severity (0–1), noise (0–0.6) or pause state. |
| POST `/api/predict` | Submit a JSON object with a `window` array of 256 rows, each containing eight numbers in the order from `/api/meta`. |
| POST `/api/config` | Update [metering settings](../motor/power_analytics.py). |
| POST `/api/reset` | Clear session history, energy totals and prediction counts. |

For example, switch to belt slip and read the next batch of samples.

```bash
curl -H 'Content-Type: application/json' -d '{"mode":"manual","fault":"Belt Slip","severity":0.5,"noise":0.1}' http://127.0.0.1:5000/api/control
curl 'http://127.0.0.1:5000/api/stream?cursor=0'
```

## Reproduce the replay report

Run `python tests/validate_pipeline.py` from the repository root. This regenerates [pipeline_validation.json](../reports/pipeline_validation.json). Six conditions × three progression levels × four noise settings × 20 windows give 1,440 predictions. Each scenario settles for three simulated seconds before scoring.

The included joblib files are pretrained. This repository documents inference and replay evaluation. See the [source notice](../SOURCE_NOTICE.txt) for the reconstructed extractor.

## Render deployment

Use `pip install -r requirements.txt` as the build command. Start Gunicorn with one worker so all requests share the same in-memory simulation.

```bash
gunicorn --workers 1 --threads 4 --timeout 0 "app:create_app()"
```

[Health endpoint](https://motor-pulse-dashboard.onrender.com/api/health) · [Python dependencies](../requirements.txt)
