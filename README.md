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
