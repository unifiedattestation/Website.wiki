# Setup & Running

This page is kept short. For full installation steps, see [Installation-Guide](Installation-Guide).

## Backend + Portal
```
cd Backend
npm install
npm run dev:backend
npm run dev:portal
```

## Example App Server
```
cd Example-App-Server
npm install
npm run dev
```

## Android Service + SDK
- Build and install `Android-Service` as a privileged system app.
- Build and include `Android-SDK` in apps.

## Database
Run Prisma migrations from `Backend/apps/backend` with `DATABASE_URL` set.
