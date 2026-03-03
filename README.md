# mvis
# MVIS Web App (Frontend)

A responsive **Vue 3 + Vuetify** web dashboard used to view and manage **train inspection / MVIS** data.  
The app connects to a **Django REST API** to support authentication, train details, defect tracking, alerts, and reporting.

## Features

- **Authentication**
  - Login / logout
  - Protected routes (dashboard pages require sign-in)

- **Dashboard**
  - Clean UI built with Vuetify
  - Global notifications (snackbars)

- **Trains**
  - View trains and related details
  - Train summary and wagon information (API-driven)

- **Defects**
  - List and view defect details
  - Update feedback / remarks / field report information
  - Upload/download attachments linked to defects
  - Delete defects (if permitted)

- **Alerts**
  - View alerts and unacknowledged alerts
  - Acknowledge alerts

- **Reports**
  - Consolidated report view
  - Summary report view

## Tech Stack

- **Frontend:** Vue 3, Vuetify 3, Pinia, Vue Router  
- **HTTP Client:** Axios (with centralized client + endpoints)
- **Backend (external):** Django REST API

## Project Setup

### 1) Prerequisites
- Node.js (recommended: latest LTS)
- pnpm (recommended)  
  Install pnpm:
  ```bash
  npm install -g pnpm
  
### 2) Install dependencies
pnpm install

### 3) Configure environment variables
cp .env.example .env
# Django backend base URL (must include /api)
VUE_APP_DJANGO_BACKEND=http://127.0.0.1:8000/api

# Optional (only if your backend requires these for a default login flow)
VUE_APP_APP_USERNAME=<your_username>
VUE_APP_APP_PASSWORD=<your_password>

# Optional MQTT/WebSocket config (if used in your deployment)
VUE_APP_MQTT_BROKER_IP=127.0.0.1
VUE_APP_MQTT_BROKER_PORT=9001
VUE_APP_WS_PROTOCOL=ws
### Development
pnpm serve

### App will run at:
http://localhost:8080

### Bash build
pnpm build

### Lint
pnpm lint
