# AI Smart Parking System

> **AI + IoT** real-time parking management — sensor firmware, gateway bridge, REST backend, ML prediction service, web admin dashboard, and Flutter mobile app.

---

## Architecture Overview

```
[ ESP32 Nodes ]  ─MQTT─►  [ Mosquitto Broker ]
                                    │
                          [ Gateway Bridge ]  ─HTTP─►  [ FastAPI Backend ]
                                                               │         │
                                                     [ SQLite / PG DB ]  │
                                                                          │
                                                          [ AI Service ]◄─┘
                                                         (predictions)
                                                               │
                                               ┌──────────────┴──────────────┐
                                       [ Web Dashboard ]            [ Flutter App ]
```

---

## Repository Layout

```
ai smart parking system/
├── firmware/               ESP32 MicroPython slot-node code
│   ├── main.py             Sensor loop + MQTT publish
│   ├── config.py           WiFi, MQTT, pin config
│   └── flash.py            PC flashing helper script
│
├── gateway/                Raspberry Pi / edge server
│   ├── bridge.py           MQTT → Backend REST bridge
│   ├── camera_ai.py        YOLOv8 edge occupancy detection
│   ├── config.py
│   └── requirements.txt
│
├── backend/                FastAPI REST backend
│   ├── app/
│   │   ├── main.py         App entry point
│   │   ├── models.py       SQLAlchemy ORM
│   │   ├── schemas.py      Pydantic schemas
│   │   ├── security.py     JWT auth + API key
│   │   ├── database.py
│   │   ├── config.py
│   │   └── routers/
│   │       ├── auth.py
│   │       ├── slots.py
│   │       ├── users.py
│   │       ├── reservations.py
│   │       └── analytics.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── ai_service/             ML prediction micro-service
│   ├── main.py             FastAPI inference endpoints
│   ├── train.py            Model training script
│   ├── data_prep.py        Feature engineering
│   ├── generate_synthetic_data.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── dashboard/              Web admin dashboard (HTML/CSS/JS)
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── mobile_app/             Flutter driver app
│   ├── pubspec.yaml
│   └── lib/
│       ├── main.dart
│       ├── services/api_service.dart
│       ├── providers/
│       └── screens/
│
├── deploy/                 Deployment configs
│   ├── mosquitto.conf
│   └── nginx.conf
│
└── docker-compose.yml      One-command full stack launch
```

---

## Quick Start (Docker)

```bash
# 1. Set MQTT password (run once)
docker run --rm -it eclipse-mosquitto:2.0 \
  mosquitto_passwd -c -b /dev/stdout parking parking123 \
  > deploy/mosquitto_password

# 2. Start all services
docker-compose up --build -d

# 3. Services:
#   Backend API   → http://localhost:8000/docs
#   Admin Dashboard → http://localhost:3000
#   MQTT Broker   → localhost:1883
```

---

## Manual Dev Setup

### Backend
```bash
cd backend
python -m venv .venv && .venv\Scripts\activate    # Windows
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### AI Service
```bash
cd ai_service
pip install -r requirements.txt

# Generate synthetic training data
python generate_synthetic_data.py --slots 20 --days 60 --out ../data/history.csv

# Train model
python train.py --data ../data/history.csv --out ../models/model.pkl

# Start inference service
uvicorn main:app --port 8001
```

### Gateway Bridge
```bash
cd gateway
pip install -r requirements.txt
python bridge.py
```

### Dashboard
Open `dashboard/index.html` in a browser, or serve with:
```bash
python -m http.server 3000 --directory dashboard
```

### Mobile App (Flutter)
```bash
cd mobile_app
flutter pub get
flutter run
```

---

## Hardware Setup

See [docs/hardware.md](docs/hardware.md) for full wiring and hardware selection.

---

## API Reference

Interactive docs at **http://localhost:8000/docs** (Swagger UI).

Key endpoints:

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/auth/register` | Register user |
| POST | `/api/v1/auth/login` | Get JWT token |
| GET  | `/api/v1/slots/` | List all slots |
| POST | `/api/v1/slots/status` | Ingest status from node |
| POST | `/api/v1/reservations/` | Create reservation |
| GET  | `/api/v1/analytics/occupancy` | Live occupancy stats |
| GET  | `/api/v1/analytics/predict/{node_id}` | AI prediction |

---

## AI Model

- **Algorithm**: Random Forest / Gradient Boosting Classifier
- **Features**: hour-of-day (cyclic), day-of-week (cyclic), is_weekend, rolling occupancy 15 min, rolling occupancy 1 h
- **Target**: occupied in next N minutes
- **Training**: `python ai_service/train.py --data data/history.csv`
- **Retrain**: scheduled weekly as new data accumulates

---

## Environment Variables

| Variable | Service | Description |
|----------|---------|-------------|
| `DATABASE_URL` | backend | SQLAlchemy DB URL |
| `SECRET_KEY` | backend | JWT signing key |
| `API_KEY` | backend | Gateway API key |
| `MQTT_BROKER` | gateway, backend | MQTT host |
| `AI_SERVICE_URL` | backend | AI service base URL |
| `BACKEND_URL` | gateway, ai | Backend base URL |
| `MODEL_PATH` | ai | Path to trained model `.pkl` |
