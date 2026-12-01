# PrepPulse — AI-Powered Mock Interview Platform

PrepPulse is a full-stack **GenAI mock interview SaaS platform** built with the MERN stack. Candidates can sign in with Google, upload their PDF resume, practice personalized **Technical** and **HR** interview rounds using voice interaction and live timers, receive multi-metric AI evaluations, view performance analytics, export PDF reports, and purchase interview credits via Razorpay.

---

## Table of Contents
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Interview Workflow](#interview-workflow)
- [Tech Stack](#tech-stack)
- [Data Models](#data-models)
- [API Endpoints](#api-endpoints)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)

---

## Key Features
- **PDF Resume Intelligence:** Parses uploaded PDF resumes (`pdfjs-dist` + Multer) and extracts structured candidate details (target role, experience, skills, projects).
- **Adaptive Question Generation:** Generates 5 tailored interview questions per session with progressive difficulty (**2 Easy → 2 Medium → 1 Hard**) and per-question time limits (`60s` / `90s` / `120s`).
- **Voice-Assisted Interview Room:** Uses browser **Web Speech API** (`SpeechSynthesis` for AI interviewer voice with avatar video playback, and `webkitSpeechRecognition` for speech-to-text candidate answers) alongside Framer Motion animations.
- **Multi-Metric AI Scoring & Feedback:** Evaluates every response on **Confidence**, **Communication**, and **Correctness** (`0–10` scale), generating concise human-like feedback and an overall session score.
- **Analytics & PDF Reports:** Visualizes question-wise performance using **Recharts** and `react-circular-progressbar`, tracks past interviews in History, and exports downloadable **PDF reports** via `jsPDF` + `jspdf-autotable`.
- **Credit-Based Access & Razorpay Billing:** New users start with `100` free credits (`50` credits per interview session) and can purchase credit packs through **Razorpay** with server-side **HMAC-SHA256** signature verification.
- **Authentication:** **Firebase Google Authentication** paired with **JWT** stored in HTTP-only cookies.

---

## System Architecture

```mermaid
flowchart LR
    User["Candidate Browser"] --> Client["React 19 + Vite Frontend"]
    Client -->|Web Speech API| Voice["Speech-to-Text & Text-to-Speech"]
    Client -->|Google Sign-In| Firebase["Firebase Auth"]
    Client -->|Razorpay Checkout| RzpUI["Razorpay Payment Modal"]
    Client -->|REST API + JWT Cookie| Server["Node.js + Express.js API"]

    subgraph Backend["Backend Services"]
        Server --> AuthMW["JWT Auth Middleware"]
        Server --> Upload["Multer + pdfjs-dist PDF Parser"]
        Server --> InterviewCtrl["Interview & Scoring Engine"]
        Server --> PaymentCtrl["Razorpay Order & HMAC Verification"]
    end

    InterviewCtrl -->|Chat Completions| LLM["LLM API: OpenRouter / Groq"]
    PaymentCtrl -->|Orders API| RzpAPI["Razorpay API"]
    Backend --> MongoDB[("MongoDB: Users, Interviews, Payments")]
```

---

## Interview Workflow
1. **Setup (`Step1SetUp`):** User authenticates via Google, optionally uploads a PDF resume (parsed on the backend and auto-deleted from temp storage after extraction), and selects **Role**, **Experience**, and **Mode** (`Technical` or `HR`). Deducts `50` credits and creates a 5-question interview session.
2. **Live Mock Interview (`Step2Interview`):** AI interviewer speaks each question with synchronized avatar playback (`male-ai.mp4` / `female-ai.mp4`), activates the microphone for spoken answers, enforces the per-question timer, and submits answers for real-time AI scoring.
3. **Report & History (`Step3Report`):** Aggregates average Confidence, Communication, Correctness, and Final Score, renders question-wise area charts, saves the completed session to History, and provides a one-click PDF report download.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS v4, Redux Toolkit, React Router v7, Framer Motion (`motion`), Recharts, jsPDF, `jspdf-autotable`, `react-circular-progressbar`, Axios |
| **Backend** | Node.js, Express 5, MongoDB, Mongoose, JWT (`jsonwebtoken`), `cookie-parser`, Multer, `pdfjs-dist`, Axios, Crypto |
| **Auth & Payments** | Firebase Google Authentication, Razorpay Checkout & Orders API |
| **AI Inference** | OpenRouter API / Groq API (OpenAI-compatible Chat Completions) |

---

## Data Models

| Model | Key Fields |
| :--- | :--- |
| **`User`** | `name`, `email`, `credits` (default: `100`), timestamps |
| **`Interview`** | `userId` (ref `User`), `role`, `experience`, `mode` (`HR` \| `Technical`), `resumeText`, `questions[]` (`question`, `difficulty`, `timeLimit`, `answer`, `feedback`, `score`, `confidence`, `communication`, `correctness`), `finalScore`, `status` (`Incompleted` \| `completed`) |
| **`Payment`** | `userId` (ref `User`), `planId`, `amount`, `credits`, `razorpayOrderId`, `razorpayPaymentId`, `status` (`created` \| `paid` \| `failed`) |

---

## API Endpoints

### Auth & User
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/google` | Public | Verifies/creates user from Google profile and sets JWT cookie |
| `GET` | `/api/auth/logout` | Public | Clears JWT session cookie |
| `GET` | `/api/user/current-user` | Protected | Returns authenticated user profile and credit balance |

### Interviews
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/interview/resume` | Protected | Uploads PDF (`resume`), extracts text via `pdfjs-dist`, returns structured AI summary |
| `POST` | `/api/interview/generate-questions` | Protected | Deducts `50` credits and generates 5 progressive questions |
| `POST` | `/api/interview/submit-answer` | Protected | Evaluates candidate answer for score, metrics, and feedback |
| `POST` | `/api/interview/finish` | Protected | Finalizes session, computes average scores, marks `completed` |
| `GET` | `/api/interview/get-interview` | Protected | Lists user's interview history |
| `GET` | `/api/interview/report/:id` | Protected | Fetches detailed report metrics for a specific interview |

### Payments
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/payment/order` | Protected | Creates a Razorpay order and pending `Payment` record |
| `POST` | `/api/payment/verify` | Protected | Validates Razorpay HMAC-SHA256 signature and credits user account |

---

## Project Structure

```text
prep_pulse/
├── client/
│   ├── public/
│   └── src/
│       ├── assets/             # Images & AI interviewer videos
│       ├── components/         # Navbar, Footer, AuthModel, Timer, Step1–Step3
│       ├── pages/              # Home, Auth, InterviewPage, InterviewHistory, InterviewReport, Pricing
│       ├── redux/              # Redux store & userSlice
│       ├── utils/              # Firebase client configuration
│       └── App.jsx             # Routes & initial user session fetch
├── server/
│   ├── config/                 # MongoDB connection & JWT token helper
│   ├── controllers/            # Auth, User, Interview, Payment logic
│   ├── middlewares/            # JWT auth guard (isAuth) & Multer upload config
│   ├── models/                 # Mongoose schemas (User, Interview, Payment)
│   ├── public/                 # Temporary PDF upload directory
│   ├── routes/                 # Express route modules
│   ├── services/               # LLM API service & Razorpay client
│   └── index.js                # Express app entry point
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- MongoDB database (local or MongoDB Atlas)
- Firebase project (Google Sign-In enabled)
- OpenRouter or Groq API key
- Razorpay test/live keys

### 1. Clone the Repository
```bash
git clone https://github.com/deepanshu160105/prep_pulse.git
cd prep_pulse
```

### 2. Configure Environment Variables

Create `server/.env`:
```env
PORT=8000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
OPENROUTER_API_KEY=your_llm_api_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```
*(Note: `client/src/App.jsx` points `ServerUrl` to `http://localhost:8000` by default, and `server/index.js` allows CORS from `http://localhost:5173`.)*

Create `client/.env`:
```env
VITE_FIREBASE_APIKEY=your_firebase_api_key
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

### 3. Install Dependencies & Run Locally

**Backend:**
```bash
cd server
npm install
npm run dev
```

**Frontend (new terminal):**
```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.
