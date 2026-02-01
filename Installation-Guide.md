# Installation Guide

## Standalone (local dev)

### 1) Backend + Portal
```bash
cd Backend
npm install
npm run dev:backend
npm run dev:portal
```
- Backend: http://localhost:3001
- Portal: http://localhost:3000

### 2) Example App Server
```bash
cd Example-App-Server
npm install
npm run dev
```

### 3) Android components
```bash
cd Android-Service
./gradlew assembleDebug

cd Android-SDK
./gradlew assembleRelease

cd Android-Example-App
./gradlew assembleDebug
```

## Docker Compose

### 1) Configure
- Set `UA_CONFIG_PATH` to `/app/config.yaml` in compose.
- Mount `config.yaml` and `root/*.pem` into `/app`.

### 2) Run
```bash
cd Backend
docker-compose up --build
```

## Postgres / Prisma
```bash
cd Backend/apps/backend
DATABASE_URL="postgresql://ua:ua@localhost:5432/ua" npx prisma migrate dev
```

## Root Certs
See [Root-Cert-Generation](Root-Cert-Generation).
