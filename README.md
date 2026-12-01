# PrepPulse — AI-Powered Mock Interview Platform

A full-stack GenAI mock interview SaaS platform where candidates upload their resume (PDF), practice tailored Technical and HR interview rounds via voice or text, receive multi-metric AI scoring and feedback, export PDF performance reports, and purchase interview credits via Razorpay.

## Key Features
- **PDF Resume Parsing:** Extracts role, experience, projects, and skills from uploaded PDF resumes (`pdfjs-dist` + Multer) to generate personalized questions with an Easy → Medium → Hard progression.
- **Voice-Assisted Mock Interviews:** Interactive timed rounds powered by the Web Speech API (text-to-speech & speech-to-text) and smooth Framer Motion animations.
- **AI Evaluation & Analytics:** Evaluates answers across **Confidence**, **Communication**, and **Correctness** with actionable feedback, Recharts analytics dashboards, and downloadable PDF performance reports (`jsPDF`).
- **Authentication & Credit Billing:** Firebase Google Authentication with JWT HTTP-only cookie sessions, credit-based interview access, and Razorpay checkout with HMAC-SHA256 payment signature verification.

## Tech Stack
- **Frontend:** React.js, Vite, Tailwind CSS, Redux Toolkit, Framer Motion (`motion`), Recharts, jsPDF, Firebase Auth
- **Backend:** Node.js, Express.js, MongoDB (Mongoose), JWT, Multer, `pdfjs-dist`, Razorpay
- **AI Inference:** OpenRouter / Groq LLM API

## Project Structure
```text
├── client/          # React + Vite frontend
└── server/          # Express + MongoDB backend API
```

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/deepanshu160105/prep_pulse.git
cd prep_pulse
```

### 2. Configure environment variables
Create `server/.env`:
```env
PORT=6000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
OPENROUTER_API_KEY=your_api_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Create `client/.env`:
```env
VITE_FIREBASE_APIKEY=your_firebase_api_key
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

### 3. Install dependencies & run locally
**Backend:**
```bash
cd server
npm install
npm run dev
```

**Frontend:**
```bash
cd client
npm install
npm run dev
```
