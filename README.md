# VAULTIX

VAULTIX is a full-stack secure digital locker for managing encrypted notes and private files. It provides account registration and login, optional TOTP-based two-factor authentication, CSRF protection, rate limiting, object-storage file handling, and a responsive React interface.

## Features

- Secure account registration and login
- JWT authentication with HTTP cookies
- TOTP-based two-factor authentication
- AES-256-GCM encrypted notes
- AES-256-GCM encrypted TOTP secrets
- Document upload, preview, download, and deletion
- S3-compatible object storage
- PostgreSQL-backed user, note, file, and 2FA data
- CSRF protection and request rate limiting
- Responsive landing, home, notes, documents, and profile pages
- Search for stored content

## Tech Stack

### Frontend

- React 19
- Vite 8
- React Router
- Axios
- Oxlint

### Backend

- Node.js
- Express 5
- PostgreSQL (`pg`)
- S3-compatible storage
- JWT and HTTP cookies
- Argon2 password hashing
- OTP and QR-code support

## Project Structure

```text
VAULTIX/
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── db.js
│   └── server.js
└── frontend/
    ├── api/
    ├── public/
    └── src/
        ├── components/
        ├── pages/
        └── services/
```

## Prerequisites

- Node.js 20 or newer
- npm
- PostgreSQL database
- S3-compatible object storage

## Environment Configuration

Create `backend/.env` with the variables below.

```dotenv
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173

DATABASE_URL_POOLED=postgresql://USER:PASSWORD@HOST:5432/DATABASE

JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRES_IN=1d
CSRF_SECRET=replace-with-another-long-random-secret

NOTES_ENCRYPTION_KEY=replace-with-base64-32-byte-key
TOTP_ENCRYPTION_KEY=replace-with-64-character-hex-key

AWS_ENDPOINT_URL_S3=https://your-s3-compatible-endpoint
AWS_REGION=auto
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_BUCKET_NAME=your-bucket
```

Create `frontend/.env` for a local backend:

```dotenv
VITE_API_BASE_URL=http://localhost:5000/api
```

Do not commit either `.env` file.

### Generate Encryption Keys

Generate a 32-byte Base64 notes key:

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

Generate a 32-byte hexadecimal TOTP key:

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Keep existing encryption keys unchanged. Changing them may prevent encrypted notes or TOTP secrets from being decrypted.

## Local Development

Install dependencies and start the backend:

```powershell
cd backend
npm install
npm run dev
```

The API starts on `http://localhost:5000` by default.

In a second terminal, install dependencies and start the frontend:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Available Commands

### Backend

Run from `backend/`:

```powershell
npm start       # Start with Node.js
npm run dev     # Start with nodemon
node test-totp.js
node test-totp-encryption.js
node test-storage.js
```

`test-storage.js` checks access to the configured S3-compatible bucket.

### Frontend

Run from `frontend/`:

```powershell
npm run dev
npm run build
npm run lint
npm run preview
```

## API Overview

The backend exposes routes under `/api`:

| Area | Base route | Authentication |
| --- | --- | --- |
| Registration | `/api/auth/register` | Public |
| Login | `/api/auth/login` | Public |
| Login 2FA verification | `/api/auth/2fa/verify-login` | Public |
| Account 2FA settings | `/api/auth/2fa` | JWT + CSRF |
| CSRF token | `/api/csrf` | Public |
| Notes | `/api/notes` | JWT + CSRF |
| Files | `/api/files` | JWT + CSRF |
| Users | `/api/users` | JWT + CSRF |
| Search | `/api/search` | JWT + CSRF |

Useful status endpoints:

- `GET /` - API status message
- `GET /health` - health check

## Deployment

The frontend includes a Vercel configuration that:

- Rewrites `/api/*` requests to the configured hosted backend
- Supports client-side routing by serving `index.html`

Set `VITE_API_BASE_URL` in the frontend build environment. Set `FRONTEND_URL` on the backend to the deployed frontend origin. Configure the PostgreSQL and S3 environment variables in the backend deployment environment.

For production:

1. Use strong, unique values for `JWT_SECRET`, `CSRF_SECRET`, `NOTES_ENCRYPTION_KEY`, and `TOTP_ENCRYPTION_KEY`.
2. Set `NODE_ENV=production`.
3. Configure HTTPS and an appropriate frontend URL.
4. Keep database and object-storage credentials secret.
5. Back up encryption keys and database data securely.

## Contributors

### [Ayush Sen](https://github.com/Ayushsen83)

- Backend development and database integration
- Object storage and deployment
- Cryptography implementation for database data
- Security configuration

### [siyakatochh](https://github.com/siyakatochh)

- Documents and notes modules
- Design and project logistics
- Debouncing and optimization

### [Samiksha Jha](https://github.com/Samiksha409)

- Home and profile modules
- Testing and API endpoints
- Skeleton layouts

### [Sumit Surana](https://github.com/jain-sumit1008)

- Frontend architecture
- Landing page, login, and registration with authentication
- Desktop and mobile layout management
- UX testing, bug testing, and fixes
