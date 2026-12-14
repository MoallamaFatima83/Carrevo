# Carrevo — AI & Local Career, Course & Skill Guidance Platform

Carrevo is a complete career and skill guidance conversational website designed for students, beginners, job seekers, and career changers. It provides personalized career matching, step-by-step learning roadmaps with progress tracking, beginner-to-advanced course tutorials with working code examples, resume guidance, interview preparation, and voice support.

---

## 🌟 Key Features

1. **Dual-Mode Chatbot Architecture**:
   - **Mode A (Zero API Keys Required)**: Works 100% locally out of the box using a local educational Knowledge Engine, intent classifier, skill extractor, and career matching algorithm.
   - **Mode B (Optional AI Integration)**: Uses Google Gemini (`gemini-3.5-flash-lite`) when configured in `.env`, with live web grounding through `gemini_google_search`, and automatically falls back to the local engine if the provider is unavailable.
2. **Comprehensive Course Knowledge System**:
   - Covers 12 educational categories: Programming Languages (Python, Java, C, C++, JavaScript, TypeScript), Web Development (HTML5, CSS3, React, Node.js), Databases (SQL, PostgreSQL), Computer Science & IT (DSA, Cybersecurity), AI & Emerging Tech (Machine Learning, Generative AI), Data & Analytics, UI/UX Design, Soft Skills, and more.
   - Includes beginner, intermediate, and advanced topics, syntax patterns, working code examples, exercises, and interview questions.
3. **Interactive Learning Roadmaps & Progress Tracking**:
   - Step-by-step milestone roadmaps for target careers.
   - Users can update step progress (`Not Started`, `In Progress`, `Completed`), which is saved permanently in PostgreSQL.
4. **Professional, Modern User Interface**:
   - Clean navy and violet theme comfortable for long study sessions.
   - Modern login and registration pages with password visibility toggles and form validation.
   - Collapsible sidebar with New Chat, Quick Tools, chat history, and user profile logout.
   - Bot messages support Markdown rendering, formatted code blocks with "Copy Code" buttons, and "Copy Response" buttons.
5. **Voice Input & Spoken Output**:
   - Speech-to-Text with animated microphone recording indicator.
   - Text-to-Speech toggle with mute/unmute control.
6. **Robust Authentication & Security**:
   - Secure password hashing with scrypt.
   - User-scoped chat history in PostgreSQL with token-based session revocation on logout.

---

## 🚀 How to Run Carrevo on Windows

### Normal Daily Usage (One Click)
1. Double-click **`START_CARREVO.bat`** in the project root.
2. Your web browser will automatically open **`http://127.0.0.1:5000`**.
3. Log in or create an account to start chatting with Carrevo.
4. When finished, double-click **`STOP_CARREVO.bat`** to safely stop the server.

---

## ⚙️ Initial Setup (If moving to a new laptop or fresh install)

1. Ensure **PostgreSQL** is installed and the service is running.
2. Double-click **`SETUP_CARREVO.bat`**.
   - Verifies Python 3 and PostgreSQL connectivity.
   - Sets up the virtual environment (`backend\venv`).
   - Verifies all dependencies.
   - Initializes database tables safely without modifying existing records.

---

## ☁️ Deploying to Vercel

The repository root `app.py` entry point exposes the Flask application to Vercel's Python framework runtime. `vercel.json` explicitly selects the Flask preset.

- Flask handles `/api/*` routes and serves the existing HTML, CSS, and JavaScript from `frontend/`.
- Configure the database and Gemini variables in the Vercel project environment, not in a committed `.env` file.
- Use an externally hosted PostgreSQL database for production. Vercel serverless functions do not preserve local PostgreSQL or local disk state.
- `backend/venv`, test directories, backups, caches, documentation, and `backend/.env` are excluded from deployment by `.vercelignore`.
- The existing local and Windows startup files remain for local development.

Required Vercel environment variables:

```env
DB_HOST=
DB_PORT=5432
DB_NAME=carrevo
DB_USER=
DB_PASSWORD=
JWT_SECRET=
AI_PROVIDER=gemini
AI_ENABLED=true
GEMINI_API_KEY=
GEMINI_MODEL=gemini-3.5-flash-lite
```

---

## 🔑 How to Use Without an API Key vs. Adding an API Key

### Mode A: Without an API Key (Default)
Carrevo starts in **Local Mode** automatically. You do **not** need any API key to use Carrevo. All courses, roadmaps, career recommendations, quizzes, chat history, and voice features function locally.

### Mode B: Enabling Gemini AI and Live Search
Configure the Gemini provider for text chat and live web grounding:
1. Open `backend/.env` in any text editor.
2. Configure Gemini:
   ```env
   AI_PROVIDER=gemini
   AI_ENABLED=true
   GEMINI_API_KEY=your_gemini_api_key_here
   GEMINI_MODEL=gemini-3.5-flash-lite
   ```
3. Save the file and restart Carrevo via `START_CARREVO.bat`.
4. If the Gemini API key is missing or unavailable, Carrevo automatically falls back to Local Mode. Live search is provided through Gemini Google Search grounding when configured.

---

## 🧪 Running Automated Tests

To run all automated test suites at any time from the project root in PowerShell or Command Prompt:

```powershell
.\backend\venv\Scripts\python.exe -m pytest tests -v
```

The test suites in `tests/` and `backend/tests/` cover database-backed integration, authentication, chat history, API behavior, quiz and feature routes, and Gemini provider configuration. Some test suites contain historical Groq mocks or checks that remain separate from the current Gemini configuration. See `docs/TEST_REPORT.md` for the testing log.

---

## 📂 Project Structure

```
carrevo_website-3/
├── SETUP_CARREVO.bat             # One-click Windows environment setup
├── START_CARREVO.bat             # One-click launcher (starts Waitress & opens browser)
├── STOP_CARREVO.bat              # Safe process stopper
├── .gitignore                    # Git ignore rules (protects .env and secrets)
├── .vercelignore                 # Excludes local environments, secrets and test artifacts
├── vercel.json                   # Vercel API and frontend routing
├── requirements.txt              # Root Python dependencies for Vercel
├── api/
│   └── index.py                  # Vercel serverless entry point for Flask
├── docs/
│   ├── README.md                 # Project documentation
│   └── TEST_REPORT.md            # Comprehensive testing report
├── tests/
│   ├── test_carrevo_complete.py  # Platform & knowledge engine tests
│   ├── test_auth_postgres.py     # PostgreSQL auth integration tests
│   └── test_groq_voice_stability.py # Provider/voice stability and legacy Groq mock tests
├── backend/
│   ├── app.py                    # Flask application, Waitress WSGI & API routes
│   ├── ai_engine.py              # Gemini and legacy-provider AI integrations
│   ├── web_search.py             # Live search provider routing
│   ├── auth.py                   # Password hashing (scrypt) & JWT access/refresh tokens
│   ├── db.py                     # PostgreSQL connection & query helpers
│   ├── init_db.py                # Safe database table initialization script
│   ├── database.sql              # SQL schema & initial career paths
│   ├── requirements.txt          # Python dependencies
│   ├── .env                      # Private configuration (never commit)
│   ├── .env.example              # Environment configuration template
│   └── knowledge/                # Local Educational & Career Knowledge Base
└── frontend/
    ├── index.html                # Main chatbot interface
    ├── login.html                # Login page
    ├── register.html             # Registration page
    ├── css/
    │   └── style.css             # Navy/violet design system
    └── js/
        ├── auth.js               # Shared auth, refresh & API fetch helpers
        ├── script.js             # Chat controller, roadmaps, MediaRecorder & SpeechSynthesis
        └── quiz.js               # Interactive MCQ quiz module
```
