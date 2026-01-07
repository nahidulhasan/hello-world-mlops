# Hello-World MLOps

A minimal MLOps pipeline demonstrating model training, CLI predictions, API serving, and Docker deployment.

## Features

- Train and persist ML models
- Command-line predictions
- REST API with Flask
- Docker containerization
- CI/CD automation

## Quick Start

### Local Setup

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt

# Train model
python train.py

# CLI prediction
python run_model.py --input "[5.1, 3.5, 1.4, 0.2]"

# Start API
python src/app.py
```

### Test API

```bash
curl -X POST "http://127.0.0.1:5000/predict" \
  -H "Content-Type: application/json" \
  -d '{"features":[5.1, 3.5, 1.4, 0.2]}'
```

## Docker

```bash
# Build
docker build -t hello-mlops .

# Run
docker run -p 5000:5000 hello-mlops
```

## Project Structure

```
├── artifacts/          # Model and metrics
├── src/
│   └── app.py         # Flask API
├── train.py           # Training script
├── run_model.py       # CLI tool
├── requirements.txt
└── Dockerfile
```

## License

MIT