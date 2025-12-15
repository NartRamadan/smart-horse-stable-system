# Smart Horse Stable System

IoT system for monitoring horse stables with ESP32, Node.js backend and React frontend

## Overview

This project consists of three main components:

1. **Arduino/ESP32 (Firmware)**
   - C++ code for ESP32 DevKit
   - Sensors: DHT22, Flow Sensor, MQ-137
   - Communication: WiFi + MQTT

2. **Backend Server**
   - Node.js + Express
   - Database: MySQL 8.0
   - Message Queue: MQTT Broker
   - Cache: Redis
   - Container: Docker + Docker Compose
   - Authentication: JWT

3. **Frontend**
   - Web: React + TypeScript
   - Mobile: React Native (optional first phase)
   - Charts: Chart.js / Recharts
   - Styling: Tailwind CSS

## Directory Structure

```
smart-horse-stable-system/
├── .github/              # GitHub Actions and CI/CD configurations
├── arduino/              # Firmware code for ESP32
│   ├── main/             # Main code
│   └── libraries/        # External and custom libraries
├── backend/              # Node.js server
│   ├── src/              # Source code
│   ├── tests/            # Unit and integration tests
│   └── docker/           # Docker-related files
├── frontend/             # React application
│   ├── public/           # Static files
│   ├── src/              # Source code
│   └── docker/           # Docker-related files
├── database/             # Schema and sample data files
│   ├── migrations/       # Database migration files
│   └── seeds/            # Seed data files
└── docker/               # Central Docker files
```

## Getting Started

*Instructions will be added soon*

## Technologies

- Database: MySQL 8.0
- MQTT Broker: Mosquitto
- Node version: 20+
- Package manager: npm
- Port conventions:
  - Frontend: 3000
  - Backend: 5000
  - MySQL: 3306
  - Redis: 6379
  - MQTT: 1883
