# AKS Training - Flask App

A simple Flask application ready for containerized deployment.

## Local Development

```bash
pip install -r requirements.txt
python app.py
```

The app runs on `http://localhost:5000`.

## Endpoints

| Route     | Description          |
|-----------|----------------------|
| `/`       | Returns a hello JSON |
| `/health` | Health check         |

## Docker

```bash
docker build -t aks-training-app .
docker run -p 5000:5000 aks-training-app
```
