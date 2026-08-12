# 🚀 Buyhatke Prospecting Platform: The Complete Blueprint

Welcome to the **Buyhatke Prospecting Platform** — an AI-driven, high-speed sales intelligence and prospect discovery engine. This platform automates the tedious processes of B2B prospecting: disambiguating target companies, retrieving high-quality real-time web signals, extracting active key decision-makers (specifically for advertising and marketing partnerships), and drafting highly personalized email and LinkedIn outreach materials.

This document serves as the absolute source of truth for the project. Every technology, bottleneck, logic calculation, and pipeline step is broken down below.

---

## 🎯 1. What is this Project & Why was it built?

### **What is it?**
It is a dual-stack (React + Express) web application. Users input a generic company brand name (e.g., "boAt", "Apple"). Within 15 seconds, the platform resolves the actual corporate entity, researches their recent news and web presence, extracts their current Marketing / Partnership leadership, and writes ready-to-send outreach emails.

### **Why was it built?**
Sales and marketing teams spend hours manually:
1. Googling a company to find their official website.
2. Searching LinkedIn for current executives (while filtering out former employees).
3. Reading recent news to find a "hook" or angle.
4. Drafting an email.
**This platform collapses hours of manual research and copywriting into a single <15 second API call.**

---

## 🏗️ 2. Technology Stack & "The Why"

The platform utilizes a modern web stack engineered for fast asynchronous operations, premium UI, and robust AI integrations.

### **Frontend Client (Vite + React 18)**
* **Language:** TypeScript for type-safe components.
* **Styling (Tailwind CSS + Glassmorphism):** Tailwind is used for rapid, utility-first styling. We specifically use a custom Glassmorphism token set to deliver a premium, modern, "wow" factor dashboard.
* **State Management (React Context):** Context API (`SearchContext.tsx`) handles global query states, loading transitions, and search result distribution without prop-drilling.
* **Animations (Framer Motion):** Smooth micro-interactions, layout transitions, and hover effects.
* **HTTP Client:** Axios for querying backend endpoints.
* **UI Components:** Radix UI / Shadcn primitives combined with Lucide React icons.

### **Backend API Server (Node.js + Express)**
* **Language:** TypeScript for type safety across services and DB schemas.
* **Web Framework:** Express. Light, flexible, and handles parallel asynchronous workflows beautifully.
* **Validation:** Zod is used to validate environment variables securely at boot.
* **Engine:** `tsx watch` for active server reload and ESM-compatible execution.

### **Databases & AI**
* **Database (Supabase / PostgreSQL):** 
  * *Why?* We need lightning-fast relational data storage for caching searches. If a user searches "boAt" twice, Supabase returns the cached JSON instantly, bypassing API costs and latency.
* **AI Model (Google Gemini 3.5 Flash-lite):** 
  * *Why?* `flash-lite` provides unparalleled speed for LLM calls, native JSON output formatting, and cost-efficient entity extraction.
* **Search Engine (Tavily Search API):** 
  * *Why?* Unlike Google Custom Search which returns messy HTML, Tavily is engineered specifically for LLMs. It returns clean snippets with content and URLs perfectly primed for AI RAG (Retrieval-Augmented Generation).

---

## ⚙️ 3. The Search Pipeline: How it Works

When a user searches for a company (e.g. `boAt`), an intense synchronous pipeline kicks off. 

### **Step 1: Query Disambiguation (Gemini)**
* **What:** Expands generic names into highly targeted search queries.
* **How:** The raw string is sent to Gemini, which returns exactly 4 precise search queries (e.g. `["boAt Lifestyle official website", "boAt Lifestyle current CMO LinkedIn...", ...]`).

### **Step 2: Web Signal Ingestion (Tavily)**
* **What:** Fetch real-time web context.
* **How:** 4 parallel HTTP `POST` requests are fired to Tavily. The engine returns structured snippets (URLs + text content).

### **Step 3: Joint Profiling & Contact Extraction (Gemini)**
* **What:** Extract structured company data and current leadership.
* **How:** Gemini analyzes the Tavily snippets. It strictly filters out former employees and extracts active CMOs, Brand Leads, and Directors. 

### **Step 4: Contact Link Refinement (Fallback Logic)**
* **What:** Ensures all LinkedIn buttons work.
* **How:** If Tavily didn't return a direct profile URL for a contact, the backend dynamically constructs a pre-filled LinkedIn search query link based on the Name and Company.

### **Step 5: Copywriting Outreach Drafts (Gemini)**
* **What:** Draft emails and LinkedIn messages.
* **How:** Using the company profile and contact names, Gemini drafts a personalized email (subject and body) and a highly concise LinkedIn intro (under 300 characters).

### **Step 6: Caching & Delivery (Supabase)**
* **What:** Saves the results for instant future retrieval.
* **How:** Asynchronously writes the company data, extracted contacts, and search history to Supabase PostgreSQL, then returns a 200 OK to the frontend.

---

## 🧮 4. Calculations and Impact: The Prospect Score

One of the most critical automated calculations in the backend is the **Prospect Score** (located in `src/utils/score.ts`). This determines how valuable a contact is and sorts them in the UI.

The score is calculated out of a maximum of `100` using the following weights:

1. **Seniority Weight (Max 32):**
   * VP / Vice President = 32 points
   * Director = 28 points
   * Head = 26 points
   * Lead = 22 points
   * Manager = 18 points
   * *Default/Other* = 14 points
2. **Profile Verification (Max 18):**
   * Has a verified LinkedIn profile URL = +18 points (Unverified = +4 points)
3. **Public Email (Max 16):**
   * Has a scraped public email = +16 points (No email = 0 points)
4. **AI Confidence (Max 40):**
   * Gemini provides a confidence score (0-100) on whether the person is currently employed there. We take `Math.round(confidence * 0.4)`.
5. **Base Offset:**
   * Everyone gets a base of `+20` points.

**Formula:**
`Score = Math.min(100, Seniority + ProfileBonus + EmailBonus + AI_Confidence + 20)`

*Impact:* This completely automates lead qualification. The UI automatically surfaces a highly-confident VP of Marketing with a verified LinkedIn over a low-confidence Brand Manager, saving the sales rep from digging through a list.

---

## 🚦 5. Bottlenecks & Error Resilience

Building an AI-RAG pipeline introduces specific bottlenecks. Here is how they are managed:

1. **Latency (The 15-Second Rule):**
   * *Bottleneck:* Sequential LLM and Search API calls take time.
   * *Solution:* Tavily searches are executed in `Promise.all` parallel arrays. We use Gemini `flash-lite` specifically because its time-to-first-token is significantly faster than Pro models. Furthermore, every successful search is cached in Supabase. Subsequent identical searches load in `~200ms`.
2. **Rate Limits (API Blocks):**
   * *Bottleneck:* Tavily or Gemini could throw a 429 Too Many Requests error.
   * *Solution:* The backend is wrapped in `try/catch` blocks that gracefully degrade. If live search fails, the backend constructs mock/fallback profiles based purely on the LLM's internal baseline knowledge rather than crashing the Express server.
3. **Malformed JSON:**
   * *Bottleneck:* LLMs hallucinate syntax and can return broken JSON, crashing frontend parsers.
   * *Solution:* We enforce strict JSON structuring in the Gemini prompts and use safe parsing on the backend before sending the payload to the React client.

---

## 💻 6. Project Structure

```text
buyhatke/
├── backend/
│   ├── src/
│   │   ├── ai/              # Gemini SDK client setup
│   │   ├── config/          # Environment variables & Supabase clients
│   │   ├── controllers/     # API route handlers
│   │   ├── middleware/      # Global error handling
│   │   ├── prompts/         # Consolidated Gemini prompt strings
│   │   ├── routes/          # Express router setups
│   │   ├── services/        # Core business logic (Search, Contacts, Caching)
│   │   ├── utils/           # Math & Logic (Prospect Score Calculator)
│   │   └── supabase/        # DB Repository layers
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/      # UI primitives (Cards, Navbars)
│   │   ├── features/        # SearchContext and domain logic
│   │   ├── layouts/         # Glassmorphism base layout wraps
│   │   ├── pages/           # Main Dashboards
│   │   ├── services/        # Axios API consumers
│   │   └── main.tsx
│   └── package.json
│
└── Doc/                 # Legacy technical markdown docs
```

---

## 🚀 7. Environment & Quickstart

### **1. Setup the Backend**
Create a `.env` in the `backend/` directory:
```env
PORT=4000
GEMINI_API_KEY="your-google-ai-studio-api-key"
TAVILY_API_KEY="your-tavily-api-key"
SUPABASE_URL="your-supabase-project-url"
SUPABASE_SERVICE_ROLE_KEY="your-supabase-service-role-key"
```

Start it up:
```bash
cd backend
npm install
npm run dev
```

### **2. Setup the Frontend**
Create a `.env` in the `frontend/` directory:
```env
VITE_API_URL="http://localhost:4000"
```

Start it up:
```bash
cd frontend
npm install
npm run dev
```

Visit `http://localhost:5173` to experience the Buyhatke Prospecting Platform!
