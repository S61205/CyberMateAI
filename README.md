# CyberMate AI

**Your Personal Multilingual Digital Safety Assistant**

CyberMate AI is a React and Express web application for reviewing suspicious messages and learning safer next steps. It supports English, Tamil and Tanglish guidance for SMS, WhatsApp, email, job offers, payment messages and other text.

## Technology

- React 18, Vite, JavaScript ES modules
- Tailwind CSS utility classes, Framer Motion, Lucide React, Recharts
- Node.js, Express, Mongoose and MongoDB
- Google Gemini API, JWT and bcryptjs
- Helmet, CORS and Express rate limiting

## Requirements

- Node.js 20.19 or newer and npm (required by the patched Mongoose 9 dependency)
- MongoDB local instance or MongoDB Atlas database
- Google Gemini API key

## Configure and run

### Backend

In PowerShell:

```powershell
cd backend
npm install
Copy-Item .env.example .env
```

Edit `backend/.env` locally. Set a MongoDB connection URI, a randomly generated `JWT_SECRET` of at least 32 characters, and a real `GEMINI_API_KEY`. The Gemini key must only be stored on the backend. The example defaults the model to `gemini-3.5-flash-lite` and the frontend origin to `http://localhost:5173`.

```powershell
npm run dev
```

The API listens on `http://localhost:5000`; check `http://localhost:5000/api/health`.

### Frontend

In a second terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
npm run dev
```

The Vite development server is at `http://localhost:5173`. `VITE_API_URL` defaults to `http://localhost:5000/api`.

### Production build

```powershell
cd frontend
npm run build
```

Run the backend in production with `npm start` from `backend`. Configure the production `CLIENT_URL`, `MONGODB_URI`, `JWT_SECRET`, `GEMINI_API_KEY` and `VITE_API_URL` in the hosting providers' environment settings; never commit `.env` files or secrets.

## Features

- Responsive landing page, signup, login, protected dashboard, scanner, separate result view, history and profile
- Hashed passwords, seven-day JWTs, protected endpoints and per-account analysis ownership
- Gemini-backed analysis with language and category validation and readable service errors
- Saved message, language, category, concern estimate, warning signs and safety steps
- Searchable analysis history with per-record delete
- Dashboard totals and concern chart based on saved MongoDB records
- API request limits, authentication-attempt limits, secure HTTP headers and JSON body size limits

## API

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| `GET` | `/api/health` | No | API health check |
| `POST` | `/api/auth/signup` | No | Create an account |
| `POST` | `/api/auth/login` | No | Sign in |
| `GET` | `/api/auth/me` | Bearer token | Get current account |
| `POST` | `/api/analysis` | Bearer token | Analyze and save a message |
| `GET` | `/api/analysis/history` | Bearer token | Get current account's analyses |
| `DELETE` | `/api/analysis/:id` | Bearer token | Delete an owned analysis |
| `GET` | `/api/dashboard/stats` | Bearer token | Get current account's database statistics |

## Data and privacy

MongoDB stores users in `users` and analyses in `analyses`. Passwords are bcrypt-hashed. Each analysis query is scoped to the authenticated user's ID; one account cannot read or delete another account's records. Messages submitted for scanning are sent to the configured Gemini service and saved to the user's history.

## Demo walkthrough

1. Start MongoDB, the backend and the frontend.
2. Create an account and sign in.
3. Open **Message scanner**, paste an example message, then choose the response language and message category.
4. Review the concern estimate, warning signs and safety steps; copy the result if needed.
5. Show the database-backed dashboard, search/delete in history, and the account profile.
6. Sign out to demonstrate the protected session ending.

## Safety limitations

CyberMate AI is an awareness assistant, not a certified fraud detector. AI guidance can be mistaken and cannot verify a sender, link, identity, payment or offer. A Low concern result does **not** mean a message is safe. Verify through official channels and never share OTPs, passwords, PINs or banking credentials. Analysis is unavailable until a valid Gemini API key is configured; the API does not substitute a fabricated result.
