# Real-time Attack Monitoring – Capstone Project

This project is a modular real-time attack monitoring built using three main components:

1. **ML Attack Detection Service** – Machine learning backend for classifying traffic  
2. **Dashboard** – Frontend for visualization and monitoring  
3. **OJS Attack Detection + Traffic Extractor** – Log-based detection and traffic processing  

Each component runs independently using Docker.

---

## Architecture Overview

- **ML-Attack-Detection**  
  Handles traffic classification using trained ML models  

- **Dashboard**  
  Displays detection results via API integration  

- **OJS-Attack-Detection-Based-on-Log**  
  Processes logs and extracts traffic using a custom extractor  

---

## Prerequisites

Make sure your system has:

- Docker  
- Docker Compose (v2+)  
- Git  

---

## Installation Steps

### 1. Clone and Run ML Attack Detection

```bash
cd ~
git clone https://github.com/ManutKataPakEko/ML-Attack-Detection
cd ML-Attack-Detection
```

Copy environment configuration:

```bash
cp .env.example .env
```

Edit the `.env` file:

```bash
nano .env
```

Adjust:
- Database configuration  
- Service ports  
- Logging levels  
- Any ML-specific settings  

Start the service:

```bash
docker compose up -d
```

---

### 2. Clone and Run Dashboard

```bash
cd ~
git clone https://github.com/ManutKataPakEko/dashboard
cd dashboard
```

Fix the environment file:

```bash
cp .env .example
```

Edit configuration:

```bash
nano .env
```

Update:
- API URL (point to ML service)

```bash
nano docker-compose.yml
```

Run the dashboard:

```bash
docker compose up -d
```

---

### 3. Clone and Run Log-Based Detection System

```bash
cd ~
git clone https://github.com/ManutKataPakEko/OJS-Attack-Detection-Based-on-Log
cd OJS-Attack-Detection-Based-on-Log
```

Clone the traffic extractor:

```bash
git clone https://github.com/ManutKataPakEko/traffic-extractor
```

Rename it to match expected structure:

```bash
mv traffic-extractor extractor
```

Setup environment:

```bash
cp .env.example .env
nano .env
```

Configure:
- Credentials  
- Log paths  
- Integration settings  

Start the service:

```bash
docker compose up -d
```

---

## Running the System

Once all services are up:

- ML backend runs independently  
- Log-based detector processes incoming logs  
- Dashboard visualizes results via API  

Access the dashboard via the configured port in your `.env`.

---

## Notes

- Services are loosely coupled, so misconfiguration in one will break things quietly  
- Pay attention to API URLs and ports  
- Use logs to debug:

```bash
docker compose logs -f
```

---

## Troubleshooting

**Containers not starting**
- Check `.env` values  
- Verify ports are not in use  

**Dashboard shows nothing**
- API URL is probably incorrect  

**Extractor not working**
- Folder name must be exactly `extractor`  

---

## Future Improvements

- Centralized configuration  
- Automated setup script  
- Health checks between services  
