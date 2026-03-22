Here is a clean, professional, and humanized version of your `README.md` without emojis:

---

# Power Theft Detection in Smart Grids

(Heuristic Demo with ML-Ready Architecture)

## Project Overview

This project is a practical engineering demonstration of how power theft detection can be approached in modern smart grid systems.

The system is designed as a prototype that simulates monitoring workflows using heuristic-based risk scoring. It provides a realistic representation of how such a system would behave in production, without relying on real-time machine learning inference.

The current implementation focuses on clarity, modularity, and extensibility. While the dashboard and API operate in a simulated mode, the repository is structured in a way that allows seamless integration of machine learning models in the future.

---

## Scope

* Heuristic-based anomaly detection and risk scoring
* Simulated monitoring through dashboard and API
* Modular, ML-ready architecture
* Research and prototype-level implementation

The system is considered "ML-ready" because:

* Feature engineering modules are implemented under `src/`
* Training and experimentation are separated from runtime logic
* The architecture supports future integration of trained models without changing API structure

---

## Non-Goals

* Hardware or smart meter firmware integration
* Production-grade deployment guarantees
* Full-scale authentication, IAM, or authorization systems

---

## Objectives

* Demonstrate an intrusion detection workflow for smart meter consumption monitoring
* Handle practical data challenges such as missing values and imbalance
* Provide a clear upgrade path toward real machine learning inference
* Simulate monitoring using a request-driven (poll-based) approach
* Support research and understanding of energy security systems

---

## Key Features

* Poll-based simulated monitoring via dashboard and API
* Heuristic risk scoring (demo mode) for realistic outputs
* Optional dataset support (CSV input or simulated data)
* Web-based dashboard for visualization and monitoring
* Rule-based alert generation using defined thresholds
* Continuous Integration with linting and testing (Ruff and pytest)

---

## System Architecture

```
Smart Meter Data (simulated / CSV)
            │
            ▼
Anomaly Monitoring / Risk Scoring
  - Heuristic scoring (demo)
  - Risk classification
  - Alert generation
            │
            ▼
Web Dashboard & Monitoring
  - Metrics visualization
  - Alert tracking
  - Reports
```

---

## Intrusion Detection System (Concept)

The term "IDS" in this project refers to detecting abnormal electricity consumption patterns. It is not a traditional network intrusion detection system.

### Detection Workflow

1. Data collection from smart meters (simulated or dataset)
2. Preprocessing and feature extraction
3. Risk scoring using heuristic logic
4. Classification into risk levels
5. Alert generation for suspicious activity
6. Logging of all detections

---

## Risk Levels

* HIGH: Risk score ≥ 0.80
* MEDIUM: Risk score ≥ 0.50
* LOW: Risk score ≥ 0.30
* NORMAL: Risk score < 0.30

Note: These scores are heuristic and not probabilistic.

---

## Web Dashboard Features

* Simulated real-time monitoring using polling
* Detection statistics and summaries
* Alert management system
* Risk distribution visualization
* Simulation mode for testing
* Export functionality for logs and alerts

---

## API Overview

All endpoints are available under `/api/*`.

If `API_KEY` is configured:

* Include header:
  `X-API-KEY: <your_key>`

### Endpoints

#### GET /api/available-years

```json
{ "years": [2015, 2016, 2017] }
```

#### GET /api/year-detections/<year>

Returns detection results with heuristic risk scores.

Example:

```json
[
  {
    "meter_id": "MTR-2024-00001",
    "risk_score": 0.83,
    "risk_level": "HIGH",
    "avg_consumption": 12.3,
    "expected_consumption": 22.0,
    "status": "Flagged",
    "detection_date": "2024-05-12",
    "year": 2024
  }
]
```

Invalid or missing values are handled conservatively to simulate real-world noisy data.

---

## API Security

If `API_KEY` is set:

* All API routes require the key
* Unauthorized access returns 401

If not set:

* API is accessible after login
* Authentication is session-based and intended for demonstration only

---

## Project Structure

```
power-theft-detection-system/
├── src/
│   ├── data_preprocessing.py
│   ├── models.py
│   ├── intrusion_detection.py
│   ├── risk_scoring.py
│   └── visualization.py
├── templates/
│   ├── index_with_timeline.html
│   └── login.html
├── data/
│   ├── raw/
│   └── sample_data.csv
├── results/
│   ├── MODEL_PERFORMANCE_SUMMARY.md
│   └── training_results.json
├── tests/
│   ├── test_api.py
│   └── test_risk_scoring.py
├── app.py
├── .github/workflows/ci.yml
├── Dockerfile
├── requirements.txt
├── requirements-ml.txt
└── README.md
```

---

## Experimental Modules

The `src/` directory contains modules for:

* Feature engineering
* Model experimentation
* Visualization

These are not currently connected to the running application but are included to support future development.

---

## Dependencies

* `requirements.txt`: Required to run the demo application
* `requirements-ml.txt`: Optional dependencies for machine learning and analysis

---

## Configuration

Configuration is handled using environment variables. Refer to the setup section when running the project.

---

## Results and Visualization

The current implementation focuses on demonstrating system workflow through the dashboard.

Additional results and analysis can be found in the `results/` directory and supporting modules.

---

## Deployment

### Using Docker

```bash
docker build -t power-theft .
docker run -p 5000:5000 power-theft
```

### Using Gunicorn

```bash
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

Example Procfile:

```
web: gunicorn -w 4 -b 0.0.0.0:$PORT app:app
```

---

## Sample Dataset

A sample dataset is provided at:

```
data/sample_data.csv
```

To use your own dataset:

* Place it in `data/raw/`
* Set the `DATASET_PATH` environment variable

Suggested columns:

* meter_id
* timestamp
* consumption

---

## Limitations

* No labeled theft dataset included
* Heuristic scoring is not a calibrated probability
* Dashboard metrics are illustrative

---

## Testing

```bash
pytest -q
```

---

## Continuous Integration

GitHub Actions runs on every push:

* Code linting using Ruff
* Automated testing using pytest

---

## Research References

This project design is inspired by the following research works:

1. Smart grids based on deep learning (Noor Mahmoud Ibrahim et al., 2021)
2. Electricity Theft Detection using CNN-LSTM (Md. Nazmul Hasan et al., 2019)
3. Ensemble Deep CNN for Electricity Theft Detection (Hossein Mohammadi Rouzbahani et al., 2021)
4. Intelligent Framework for Electricity Theft Detection (Yogesh Kulkarni et al., 2021)
