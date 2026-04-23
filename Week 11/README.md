# Week 11 - JWT Auth + Encrypted Wearable Profile Sync

## What This Project Does

This project is a secure full-stack wearable data portal called **WearSync Secure Portal**.

It allows users to:
- Sign up and log in with email/password.
- Receive short-lived access JWTs for protected API access.
- Use refresh tokens for token rotation without re-login.
- Sync wearable metrics (steps, heart rate, sleep, SpO2, stress).
- Store wearable payloads encrypted in MongoDB using AES-256-GCM.
- Fetch and decrypt the latest synced profile through authenticated APIs.

## Architecture Overview

### High-Level Components

- **Frontend (`frontend/`)**:
   - Static HTML/CSS/JS single-page interface.
   - Handles auth forms, token storage, sync form, and latest profile display.
   - Calls backend APIs at `http://localhost:5000/api`.

- **Backend (`backend/`)**:
   - Node.js + Express REST API.
   - MongoDB via Mongoose for persistence.
   - JWT access token auth middleware.
   - Refresh token issuance, rotation, hash-based validation, and revocation.
   - AES-256-GCM encryption/decryption utility for profile payloads.

- **Database (MongoDB)**:
   - `users` collection for identity/password hash.
   - `refreshtokens` collection for refresh token lifecycle.
   - `wearableprofiles` collection for encrypted profile records.

### Request/Data Flow

```text
[Browser UI]
    |
    | 1) Signup/Login
    v
[Express Auth Routes] ----> [User + RefreshToken Models] ----> [MongoDB]
    |                                  |
    | 2) returns access token + refresh token
    v
[Browser stores tokens in localStorage]
    |
    | 3) Sync Profile (Bearer access token)
    v
[Auth Middleware validates JWT]
    |
    v
[Profile Route encrypts payload (AES-256-GCM)] ---> [WearableProfile Model] ---> [MongoDB]
    |
    | 4) Fetch Latest
    v
[Profile Route reads encrypted record + decrypts] ---> [JSON response to UI]
```

## Backend Internals

### Entry Point

- `backend/src/server.js`
   - Loads env vars (`dotenv/config`).
   - Enables CORS + JSON body parsing.
   - Applies rate limiting on `/api/auth/*`.
   - Registers:
      - `GET /api/health`
      - `POST /api/auth/*`
      - `POST/GET /api/profiles/*`
   - Connects MongoDB and starts server.

### Auth Module

- `backend/src/routes/authRoutes.js`
   - `POST /signup`:
      - Validates input.
      - Hashes password with `bcryptjs` (cost 12).
      - Creates user.
      - Issues access + refresh tokens.
   - `POST /login`:
      - Verifies user and password hash.
      - Issues access + refresh tokens.
   - `POST /refresh`:
      - Verifies refresh JWT + DB token record.
      - Revokes old token.
      - Issues new access token and rotated refresh token.
   - `POST /logout`:
      - Revokes refresh token (idempotent behavior).

### Auth Middleware

- `backend/src/middleware/auth.js`
   - Expects `Authorization: Bearer <jwt>`.
   - Verifies token with `JWT_SECRET`.
   - Injects `req.user = { id, email }` for protected routes.

### Encryption Module

- `backend/src/utils/crypto.js`
   - Uses `aes-256-gcm`.
   - Requires `ENCRYPTION_KEY` as **64-char hex** (32-byte key).
   - On sync:
      - Generates random 12-byte IV.
      - Encrypts JSON payload.
      - Stores `encryptedPayload`, `iv`, and `authTag`.
   - On retrieval:
      - Reconstructs decipher with key + IV + auth tag.
      - Returns parsed JSON object.

### Token Utility

- `backend/src/utils/tokens.js`
   - Access token: signed with `JWT_SECRET`, includes user email + subject.
   - Refresh token: signed with `REFRESH_TOKEN_SECRET` (or fallback), includes unique JTI.
   - Stores SHA-256 hash of refresh token in DB (not plaintext token).
   - Validates expiration, revocation state, and hash match.

## Data Model Summary

- `User`
   - `name`, `email` (unique), `passwordHash`, timestamps.

- `RefreshToken`
   - `user`, `tokenHash`, `jti` (unique), `expiresAt`, `revokedAt`, `rotatedFrom`, timestamps.

- `WearableProfile`
   - `user`, `provider`, `deviceId`, `encryptedPayload`, `iv`, `authTag`, `syncedAt`, timestamps.
   - Indexed by `{ user: 1, syncedAt: -1 }` for fast latest-profile lookup.

## API Endpoints

### Auth

- `POST /api/auth/signup`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`

### Profile (Protected)

- `POST /api/profiles/sync`
- `GET /api/profiles/latest`

### Health

- `GET /api/health`

> Note: `GET /` on backend is not defined, so `http://localhost:5000` returns 404 by design.

## Security Features Implemented

- Password hashing with `bcryptjs`.
- Access JWT verification for protected endpoints.
- Refresh token rotation and revocation model.
- Refresh token hash persistence (SHA-256) in DB.
- Auth route rate limiting (`/api/auth/*`) to reduce brute-force risk.
- AES-256-GCM authenticated encryption for wearable profile payload at rest.

## Setup Instructions

### Prerequisites

- Node.js 18+ recommended.
- MongoDB running locally or accessible via URI.

### Backend Setup

1. Open terminal in `Week 11/backend`.
2. Install dependencies:

    ```bash
    npm install
    ```

3. Create env file from template:

    ```bash
    copy .env.example .env
    ```

4. Configure `.env` values:

    ```env
    PORT=5000
    MONGO_URI=mongodb://localhost:27017/week11_wearable_auth
    JWT_SECRET=<long-random-secret>
    JWT_EXPIRES_IN=2h
    REFRESH_TOKEN_SECRET=<different-long-random-secret>
    REFRESH_TOKEN_EXPIRES_IN=7d
    ENCRYPTION_KEY=<64-char-hex-string>
    ```

5. Start backend:

    ```bash
    npm run dev
    ```

6. Verify health:

    ```bash
    curl http://localhost:5000/api/health
    ```

### Frontend Setup

Option A (quick):
- Open `Week 11/frontend/index.html` directly in browser.

Option B (recommended localhost URL):
1. Open terminal in `Week 11/frontend`.
2. Run:

    ```bash
    python -m http.server 5500
    ```

3. Open `http://localhost:5500`.

## How To Use

1. Create account (Signup) or sign in (Login).
2. Access + refresh tokens are saved to browser local storage.
3. Submit the wearable sync form.
4. Click **Fetch Latest Synced Profile** to read decrypted profile JSON.
5. Click **Logout** to revoke refresh token and clear local tokens.

## Example Wearable Payload

```json
{
   "provider": "Fitbit",
   "deviceId": "DEVICE-7842",
   "profileData": {
      "steps": 9380,
      "heartRate": 78,
      "sleepHours": 6.9,
      "spo2": 97,
      "stress": 42
   }
}
```

## Folder Structure

```text
Week 11/
   README.md
   backend/
      package.json
      src/
         server.js
         config/
            db.js
         middleware/
            auth.js
         models/
            User.js
            RefreshToken.js
            WearableProfile.js
         routes/
            authRoutes.js
            profileRoutes.js
         utils/
            crypto.js
            tokens.js
   frontend/
      index.html
      app.js
      styles.css
```
