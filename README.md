# Lyftr AI – Backend Assignment  
### Containerized Webhook API

---

## 📌 Overview
This project implements a **production-style backend service** using **FastAPI** to ingest WhatsApp-like webhook messages with:

- HMAC-based signature verification  
- Exactly-once (idempotent) message ingestion  
- Pagination and filtering APIs  
- Basic analytics and metrics  
- Health checks and structured logging  

The application is fully **containerized using Docker Compose** and uses **SQLite** for persistence.

---

## 🛠 Tech Stack
- **Language:** Python 3.11  
- **Framework:** FastAPI  
- **Database:** SQLite  
- **ORM:** SQLAlchemy (Async)  
- **Containerization:** Docker & Docker Compose  

---

## ✅ Features Implemented
- `POST /webhook` with HMAC-SHA256 signature validation  
- Idempotent message ingestion (unique `message_id`)  
- `GET /messages` with pagination & filters  
- `GET /stats` for message analytics  
- Health probes: `/health/live`, `/health/ready`  
- Prometheus-style `/metrics` endpoint  
- Structured JSON logging (one log per request)  
- Environment-based configuration (12-factor style)  

---

## 🔐 Environment Variables

| Variable | Description |
|--------|------------|
| `WEBHOOK_SECRET` | Secret key for validating webhook signatures |
| `DATABASE_URL` | SQLite database connection URL |
| `LOG_LEVEL` | Logging level (default: INFO) |

Example:
```env
WEBHOOK_SECRET=mysecretkey123
DATABASE_URL=sqlite+aiosqlite:////data/app.db
LOG_LEVEL=INFO

📂 Project Structure

.
├── app/
│   ├── main.py        # FastAPI app & routes
│   ├── config.py      # Environment configuration
│   ├── models.py      # Pydantic validation models
│   └── storage.py     # Database models & async session
├── data/              # SQLite DB (Docker volume)
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── requirements.txt
├── tester.py          # Helper to generate HMAC signatures
└── README.md

▶️ How to Run (Docker)

1️⃣ Build & Start the Application

docker compose up --build

The API will be available at:

[text](http://localhost:8000)

2️⃣ Health Checks

GET /health/live
GET /health/ready

Both endpoints should return 200 OK when the service is healthy.

📩 Webhook API

POST /webhook

Ingests inbound messages exactly once.

Headers
Content-Type: application/json
X-Signature: <HMAC-SHA256 of raw request body>

Sample Payload

{
  "message_id": "m1",
  "from": "+919876543210",
  "to": "+14155550100",
  "ts": "2025-01-15T10:00:00Z",
  "text": "Hello"
}

Behavior

❌ Invalid signature → 401

❌ Invalid payload → 422

✅ First valid request → 200

🔁 Duplicate message_id → 200 (idempotent)

📜 Messages API
GET /messages

Supports pagination and filters.

Query Parameters

limit (default: 50, max: 100)

offset (default: 0)

from

since

q (free-text search)

Response

{
  "data": [],
  "total": 1,
  "limit": 50,
  "offset": 0
}

📊 Stats API

GET /stats

Provides message-level analytics.

{
  "total_messages": 1,
  "senders_count": 1,
  "messages_per_sender": [
    { "from": "+919876543210", "count": 1 }
  ],
  "first_message_ts": "2025-01
  -15T10:00:00Z",
  "last_message_ts": "2025-01-15T10:00:00Z"
}

📈 Metrics

GET /metrics

Exposes Prometheus-style metrics including:

http_requests_total

webhook_requests_total

request_latency_ms_bucket

🧠 Design Decisions

Idempotency: Enforced using SQLite primary key on message_id

Signature Validation: Uses raw request body bytes to match evaluator script

Async SQLAlchemy: Clean and scalable DB interaction

Structured Logging: JSON logs for observability

Dockerized Setup: Ensures reproducible evaluation environment

🧪 Setup Used

Visual Studio Code

Docker Desktop

ChatGPT (for guidance and validation)

👤 Author
Ekansh Narayan Mishra