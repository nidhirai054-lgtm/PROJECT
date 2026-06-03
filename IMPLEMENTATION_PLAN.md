# 🚖 Smart Ride-Sharing Platform — Detailed Implementation Plan
**Student:** Nidhi Rai | Reg: 24P01095 | IV Sem MCA, Presidency College, Bangalore
**Project:** Smart Ride-Sharing Platform with AI/ML Integration

---

## Table of Contents
1. [System Architecture](#1-system-architecture)
2. [Folder Structure](#2-folder-structure)
3. [Database Schema](#3-database-schema)
4. [API Contract](#4-api-contract)
5. [Module-by-Module Implementation](#5-module-by-module-implementation)
6. [AI/ML Model Design](#6-aiml-model-design)
7. [Real-Time Layer (WebSockets)](#7-real-time-layer-websockets)
8. [Authentication & Security](#8-authentication--security)
9. [12-Week Sprint Plan](#9-12-week-sprint-plan)
10. [Environment Setup](#10-environment-setup)

---

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
│   React.js (Vite) + Tailwind CSS + Leaflet.js + Web Speech API  │
│   └── Axios (REST) ──────────────────────────────────────────┐  │
│   └── Socket.io-client (WS) ─────────────────────────────┐   │  │
└──────────────────────────────────────────────────────────│───│──┘
                                                           │   │
┌──────────────────────────────────────────────────────────│───│──┐
│                       BACKEND LAYER                      │   │  │
│              Python Flask (REST API Server)              │   │  │
│   ┌─────────────────────────────────────────────────┐   │   │  │
│   │  Flask-SocketIO ←──────────────────────────────←┘   │   │  │
│   │  Flask-JWT-Extended (Auth)                          ←┘   │  │
│   │  Flask Blueprints:                                        │  │
│   │   ├── /api/auth      → Auth Blueprint                    │  │
│   │   ├── /api/rides     → Rides Blueprint                   │  │
│   │   ├── /api/chat      → Chatbot Blueprint                 │  │
│   │   ├── /api/community → Community Blueprint               │  │
│   │   ├── /api/voice     → Voice Blueprint                   │  │
│   │   └── /api/safety    → Safety Blueprint                  │  │
│   └─────────────────────────────────────────────────────┘   │  │
│              Celery Worker (Background Tasks)                 │  │
│               └── Redis (Task Queue + GPS Cache)             │  │
└──────────────────────────────────────────────────────────────│──┘
                                                               │
┌──────────────────────────────────────────────────────────────│──┐
│                        AI/ML LAYER                           │  │
│   ┌─────────────────┐  ┌───────────────────┐                │  │
│   │  TF/Keras NLP   │  │  Scikit-learn     │                │  │
│   │  Intent Model   │  │  Isolation Forest │                │  │
│   │  (.h5 file)     │  │  (.pkl file)      │                │  │
│   └─────────────────┘  └───────────────────┘                │  │
│   ┌──────────────────────────────────────┐                  │  │
│   │  SpeechRecognition (audio → text)    │                  │  │
│   └──────────────────────────────────────┘                  │  │
└─────────────────────────────────────────────────────────────────┘
                                                               │
┌──────────────────────────────────────────────────────────────│──┐
│                      DATA LAYER                              │  │
│   MongoDB Atlas (primary DB)   Redis (cache + sessions)      │  │
│   Collections:                                               │  │
│    ├── users          ├── rides                              │  │
│    ├── communities    ├── alerts                             │  │
│    └── gps_logs       └── drivers                            │  │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Data Flow — Booking a Ride (Voice or Chat)

```
User speaks/types → Web Speech API (browser)
    → Text sent to /api/voice OR /api/chat
    → Flask receives text
    → NLP Intent Classifier (TF model) identifies intent
    → If intent = "book_ride" → extract entities (location, time)
    → /api/rides/book called internally
    → MongoDB ride document created
    → Socket.io event emitted to driver + dashboard
    → Response returned to user
```

### 1.3 Data Flow — Silent Operator (Safety Monitor)

```
Driver app sends GPS ping every 30 seconds
    → POST /api/safety/gps_ping
    → GPS stored in Redis (latest position cache)
    → Celery periodic task picks up GPS stream
    → Isolation Forest model scores the GPS sequence
    → If anomaly_score > threshold:
        → Alert stored in MongoDB alerts collection
        → Socket.io event pushed to: passenger + admin dashboard
        → Auto check-in prompt sent to driver
```

---

## 2. Folder Structure

```
smart-rideshare/
│
├── backend/                        # Flask backend
│   ├── app/
│   │   ├── __init__.py             # App factory, register blueprints
│   │   ├── config.py               # Config (dev/prod/test)
│   │   ├── extensions.py           # db, jwt, socketio, celery init
│   │   │
│   │   ├── models/                 # PyMongo schema helpers
│   │   │   ├── user.py
│   │   │   ├── ride.py
│   │   │   ├── community.py
│   │   │   └── alert.py
│   │   │
│   │   ├── routes/                 # Flask Blueprints
│   │   │   ├── auth.py             # /api/auth/*
│   │   │   ├── rides.py            # /api/rides/*
│   │   │   ├── chat.py             # /api/chat
│   │   │   ├── voice.py            # /api/voice
│   │   │   ├── community.py        # /api/community/*
│   │   │   ├── safety.py           # /api/safety/*
│   │   │   └── dashboard.py        # /api/dashboard/*
│   │   │
│   │   ├── services/               # Business logic layer
│   │   │   ├── matching.py         # Ride pooling algorithm
│   │   │   ├── carbon.py           # Carbon footprint calculator
│   │   │   ├── email_verify.py     # Domain email verification
│   │   │   └── gps_utils.py        # Haversine distance, route utils
│   │   │
│   │   └── sockets/                # Socket.io event handlers
│   │       ├── tracking.py         # GPS live tracking events
│   │       └── alerts.py           # Safety alert events
│   │
│   ├── ml/                         # All AI/ML code
│   │   ├── chatbot/
│   │   │   ├── train.py            # Model training script
│   │   │   ├── predict.py          # Inference wrapper
│   │   │   ├── intents.json        # Training data
│   │   │   └── model.h5            # Saved Keras model
│   │   │
│   │   ├── safety/
│   │   │   ├── train_anomaly.py    # Isolation Forest training
│   │   │   ├── predict_anomaly.py  # Real-time scoring
│   │   │   ├── model.pkl           # Saved sklearn model
│   │   │   └── data_prep.py        # NYC Taxi data preprocessing
│   │   │
│   │   └── voice/
│   │       └── processor.py        # Speech → intent pipeline
│   │
│   ├── tasks/                      # Celery background tasks
│   │   ├── celery_app.py
│   │   └── safety_monitor.py       # Periodic GPS anomaly check
│   │
│   ├── tests/
│   │   ├── test_auth.py
│   │   ├── test_rides.py
│   │   ├── test_chatbot.py
│   │   └── test_safety.py
│   │
│   ├── requirements.txt
│   ├── run.py                      # Entry point
│   └── .env
│
├── frontend/                       # React + Vite
│   ├── src/
│   │   ├── main.jsx
│   │   ├── App.jsx
│   │   ├── index.css
│   │   │
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Home.jsx            # Book a ride
│   │   │   ├── MyRides.jsx
│   │   │   ├── Community.jsx
│   │   │   ├── Dashboard.jsx       # Admin/tracking dashboard
│   │   │   └── GreenRides.jsx
│   │   │
│   │   ├── components/
│   │   │   ├── ChatWidget.jsx      # AI Chatbot UI
│   │   │   ├── VoiceButton.jsx     # Mic button + Web Speech
│   │   │   ├── MapView.jsx         # Leaflet map + live tracking
│   │   │   ├── AlertBanner.jsx     # Safety alert notification
│   │   │   ├── CommunityCard.jsx
│   │   │   ├── RideCard.jsx
│   │   │   └── CarbonBadge.jsx     # CO2 saved display
│   │   │
│   │   ├── context/
│   │   │   ├── AuthContext.jsx     # JWT + user state
│   │   │   └── SocketContext.jsx   # Socket.io connection
│   │   │
│   │   ├── hooks/
│   │   │   ├── useVoice.js         # Web Speech API hook
│   │   │   ├── useSocket.js        # Socket event listener hook
│   │   │   └── useLocation.js      # Geolocation API hook
│   │   │
│   │   └── api/
│   │       └── axios.js            # Axios instance + interceptors
│   │
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── notebooks/                      # Jupyter (model exploration)
│   ├── 01_chatbot_training.ipynb
│   ├── 02_anomaly_detection.ipynb
│   └── 03_ride_pooling_algo.ipynb
│
├── IMPLEMENTATION_PLAN.md
├── .gitignore
└── README.md
```

---

## 3. Database Schema

### 3.1 `users` Collection
```json
{
  "_id": "ObjectId",
  "name": "Nidhi Rai",
  "email": "nidhi@presidency.edu.in",
  "password_hash": "bcrypt_hash",
  "phone": "9XXXXXXXXX",
  "role": "passenger",
  "gender": "female",
  "is_email_verified": true,
  "community_ids": ["ObjectId"],
  "green_points": 120,
  "trust_score": 4.7,
  "rating": 4.5,
  "is_ev_driver": false,
  "created_at": "ISODate"
}
```

### 3.2 `rides` Collection
```json
{
  "_id": "ObjectId",
  "passenger_id": "ObjectId",
  "driver_id": "ObjectId",
  "status": "requested",
  "pickup": {
    "address": "Kempapura Hebbal",
    "coords": { "lat": 13.05, "lng": 77.59 }
  },
  "dropoff": {
    "address": "MG Road",
    "coords": { "lat": 12.97, "lng": 77.60 }
  },
  "is_pooled": false,
  "co_passengers": ["ObjectId"],
  "is_ev": false,
  "carbon_saved_kg": 0.0,
  "fare_estimate": 180.0,
  "community_id": null,
  "women_only": false,
  "risk_score": 0.12,
  "created_at": "ISODate",
  "completed_at": null
}
```

### 3.3 `communities` Collection
```json
{
  "_id": "ObjectId",
  "name": "Presidency College Commuters",
  "type": "college",
  "email_domain": "presidency.edu.in",
  "admin_id": "ObjectId",
  "member_ids": ["ObjectId"],
  "is_women_only": false,
  "created_at": "ISODate"
}
```

### 3.4 `alerts` Collection
```json
{
  "_id": "ObjectId",
  "ride_id": "ObjectId",
  "driver_id": "ObjectId",
  "passenger_id": "ObjectId",
  "type": "route_deviation",
  "anomaly_score": 0.87,
  "gps_at_alert": { "lat": 13.06, "lng": 77.61 },
  "resolved": false,
  "created_at": "ISODate"
}
```

### 3.5 `gps_logs` Collection (Time-series)
```json
{
  "_id": "ObjectId",
  "ride_id": "ObjectId",
  "driver_id": "ObjectId",
  "lat": 13.05,
  "lng": 77.59,
  "speed_kmh": 35.2,
  "heading_deg": 90,
  "timestamp": "ISODate"
}
```

---

## 4. API Contract

### Auth Routes
| Method | Endpoint | Body | Response |
|---|---|---|---|
| POST | `/api/auth/register` | `{name, email, password, phone, gender, role}` | `{token, user}` |
| POST | `/api/auth/login` | `{email, password}` | `{token, user}` |
| GET | `/api/auth/verify-email` | `?token=...` | `{message}` |

### Ride Routes
| Method | Endpoint | Body | Response |
|---|---|---|---|
| POST | `/api/rides/book` | `{pickup, dropoff, women_only, is_pooled, prefer_ev}` | `{ride_id, driver, fare_estimate, risk_score}` |
| GET | `/api/rides/my-rides` | — | `[ride]` |
| PATCH | `/api/rides/:id/cancel` | — | `{message}` |
| GET | `/api/rides/:id/track` | — | `{driver_coords, status}` |

### Chatbot Route
| Method | Endpoint | Body | Response |
|---|---|---|---|
| POST | `/api/chat` | `{message, session_id}` | `{intent, confidence, reply, action?}` |

### Voice Route
| Method | Endpoint | Body | Response |
|---|---|---|---|
| POST | `/api/voice/process` | `{transcript}` | `{intent, entities, action_result}` |

### Safety Routes
| Method | Endpoint | Body | Response |
|---|---|---|---|
| POST | `/api/safety/gps-ping` | `{ride_id, lat, lng, speed, heading}` | `{anomaly: bool, score}` |
| GET | `/api/safety/alerts` | — | `[alert]` |
| PATCH | `/api/safety/alerts/:id/resolve` | — | `{message}` |

### Community Routes
| Method | Endpoint | Body | Response |
|---|---|---|---|
| GET | `/api/community` | — | `[community]` |
| POST | `/api/community/join` | `{community_id}` | `{message}` |
| POST | `/api/community/create` | `{name, type, email_domain}` | `{community}` |

---

## 5. Module-by-Module Implementation

---

### Module 1: AI Chatbot

**Step 1 — Build Intent Dataset** (`ml/chatbot/intents.json`)
```json
{
  "intents": [
    { "tag": "book_ride",    "patterns": ["Book a cab to airport", "I need a ride", "Get me a cab now"] },
    { "tag": "cancel_ride",  "patterns": ["Cancel my ride", "I want to cancel", "Stop the booking"] },
    { "tag": "fare_query",   "patterns": ["How much will it cost?", "Estimate fare to MG Road"] },
    { "tag": "ride_status",  "patterns": ["Where is my driver?", "Track my ride", "How far is the cab?"] },
    { "tag": "greeting",     "patterns": ["Hi", "Hello", "Hey there"] },
    { "tag": "pool_ride",    "patterns": ["Share ride", "Pool cab", "Carpool"] },
    { "tag": "green_ride",   "patterns": ["EV ride", "Electric cab", "Green ride", "Eco friendly"] }
  ]
}
```

**Step 2 — Keras Model Architecture** (`ml/chatbot/train.py`)
```
Input (padded tokens, max_len=20)
  → Embedding(vocab_size, 64)
  → LSTM(128)
  → Dropout(0.5)
  → Dense(64, relu)
  → Dense(num_intents, softmax)

Loss: categorical_crossentropy | Optimizer: Adam | Target: ≥85% accuracy
Save: model.h5 + tokenizer.pkl + label_encoder.pkl
```

**Step 3 — Flask Endpoint** (`routes/chat.py`)
```
POST /api/chat
  → Tokenize input → Predict intent → Confidence check
  → If intent has action (book/cancel): trigger service
  → Return: { intent, confidence, reply }
```

**Step 4 — React ChatWidget** (`components/ChatWidget.jsx`)
```
- Floating bottom-right chat bubble
- Slide-up message panel with bubbles
- Typing indicator animation on bot response
```

---

### Module 2: Voice Booking

**Step 1 — Web Speech Hook** (`hooks/useVoice.js`)
```javascript
// Uses window.SpeechRecognition — no external library needed
// lang: 'en-IN' for Indian English
// Returns: { transcript, isListening, startListening, stopListening }
```

**Step 2 — Backend Processing** (`routes/voice.py`)
```
POST /api/voice/process { transcript }
  → Same NLP pipeline as chatbot
  → spaCy NER: extract pickup, dropoff, time
  → If entities complete → auto-call booking service
  → Return: { intent, entities, action_result }
```

**Step 3 — VoiceButton UI**
```
- Mic icon with pulsing border while recording
- Live transcript display below button
- Auto-submits on silence detection
```

---

### Module 3: Silent Operator Safety Monitor ⭐

**Step 1 — Data Preparation** (`ml/safety/data_prep.py`)
```
Source: NYC Taxi Dataset (Kaggle)
Features per GPS window (10 points):
  1. speed_kmh
  2. heading_change_deg
  3. stop_duration_sec
  4. route_deviation_m   (Haversine from expected path)
  5. time_of_day         (0-23 hour bucket)
  6. distance_from_prev_m
All NYC taxi data = "normal" (unsupervised learning)
```

**Step 2 — Train Isolation Forest** (`ml/safety/train_anomaly.py`)
```python
IsolationForest(n_estimators=100, contamination=0.05, random_state=42)
Threshold: anomaly_score < -0.15 → ALERT
Save: model.pkl
```

**Step 3 — GPS Ping Endpoint** (`routes/safety.py`)
```
POST /api/safety/gps-ping
  1. Store GPS in MongoDB gps_logs
  2. Cache latest position in Redis
  3. Enqueue Celery task: check_anomaly.delay(ride_id, data)
  4. Return immediately (non-blocking)
```

**Step 4 — Celery Task** (`tasks/safety_monitor.py`)
```
check_anomaly(ride_id, gps_data):
  1. Fetch last 10 GPS points from MongoDB
  2. Compute 6 features
  3. Score with Isolation Forest
  4. If anomaly → create MongoDB alert → emit Socket.io event
```

**Step 5 — Socket Alert**
```python
socketio.emit('safety_alert', {
    'ride_id': ride_id,
    'type': 'route_deviation',
    'message': 'Driver deviated from route. Are you safe?',
    'score': score
}, room=f'ride_{ride_id}')
```

---

### Module 4: Verified Micro-Communities

**Step 1 — Email Domain Mapping** (`services/email_verify.py`)
```python
DOMAIN_MAP = {
    "presidency.edu.in": "Presidency College Commuters",
    "infosys.com":       "Infosys Corporate Pool",
    "wipro.com":         "Wipro Corporate Pool"
}
# On register: auto-suggest community based on email domain
```

**Step 2 — Women-Only Filter** (`services/matching.py`)
```python
# If ride.women_only == True:
#   query drivers where gender == "female"
#   If none available: notify passenger
```

**Step 3 — Community Flow (Frontend)**
```
Register → email verified → community auto-suggested → join prompt
Community page → Browse circles → Join (email domain validated server-side)
Booking → "Book within Community" toggle → only community drivers match
```

---

### Module 5: Ride Pooling & Green Options

**Step 1 — Pooling Algorithm** (`services/matching.py`)
```python
# On pool ride request:
# Find existing pool rides where:
#   pickup within 1km  (Haversine)
#   dropoff in same direction (bearing similarity < 30 degrees)
# If match → add co_passenger to ride
# Else → create new pool ride, wait 3 min for match
```

**Step 2 — Carbon Calculator** (`services/carbon.py`)
```python
PETROL_EMIT = 0.21   # kg CO2/km
EV_EMIT     = 0.05   # kg CO2/km (Karnataka grid)

def carbon_saved(distance_km, is_ev, is_pooled, num_passengers):
    baseline = PETROL_EMIT * distance_km
    actual   = (EV_EMIT if is_ev else PETROL_EMIT) * distance_km
    if is_pooled: actual /= num_passengers
    return round(baseline - actual, 3)
```

**Step 3 — Green Points**
```
EV ride:     +10 points
Pooled ride: +5 points
EV + Pooled: +18 points
100 points  = ₹10 discount
```

---

### Module 6: Real-Time Tracking Dashboard

**Layout:**
```
┌────────────────────────────────────────────────────┐
│  LIVE MAP (full width, Leaflet.js)                 │
├──────────────┬──────────────┬──────────────────────┤
│ Active Rides │ Safety Alerts│ Community Stats       │
│ Count: 12    │ Count: 2 🔴  │ Presidency: 45        │
├──────────────┴──────────────┴──────────────────────┤
│  Alert Feed (Socket.io, real-time)                 │
│  🔴 Route deviation - Ride #4891 - 2 min ago       │
└────────────────────────────────────────────────────┘
```

**Socket Events:**
```
driver → server:      "gps_update"       {lat, lng, speed}
server → passenger:   "driver_location"  {lat, lng}
celery → server → all: "safety_alert"   {type, score, message}
server → all:         "ride_status_change" {status}
```

---

## 6. AI/ML Model Design

### Chatbot Intent Classifier
```
Architecture:  Embedding → LSTM(128) → Dropout(0.5) → Dense(softmax)
Training data: intents.json (100+ patterns, 7 intents)
Target metric: ≥85% validation accuracy
Artifacts:     model.h5, tokenizer.pkl, label_encoder.pkl
```

### Anomaly Detection
```
Algorithm:     Isolation Forest (sklearn)
Feature set:   6 features × 10 point window = 60-dim input
Training data: NYC Taxi Dataset (normal GPS sequences)
Contamination: 5%
Alert trigger: decision_function score < -0.15
Artifacts:     model.pkl, scaler.pkl
```

### Ride Risk Score (Pre-ride display)
```
risk_score = (
    driver_anomaly_rate_30d × 0.40 +   # From past alerts
    (5 - driver_rating) / 5 × 0.30 +   # Low rating = higher risk
    time_of_day_risk_factor × 0.15 +   # Night hours = higher
    route_zone_risk × 0.15             # Historical incident zones
)
Display:  0.0–0.3 = Green (Low) | 0.3–0.6 = Yellow | 0.6–1.0 = Red (High)
```

---

## 7. Real-Time Layer (WebSockets)

### Flask-SocketIO Setup
```python
# Client joins rooms on connect:
join_room(f"user_{user_id}")       # Personal alerts
join_room(f"ride_{ride_id}")       # Ride-specific events (active rides)
join_room("admin")                 # Admin only

# GPS update flow:
@socketio.on("gps_update")
def on_gps(data):
    emit("driver_location", data, room=f"ride_{data['ride_id']}")
    check_anomaly.delay(data['ride_id'], data)   # Async Celery
```

### Frontend Socket Context
```javascript
// Connect on login, disconnect on logout
socket.on('driver_location', (data) => updateMapMarker(data))
socket.on('safety_alert',    (data) => showAlertBanner(data))
socket.on('ride_status_change', (data) => updateRideCard(data))
```

---

## 8. Authentication & Security

### JWT Flow
```
1. POST /api/auth/login → Flask signs JWT (24h expiry)
2. Frontend stores token in localStorage
3. Axios interceptor attaches: Authorization: Bearer <token>
4. Flask-JWT-Extended validates on every protected route
5. @jwt_required() decorator + current_user role check
```

### Email Verification
```
1. Register → UUID token generated, stored in DB
2. Verification email sent: /api/auth/verify-email?token=UUID
3. On click: user.is_email_verified = True
4. Auto-assigns community if email domain matches DOMAIN_MAP
5. Unverified users blocked from booking
```

### Password Security
```python
from bcrypt import hashpw, gensalt, checkpw
hash = hashpw(password.encode(), gensalt(rounds=12))
```

---

## 9. 12-Week Sprint Plan

| Week | Sprint | Key Deliverables |
|---|---|---|
| **1** | Setup | Project scaffold, MongoDB Atlas, GitHub repo, .env, Redis install |
| **2** | Core Backend | Flask app factory, all Blueprint stubs, JWT auth API working |
| **3** | Core Frontend | Vite + React, Login/Register pages, Axios instance, routing |
| **4** | Ride Booking | Book/Cancel/View rides API + basic UI, full MongoDB CRUD |
| **5** | AI Chatbot | intents.json, train model ≥85%, /api/chat live, ChatWidget UI |
| **6** | Voice Module | Web Speech API hook, /api/voice/process, entity extraction live |
| **7** | Silent Operator — Data | NYC Taxi data prep, Isolation Forest trained + saved as .pkl |
| **8** | Silent Operator — Live | GPS ping endpoint, Celery task, Socket.io alert → frontend |
| **9** | Communities | Email domain verification, join/leave API, women-only filter |
| **10** | Pooling + Green | Matching algo, carbon calculator, green points, EV badge UI |
| **11** | Dashboard | Leaflet map, real-time tracking markers, admin alert feed |
| **12** | Testing + Deploy | Pytest + Jest, deploy Render + Vercel, final demo prep |

---

## 10. Environment Setup

### Prerequisites
```bash
node --version    # ≥ 18.x
python3 --version # ≥ 3.10
```

### Backend Setup
```bash
mkdir smart-rideshare && cd smart-rideshare
git init

mkdir backend && cd backend
python3 -m venv venv
source venv/bin/activate

pip install flask flask-socketio flask-jwt-extended pymongo[srv] \
            python-dotenv bcrypt eventlet \
            scikit-learn tensorflow keras nltk spacy \
            speechrecognition celery redis \
            pytest pytest-flask gunicorn
```

### Frontend Setup
```bash
cd ..
npm create vite@latest frontend -- --template react
cd frontend
npm install axios react-router-dom socket.io-client \
            leaflet react-leaflet
```

### `.env` File (`backend/.env`)
```
FLASK_ENV=development
SECRET_KEY=change-me-to-random-string
JWT_SECRET_KEY=another-random-string
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/rideshare
REDIS_URL=redis://localhost:6379/0
```

### Running Locally
```bash
# Terminal 1: Redis
brew install redis && brew services start redis

# Terminal 2: Flask backend
cd backend && source venv/bin/activate && python run.py

# Terminal 3: Celery worker
cd backend && source venv/bin/activate
celery -A tasks.celery_app worker --loglevel=info

# Terminal 4: React frontend
cd frontend && npm run dev
```

### MongoDB Atlas (Free Tier)
```
1. cloud.mongodb.com → Create M0 free cluster
2. Network: Allow 0.0.0.0/0
3. Create DB user → copy connection string → paste in .env
4. Database name: "rideshare" (auto-created on first insert)
```

### Deployment
```
Frontend → Vercel (root: /frontend | build: npm run build | out: dist)
Backend  → Render.com (root: /backend | start: gunicorn --worker-class eventlet run:app)
Database → MongoDB Atlas M0 (already cloud)
```

---

## Definition of Done — Per Module

| Module | Done When |
|---|---|
| Chatbot | 8/10 test queries return correct intent via /api/chat |
| Voice | "Book a cab to airport" via mic → triggers ride booking |
| Silent Operator | Simulated anomalous GPS → Socket.io alert fires on frontend |
| Communities | @presidency.edu.in email auto-joins college community |
| Pooling | 2 users with overlapping routes assigned same ride |
| Dashboard | Live driver position updates on Leaflet map every 30s |

---

*Smart Ride-Sharing Platform | MCA IV Semester | Presidency College, Bangalore — April 2026*
