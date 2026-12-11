# IntrusionGuard NIDS

IntrusionGuard is a Flask-based network intrusion detection demonstration. It
uses a saved Random Forest and Isolation Forest ensemble to inspect CICIDS2017
flow records, stores predictions in SQLite, and displays live and forensic
results through a web interface.

> [!IMPORTANT]
> This project performs CSV-based simulated-flow replay. It does not capture
> network packets, block traffic, or modify firewall rules.

## Features

- Flask and Flask-SocketIO web application
- Live Monitor with replayed flow updates
- Random Forest supervised attack probability
- Isolation Forest anomaly score
- SHAP explanations for detected attacks
- Forensic metrics, confusion matrix, ROC/PR curves, and feature importance
- SQLite persistence for predictions and application configuration
- Optional GeoLite2 and Leaflet map visualization
- Optional SMTP email alerts

## Project structure

```text
app.py                         Flask application and routes
generator.py                   CSV replay and Socket.IO traffic generator
feature_extraction.py          15-feature flow transformation
inference.py                   Model loading and prediction ensemble
utils.py                       Database and metrics helpers
train.py / train1.py           Model training scripts
pre_demo_check.py              Environment and demo validation
DEMO_GUIDE.md                 Detailed presentation and troubleshooting guide
data/                         CICIDS2017 subset used for replay
models/                       Saved scaler, detector, and explainer artifacts
templates/                    Flask HTML templates
static/                       CSS, JavaScript, fonts, and images
```

## Requirements

- Python 3.12
- scikit-learn version compatible with the saved model artifacts
- Flask and Flask-SocketIO
- pandas and NumPy
- joblib
- geoip2
- python-socketio
- SHAP 0.54.1, for explanations

The verified workspace environment uses Python 3.12.10 and scikit-learn 1.7.2.
The project does not currently include a dependency lockfile.

Install the required packages in the selected interpreter:

```powershell
py -3.12 -m pip install flask flask-socketio pandas numpy joblib scikit-learn geoip2 python-socketio shap==0.54.1
```

## Start the application

From the project directory, generate a private session secret and start Flask:

```powershell
$env:FLASK_SECRET = py -3.12 -c "import secrets; print(secrets.token_hex(32))"
py -3.12 app.py
```

Open <http://127.0.0.1:5000>. Create an account at `/register`, sign in at
`/login`, and open `/admin`.

Before replaying traffic, enable Main System Power and save the configuration
from the admin dashboard.

## Run simulated traffic

Keep Flask running, open a second PowerShell in the project directory, and run:

```powershell
py -3.12 generator.py --csv data\CICIDS2017_subset.csv --scenario mixed --speed 2 --limit 100 --benign-ratio 90
```

Useful scenarios include:

```powershell
# BENIGN flows only
py -3.12 generator.py --csv data\CICIDS2017_subset.csv --scenario normal --speed 1 --limit 50

# Non-benign-labelled flows
py -3.12 generator.py --csv data\CICIDS2017_subset.csv --scenario attack --speed 1 --limit 50
```

The generator is capped at 20 flows per second and stops gracefully with Ctrl+C.

## Optional email alerts

Set SMTP environment variables in the Flask terminal only:

```powershell
$env:SMTP_USER = 'sender@example.com'
$env:SMTP_PASS = 'your-app-password'
$env:SMTP_SERVER = 'smtp.gmail.com'
$env:SMTP_PORT = '587'
```

Save the recipient under **Configuration** in the admin dashboard. For Gmail,
use a Google App Password rather than the account password. Do not commit SMTP
credentials to source files.

## Demonstration checks

Run the available pre-demo validation:

```powershell
py -3.12 pre_demo_check.py
py -3.12 pre_demo_check.py --require-api
```

See [DEMO_GUIDE.md](DEMO_GUIDE.md) for routes, database inspection, presentation
steps, security caveats, and troubleshooting.
