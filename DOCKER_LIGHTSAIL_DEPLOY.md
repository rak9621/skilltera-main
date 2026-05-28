# Docker + AWS Lightsail Deployment

This project is configured to run both services with Docker:
- `frontend` (React + Nginx) on port `80`
- `backend` (Node.js API + Socket.io) on port `5001`

## 1. Local Run

From the project root:

```bash
docker compose up --build -d
```

Verify:
- Frontend: `http://localhost`
- Backend health: `http://localhost:5001/health`

Stop:

```bash
docker compose down
```

## 2. Required Backend Environment

The backend loads env vars from:

`skilltera_backend/.env`

At minimum make sure these are set correctly for production:
- `MONGODB_URI`
- `JWT_ACCESS_SECRET`
- `JWT_REFRESH_SECRET`
- `CLIENT_URL` (your Lightsail domain, for example `https://app.yourdomain.com`)
- AWS/email vars used by your app

## 3. Deploy on AWS Lightsail (Instance)

1. Create a Lightsail Linux instance.
2. SSH into the instance.
3. Install Docker + Docker Compose plugin.
4. Copy this repository to the server.
5. Create/update `skilltera_backend/.env` with production values.
6. Start containers:

```bash
docker compose up --build -d
```

7. Open Lightsail networking:
- HTTP `80`
- HTTPS `443` (if you add TLS via reverse proxy)
- Optional API direct access `5001` (only if needed)

## 4. Domain + TLS (Recommended)

For production, point your domain to the Lightsail static IP and terminate TLS with a reverse proxy (Nginx/Caddy/Traefik) in front of the app.

Then set:
- `CLIENT_URL=https://your-domain`

## 5. Update Deployment

After pulling new code:

```bash
docker compose up --build -d
```
