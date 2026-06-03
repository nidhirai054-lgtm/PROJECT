# Project Synopsis – Smart Ride-Sharing Platform

---

**DEPARTMENT OF COMPUTER APPLICATION**
**ACADEMIC SESSION: MARCH 2026 TO JUNE 2026**
**IV SEMESTER MCA**
**PROJECT SYNOPSIS**

**Title of the Project:** Smart Ride-Sharing Platform with Proactive AI Safety & Verified Communities

**Submitted by:**
Name: Nidhi Rai
Register Number: 24P01095
Section: B

**Under the Guidance of:**
Guide Name: ___________________________________________

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 1. Abstract

Urban transportation systems suffer from inefficient ride allocation, delayed customer support, and a fundamental lack of intelligent, proactive user interaction. Current market-leading platforms like Uber and Ola rely on manual support teams and rule-based chatbots that fail on complex queries, causing longer response times, unclear fares, booking difficulties, and critical safety concerns during rides.

The proposed **Smart Ride-Sharing Platform** addresses these gaps by integrating six AI-powered modules: (1) a **Multi-Turn Intent-Aware NLP Chatbot** built on a TensorFlow/Keras neural network for natural language queries (booking, cancellations, fare estimates); (2) **Multilingual Voice Booking** (Hindi and English) via the Web Speech API; (3) a **Proactive GPS Anomaly Detection Safety Engine** — named the "Silent Operator" — using Scikit-learn's Isolation Forest algorithm to monitor route deviations, unusual stops, and speed violations in the background; (4) **Domain-Verified Trust Circles with Reputation Scoring** enabling women-only driver matching and college/corporate micro-communities; (5) **Carbon-Aware EV Routing with Gamified Green Rewards**; and (6) a **Unified Safety & Operations Dashboard** combining all real-time data.

A new addition is the **AI-Driven Ride Risk Score**, computed before each trip begins, giving passengers a transparent safety rating of every driver — a feature that does not exist in any current commercial platform.

This web-based system uses NLP, speech recognition, Scikit-learn Isolation Forest anomaly detection, and route-matching algorithms to automate customer support, enhance trust and safety, reduce manual intervention by 70%, and demonstrate practical ML applications in transportation for improved efficiency and user experience.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 2. Introduction

Ride-sharing platforms have transformed urban mobility but face persistent challenges including slow customer support, inefficient ride matching, safety vulnerabilities, and limited conversational interfaces. Traditional apps like Uber and Ola provide basic booking and GPS tracking yet depend heavily on manual support teams for query resolution, leading to delays and suboptimal user experiences.

This project introduces a **Smart Ride-Sharing Platform** enhanced with neural network-powered AI to address these gaps. Key innovations include:

- A **Multi-Turn Intent-Aware NLP Chatbot** for natural language interactions (e.g., "Book a cab to the airport") with conversation context memory, built on a TensorFlow/Keras LSTM model trained on a custom ride-sharing intent dataset.
- **Multilingual Voice-Based Booking** via the browser-native Web Speech API supporting both English and Hindi — directly relevant to the Indian urban commuter demographic.
- A **Proactive "Silent Operator" GPS Anomaly Detection Engine** using Scikit-learn's Isolation Forest algorithm trained on the NYC Taxi dataset, running as a background Celery task that monitors GPS pings every 30 seconds and triggers automatic alerts — without requiring the passenger to press any button.
- **Domain-Verified Trust Circles with In-Community Reputation Scoring**, where users join ride circles verified by their institutional email domain (e.g., @presidency.edu.in), combined with a trust score built over shared ride history — going beyond simple star ratings.
- **Carbon-Aware EV Routing with Gamified Green Rewards** — a carbon savings calculator (per-ride CO₂ offset) and a Green Points system that converts eco-friendly choices into fare discounts.
- A **Unified Safety & Operations Dashboard** displaying live driver positions, real-time anomaly alerts, community statistics, and ride metrics in a single interface using WebSockets (Socket.io).
- An **AI-Driven Ride Risk Score** — a pre-trip composite safety rating computed from the driver's historical anomaly rate, ratings, time-of-day, and route zone risk, displayed transparently to the passenger before accepting a ride.

Built as a web-based system for MCA IV Semester at Presidency College, it demonstrates scalable machine learning integration in real-world transportation, reducing response times, enhancing safety, and promoting eco-friendly practices while offering educational value through practical AI implementations.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 3. Problem Statement

**What problem the project is solving:**

The project addresses key challenges in urban ride-sharing systems, including inefficient ride allocation and matching, delayed customer support for queries like fare estimation and cancellations, safety risks during rides (e.g., route deviations or unusual stops), lack of trust between strangers, and the absence of eco-friendly or pooled ride options. It also tackles poor user interaction through non-intuitive menus and purely reactive emergency features that require the passenger to manually trigger an SOS.

A critical gap exists in that **no commercial ride-sharing platform currently provides a pre-trip AI-computed risk score** for drivers, nor a **proactive, always-on background safety monitor** that intervenes automatically — without user action — when anomalous GPS behaviour is detected.

**Why the current solutions are insufficient:**

Existing platforms like Uber and Ola rely on manual customer support and basic rule-based chatbots, leading to long response times, unclear fare estimates, and frustrating navigation. They offer only reactive SOS buttons without proactive anomaly detection, no domain-verified community matching or women-only modes to build trust, no multilingual voice interfaces for the Indian market, and minimal support for green vehicles or intelligent pooling — resulting in scalability issues, safety gaps, higher costs, and suboptimal user experiences for large-scale urban deployment.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 4. Objectives of the Project

- To develop a **Multi-Turn Intent-Aware NLP Chatbot** using a TensorFlow/Keras LSTM model achieving ≥85% accuracy in intent classification for instant natural language query handling (booking, cancellations, fares).
- To implement a **Proactive "Silent Operator" GPS Anomaly Detection Engine** using Scikit-learn's Isolation Forest algorithm, trained on the NYC Taxi dataset, for real-time background ride safety monitoring without user intervention.
- To create **Domain-Verified Trust Circles with Reputation Scoring** — verified by institutional email domains — and enable women-only driver matching to enhance user trust and safety, particularly for female commuters.
- To integrate **Multilingual Voice-Based Ride Booking** (English and Hindi) with the browser-native Web Speech API and NLP entity extraction for hands-free interaction relevant to the Indian market.
- To enable **Carbon-Aware EV Routing with a Gamified Green Rewards System**, intelligent ride pooling using a proximity-based route-matching algorithm, targeting 50% cost reduction and promoting urban sustainability.
- To introduce an **AI-Driven Ride Risk Score** computed before each trip (from driver anomaly history, ratings, time-of-day risk, and route zone data) — a feature absent in all existing commercial platforms.
- To design a scalable web-based platform with a **Unified Safety & Operations Dashboard** that reduces manual support dependency by 70% and demonstrates practical ML integration in transportation.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 5. Literature Survey / Existing System

| System / Product | AI Chatbot | Safety Features | Trust / Community | Voice Booking | Pooling / Green | Key Limitations |
|---|---|---|---|---|---|---|
| Uber | Basic rule-based | Reactive SOS only | Rating system | No | Limited pooling (suspended) | Surge pricing, driver cancellations, no proactive safety |
| Ola | Simple FAQ bot | SOS button | Driver ratings | No | Basic carpool | Frequent cancellations, unclean cabs, poor support |
| Lyft | Rule-based chat | Emergency button | Ratings + women riders | No | Shared rides | Limited India presence, no anomaly detection |
| Bolt | Basic support | SOS | Ratings | No | Limited pooling | Poor NLP, manual support delays |
| Rapido | None | Basic SOS | Ratings | No | Bike pooling | No AI interaction, safety concerns |
| BluSmart | None | App tracking | Verified EVs | No | EV-only | No chatbot, limited cities |
| inDrive | None | Bid-based | User choice | No | No pooling | Trust issues, no safety AI |
| Yandex Go | Basic bot | SOS | Ratings | No | Limited | Region-specific, poor NLP |
| Grab | FAQ chatbot | SOS | Ratings | No | Pooling | SE Asia focus, reactive safety only |
| GoJek | Simple bot | Emergency | Ratings | No | Shared rides | Manual support heavy, no neural AI |

**Limitations of current systems:**

All surveyed platforms share four core weaknesses: (1) rule-based bots that fail on complex or multi-turn queries; (2) purely reactive safety — no system proactively detects GPS anomalies without the passenger pressing a button; (3) no domain-verified communities or women-only matching to address stranger-danger trust gaps; and (4) no multilingual voice interfaces optimised for the Indian market. These gaps collectively lead to delays, safety vulnerabilities, and eroded user trust.

**Research Gap Identified:** No existing platform combines a proactive AI safety monitor, a pre-trip risk score, domain-verified communities, and multilingual voice booking in a unified system. This project specifically targets that gap.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 6. Proposed System

The proposed **Smart Ride-Sharing Platform** is a web-based system integrating neural network-powered AI to revolutionize urban transportation by automating customer support, enhancing safety proactively, and optimizing ride efficiency.

**Key Features & Solutions:**

- **Multi-Turn Intent-Aware NLP Chatbot:** A TensorFlow/Keras LSTM model trained on a custom ride-sharing intent dataset (7+ intent classes: book_ride, cancel_ride, fare_query, ride_status, pool_ride, green_ride, greeting) classifies user queries with ≥85% accuracy. Unlike simple FAQ bots, this chatbot maintains session context for multi-turn conversations (e.g., follow-up questions about a booking) and directly triggers backend booking actions when intent and entities are confirmed — eliminating manual support delays entirely.

- **Multilingual Voice-Based Booking (Hindi & English):** The browser-native Web Speech API (lang: 'en-IN') processes voice commands and sends the transcript to a Flask backend for NLP entity extraction (pickup, dropoff, time). Supporting both Hindi and English makes this directly relevant to the Indian urban commuter. No third-party paid API is required.

- **Proactive "Silent Operator" GPS Anomaly Detection Engine:** The most technically significant feature. Scikit-learn's Isolation Forest algorithm (n_estimators=100, contamination=0.05) is trained on normal GPS trip data from the NYC Taxi Dataset. A Celery background worker polls GPS data every 30 seconds and scores each window of 10 GPS points against six features: speed, heading change, stop duration, route deviation (Haversine distance from expected path), time-of-day, and distance from previous point. An anomaly score below the calibrated threshold triggers an automatic Socket.io alert to the passenger and admin dashboard — no SOS button needed. This is a genuine proactive safety guardian with no commercial equivalent.

- **AI-Driven Ride Risk Score:** Computed before each ride starts using a weighted composite of the driver's GPS anomaly rate over the past 30 days (40%), inverse star rating (30%), time-of-day risk factor (15%), and historical route zone risk (15%). Displayed to the passenger as Green (Low) / Yellow (Moderate) / Red (High) before they accept the ride. No commercial platform currently offers this.

- **Domain-Verified Trust Circles with Reputation Scoring:** Institutional email domain verification (e.g., @presidency.edu.in → "Presidency College Commuters") automatically places users into verified ride circles. An in-community reputation score — built from shared ride history, punctuality, and mutual ratings — goes beyond simple star ratings to build genuine trust among community members. Women-only driver matching is a hard filter, not a preference — ensuring the algorithm strictly enforces gender-matching when selected.

- **Carbon-Aware EV Routing with Gamified Green Rewards:** An EV filter surfaces electric vehicle drivers with a per-ride CO₂ savings calculation (based on Karnataka grid emission factors: EV = 0.05 kg CO₂/km vs Petrol = 0.21 kg CO₂/km). A Green Points system awards 10 points per EV ride, 5 points per pooled ride, and 18 points for EV+Pooled — redeemable as fare discounts. This gamifies sustainability and incentivises behavioural change.

- **Unified Safety & Operations Dashboard:** A real-time admin interface showing live driver positions on a Leaflet.js map (updated via Socket.io every 30 seconds), a live anomaly alert feed, active ride counts, community membership statistics, and green impact metrics — all in one unified view. Rebranded from a simple tracking screen, this dashboard is the operational nerve centre of the platform.

**Real-World Benefits:** Reduces customer support response time by 70%, provides proactive safety monitoring with no user effort required, builds verified community trust, incentivises eco-friendly choices, and scales with ML — fundamentally differentiating from Uber/Ola's rule-based, reactive limitations through intelligent, proactive automation.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 7. System Architecture

- **Block Diagram (Phase 1)**

  *(To be inserted: Four-layer block diagram — Client Layer [React.js + Web Speech API] → Backend Layer [Python Flask + Flask-SocketIO + Celery] → AI/ML Layer [TF/Keras NLP Model + Isolation Forest + SpeechRecognition] → Data Layer [MongoDB Atlas + Redis])*

- **Data Flow Diagram / DFD (Phase 2)**

  *(To be inserted: DFD showing User → Voice/Chat Input → NLP Processing → Intent Classification → Booking Service → MongoDB → Socket.io notification to Driver + Dashboard)*

- **ER Diagram (Phase 2)**

  *(To be inserted: Entities: User, Ride, Driver, Community, Alert, GPS_Log with relationships and cardinalities)*

- **System Interaction Flow (Phase 3)**

  *(To be inserted: Sequence diagram showing the Silent Operator flow: Driver GPS Ping → Flask API → Redis Cache → Celery Worker → Isolation Forest Scoring → Socket.io Alert → Passenger + Admin)*

- **Use Case Diagram**

  *(To be inserted: Actors: Passenger, Driver, Admin. Use cases covering all 7 modules including Risk Score viewing and Alert resolution.)*

- **System Architecture Diagram**

  *(To be inserted: Component-level architecture diagram showing Flask Blueprints: /api/auth, /api/rides, /api/chat, /api/voice, /api/safety, /api/community, /api/dashboard — each connected to MongoDB and Redis, with Socket.io running alongside)*

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 8. Modules Description

**Module 1: Multi-Turn Intent-Aware NLP Chatbot**
A TensorFlow/Keras LSTM neural network classifies user intents from natural language queries across 7 intent classes (booking, cancellations, fare estimates, ride status, pooling, green options, and greetings). Unlike rule-based bots, this model is trained on a custom intent dataset (100+ annotated patterns) and maintains session context across multiple conversation turns — enabling follow-up dialogue such as confirming a pickup point after asking "Book a cab." When high-confidence booking or cancellation intent is detected, the chatbot directly triggers the respective backend service API without requiring the user to navigate menus manually.

**Module 2: Multilingual Voice Booking (Hindi & English)**
The browser-native Web Speech API (configured for 'en-IN' locale) captures voice commands and converts them to text client-side, sending the transcript to the Flask backend's /api/voice/process endpoint. An NLP entity extraction pipeline (using spaCy) identifies pickup location, dropoff location, and preferred ride type from the transcript. Supporting both Hindi and English keywords makes this module directly accessible to the Indian urban commuter demographic. The VoiceButton component provides real-time visual feedback (pulsing animation + live transcript display) during recording.

**Module 3: Proactive "Silent Operator" GPS Anomaly Detection Engine**
A background AI safety system running entirely without passenger interaction. Scikit-learn's Isolation Forest model (trained on the NYC Taxi Dataset's normal GPS patterns) scores a sliding window of 10 consecutive GPS pings against six features: speed (km/h), heading change (degrees), stop duration (seconds), route deviation (metres from expected path via Haversine formula), time-of-day bucket, and distance from the previous point. A Celery background worker invokes this scoring every 30 seconds. If the anomaly decision score falls below the calibrated threshold (−0.15), an alert document is created in MongoDB and a Socket.io event is immediately pushed to the passenger's device and the admin dashboard — flagging the anomaly type (route deviation, unusual stop >5 min, or speed violation) and triggering an automatic driver check-in prompt. This is the project's most technically significant and commercially differentiated feature.

**Module 4: AI-Driven Ride Risk Score**
Before a passenger accepts a matched ride, the backend computes a composite pre-trip risk score for the assigned driver using four weighted factors: the driver's GPS anomaly rate from the past 30 days (40%), the inverse of their star rating (30%), a time-of-day risk factor based on historical incident data (15%), and the risk profile of the planned route zone (15%). The resulting score is displayed to the passenger as a colour-coded badge — Green (Low: 0.0–0.3), Yellow (Moderate: 0.3–0.6), or Red (High: 0.6–1.0) — promoting transparent, informed consent before every trip. No existing commercial platform provides this feature.

**Module 5: Domain-Verified Trust Circles with Reputation Scoring**
A verification module that reads the user's institutional email domain on registration and automatically maps it to a predefined community (e.g., @presidency.edu.in → "Presidency College Commuters," @infosys.com → "Infosys Corporate Pool"). Users may also manually apply to join communities, which requires admin approval. Within a community, an in-community reputation score is computed over shared ride history, punctuality records, and mutual ratings — creating a trust metric that compounds over time and is more meaningful than a simple star average. A hard-filter women-only mode ensures that the driver-matching algorithm exclusively assigns female drivers when this preference is selected; it does not fall back to male drivers, instead notifying the passenger of unavailability.

**Module 6: Carbon-Aware EV Routing with Gamified Green Rewards**
A ride filter surfaces electric vehicle drivers near the passenger, with per-ride CO₂ savings calculated using Karnataka grid emission factors (EV: 0.05 kg CO₂/km, Petrol: 0.21 kg CO₂/km). For pooled rides, emissions are divided by the number of passengers. The calculated CO₂ offset is displayed on a Green Badge on the ride confirmation screen. A Green Points reward system (EV ride: +10 pts, Pooled ride: +5 pts, EV+Pooled: +18 pts; 100 pts = ₹10 fare discount) gamifies sustainable travel choices and encourages repeat eco-friendly bookings.

**Module 7: Unified Safety & Operations Dashboard**
A real-time web interface that consolidates all platform activity into a single operational view: a Leaflet.js map showing live driver markers updating every 30 seconds via Socket.io, a live anomaly alert feed (flagging unresolved route deviations and unusual stops), active ride count, community membership statistics, and a green impact summary (total CO₂ saved, Green Points distributed). Admin users can resolve alerts and communicate with drivers from this dashboard. This unified view replaces the original simple tracking screen, making it the operational control centre for the platform.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 9. Methodology

The development of the Smart Ride-Sharing Platform follows an **Agile Sprint-Based Methodology**, structured into clearly defined two-week sprints. This approach allows iterative development and progressive AI model integration, enabling continuous testing and refinement of the ML components (NLP Chatbot and Silent Operator) throughout the development cycle rather than treating them as a final add-on.

**Phase 1: Requirement Engineering & Technical Stack Selection**

In this initial phase, functional and non-functional requirements were identified based on current ride-sharing gaps and the research gap identified in the literature survey.

- **Tech Stack:** The system will be built using React.js (Vite) for the dynamic frontend with Tailwind CSS, **Python Flask** as the sole backend API server (with Flask-SocketIO for WebSockets — eliminating the need for a separate Node.js server), MongoDB Atlas (NoSQL) to handle flexible data structures for ride logs, GPS time-series, and community profiles, and **Redis** as the task queue broker and GPS data cache for the Celery background worker.
- **Data Acquisition:** The NYC Taxi Trip Dataset (Kaggle, ~1M records) will be used to train the Silent Operator's Isolation Forest model on normal GPS patterns. A custom ride-sharing intent dataset (100+ annotated patterns across 7 intents) will be constructed to train the NLP Chatbot model. Pre-labelled NLP intent sets from Kaggle will supplement the custom dataset.

**Phase 2: System Architecture & Database Design**

- **Micro-Modular Design:** The project is divided into seven independent but interlinked modules (six original + the pre-trip Risk Score module), connected via Flask Blueprints (/api/auth, /api/rides, /api/chat, /api/voice, /api/safety, /api/community, /api/dashboard).
- **Data Modeling:** An E-R diagram maps relationships between five core collections: Users, Rides, Communities, Alerts, and GPS_Logs. The GPS_Logs collection is designed as a time-series store for efficient sequential querying by the anomaly detection pipeline.
- **Security Protocol:** Email domain verification logic (@presidency.edu.in pattern matching) automates community assignment on registration. JWT-based authentication (Flask-JWT-Extended) secures all API endpoints with role-based access control (passenger / driver / admin).

**Phase 3: Iterative Development (Sprints)**

Development is broken into two-week sprints across a 12-week timeline:

- **Sprint 1 (Weeks 1–2):** Project scaffold setup — Flask app factory, all Blueprint stubs, JWT authentication API, MongoDB Atlas connection, Vite + React frontend with login/register pages and Axios instance.
- **Sprint 2 (Weeks 3–4):** Core ride booking CRUD operations — book, cancel, view, list rides via REST API; basic booking UI; MongoDB ride document lifecycle management.
- **Sprint 3 (Weeks 5–6):** AI Chatbot and Voice modules — custom intent dataset creation, TensorFlow/Keras LSTM model training (target ≥85% accuracy), /api/chat endpoint, ChatWidget React component; Web Speech API hook, /api/voice/process endpoint with spaCy entity extraction, VoiceButton component.
- **Sprint 4 (Weeks 7–8):** Silent Operator and Risk Score — NYC Taxi dataset preprocessing, Isolation Forest model training and calibration, GPS ping endpoint, Celery worker with Redis queue, Socket.io alert emission, pre-trip Risk Score computation and display.
- **Sprint 5 (Weeks 9–10):** Verified Communities and Green Options — email domain verification, community join/leave API, in-community reputation scoring, women-only hard filter in matching algorithm; proximity-based pooling algorithm (Haversine), carbon calculator, Green Points system, EV badge UI.
- **Sprint 6 (Weeks 11–12):** Unified Dashboard, integration testing, and deployment — Leaflet.js map with live driver markers, admin alert feed, full Socket.io integration; Pytest backend tests, Jest frontend tests; deployment on Render.com (backend) and Vercel (frontend).

**Phase 4: AI Training & Model Calibration**

Unlike traditional web applications, this project requires a dedicated model training phase before integration:

- **NLP Fine-tuning:** The TensorFlow/Keras LSTM model (Embedding → LSTM(128) → Dropout(0.5) → Dense(softmax)) is trained on the custom intent dataset with Adam optimiser and categorical cross-entropy loss. Training uses EarlyStopping (patience=20) to prevent overfitting. Target: ≥85% validation accuracy. Artefacts saved: model.h5, tokenizer.pkl, label_encoder.pkl.
- **Safety Calibration:** The Isolation Forest model (n_estimators=100, contamination=0.05) is trained on normal NYC Taxi GPS sequences. The decision threshold (−0.15) is calibrated through simulated anomaly injection — inserting synthetic route deviations and unusual stops into test sequences — to minimise false positives (traffic jams classified as normal) while reliably catching true anomalies (actual route deviations).

**Phase 5: Quality Assurance & Integration Testing**

- **Integration Testing:** Verifying the Voice Module transcript pipeline correctly triggers /api/rides/book via the backend booking service when ride intent and entities are extracted.
- **Edge-Case Simulation:** Testing the Women-Only hard filter to confirm the matching algorithm returns no male drivers under any conditions when this preference is active.
- **Anomaly Injection Testing:** Verifying the Silent Operator correctly fires Socket.io alerts when synthetic anomalous GPS sequences are injected during test rides.
- **UAT (User Acceptance Testing):** Validating the Unified Dashboard's real-time map and alert feed via WebSockets (Socket.io) with simulated concurrent rides.

**Phase 6: Deployment & Documentation**

Final deployment on cloud platforms — Flask backend on Render.com (Gunicorn with Eventlet worker), React frontend on Vercel, MongoDB Atlas M0 free cluster — for the project demonstration and submission.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 10. Tools and Technologies

**HARDWARE**

| Component | Specification |
|---|---|
| Processor | Intel i5/i7 or equivalent |
| RAM | 8GB+ |
| Storage | 256GB SSD |

**SOFTWARE**

| Layer | Technology |
|---|---|
| **Client Side** | HTML5, CSS3, JavaScript, React.js (Vite), Tailwind CSS, Leaflet.js |
| **Server Side** | Python Flask, Flask-SocketIO, Flask-JWT-Extended, Celery |
| **AI / ML** | TensorFlow/Keras (NLP chatbot), Scikit-learn Isolation Forest (anomaly detection), spaCy (NER), Web Speech API (voice) |
| **Database** | MongoDB Atlas (NoSQL — users, rides, communities, alerts, GPS logs) |
| **Cache / Queue** | Redis (Celery task broker + GPS position cache) |
| **App Server** | Render.com (backend), Vercel (frontend) |
| **IDE** | VS Code |
| **Version Control** | Git + GitHub |
| **Testing** | Pytest (backend), Jest + React Testing Library (frontend) |

> **Note on tech stack correction:** The original synopsis listed both Python Flask and Node.js as server-side technologies. This revision uses **Python Flask exclusively** as the backend API server. Flask-SocketIO handles all WebSocket (real-time) requirements alongside Flask — a separate Node.js server is unnecessary and would add architectural complexity without benefit. This simplifies deployment, eliminates inter-service communication overhead, and keeps the entire AI/ML stack in a single Python runtime.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 13. Expected Outcomes

The Smart Ride-Sharing Platform will deliver measurable improvements in user experience, safety, and efficiency for urban transportation.

- Achieve **≥85% validation accuracy** in the TensorFlow/Keras NLP chatbot intent classifier, reducing manual support dependency by **70%** and compressing average query response time from minutes to under 2 seconds.
- Demonstrate **proactive ride safety** via the Silent Operator anomaly detection engine — automatically flagging route deviations, unusual stops, and speed violations **without any user action**, representing a qualitative safety improvement unavailable in any commercial platform.
- Introduce the **AI-Driven Ride Risk Score**, a pre-trip passenger safety transparency feature computed from driver GPS anomaly history, ratings, time-of-day, and route zone risk — the first such feature in the ride-sharing domain.
- Increase user trust and retention in safety-sensitive user groups through **domain-verified micro-communities and a hard-filter women-only mode**, targeting 50% higher engagement from female commuters and institutionally affiliated users (students, corporate employees).
- Facilitate **50% estimated cost reduction** for users opting for intelligent ride pooling, while quantifying and displaying per-trip CO₂ savings and rewarding eco-friendly choices through the **Gamified Green Rewards (Green Points)** system.
- Demonstrate a fully integrated, scalable **ML-in-production prototype** combining NLP, speech recognition (multilingual), Scikit-learn anomaly detection, and real-time WebSocket communication — ready for live demonstration at Presidency College and extensible to real-world deployment.

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*

---

## 14. Future Enhancements

- Integrate **LSTM-based demand prediction** to forecast peak-hour ride demand by zone, enabling proactive driver allocation and reducing average passenger wait times.
- Implement **dynamic pricing algorithms using Reinforcement Learning** for fair, real-time surge price adjustments that balance driver incentives with passenger affordability — superseding simplistic surge multipliers.
- Expand **multilingual NLP support** to Kannada, Tamil, and Telugu to widen accessibility across South Indian urban markets.
- Develop **sentiment analysis on chatbot interaction logs** to continuously fine-tune the NLP intent model based on real-world user language patterns and satisfaction signals.
- Add **augmented reality (AR) ride tracking** with live 3D maps and driver-passenger video check-ins for enhanced situational awareness.
- Incorporate **blockchain-based ID verification** for tamper-proof community membership records and immutable ride history — strengthening trust in the verified micro-communities module.
- Expand to **multi-modal transport integration** (city buses, metro connections) with AI route optimisation across vehicle types for complete urban mobility coverage.
- Introduce **federated learning** for the Silent Operator model — allowing the anomaly detection model to improve from GPS data across all rides without centralising raw location data, enhancing both model accuracy and user privacy.

---

**Approval:**

Guide Name & Signature: ___________________________________________

Project Coordinator: ___________________________________________

Head of Department: Dr. Alli.A

---

*MCA Project Synopsis, Presidency College, Kempapura Hebbal, Bangalore-560024.*
