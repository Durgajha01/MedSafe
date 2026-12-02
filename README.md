# MediSafe AI

**Upload a prescription, understand your medicines, stay on schedule, with a privacy-first local AI.**

MediSafe AI (repository: `MedSafe`) is a web application for understanding and managing prescriptions. A user uploads a photo of a prescription, the AI extracts the medicines, explains what they are for and how to take them, flags safety concerns, and answers follow-up questions in a chat. Reminders and a prescription history help the user stay consistent. The AI runs on a **local model served by Ollama**, so health data does not need to be sent to a cloud service.

![MediSafe AI dashboard](docs/screenshots/dashboard.jpg)
<img width="1280" height="618" alt="MediSafe image 1" src="https://github.com/user-attachments/assets/fac78ef1-aa7a-44f2-bff8-37a8fbb5d02e" />
> **Important:** MediSafe AI provides general information only. It is not a substitute for professional medical advice, diagnosis or treatment. Always confirm medicines and doses with your doctor or pharmacist.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Technologies Used](#3-technologies-used)
4. [System Architecture](#4-system-architecture)
5. [Installation Instructions](#5-installation-instructions)
6. [Screenshots / Demo](#6-screenshots--demo)
7. [Key Features](#7-key-features)
8. [Current Status and Roadmap](#8-current-status-and-roadmap)

---

## 1. Project Overview

Prescriptions are hard to read and easy to misunderstand, especially when they are handwritten, use brand names, or list several medicines. MediSafe AI turns a prescription image into clear, structured information:

- **What each medicine is** and what it is usually prescribed for
- **How to take it:** dose, frequency and course length
- **What to watch for:** common side effects and warning signs
- **Safety assessment:** a risk level and any interaction warnings
- **Follow-up help:** an AI chat that answers questions about the user's medicines
- **Routine support:** reminders, a prescription history and a profile

The application is organised around a simple user journey: **sign up → upload a prescription → review the AI analysis → save it → set reminders → ask questions.**

---

## 2. Problem Statement

Medication mistakes are common and often preventable. People face several problems:

- **Unreadable prescriptions:** handwriting, abbreviations and unfamiliar brand names make it hard to know what was prescribed.
- **Low understanding:** many patients do not know why they take a medicine, how long to take it, or what side effects to expect.
- **Missed or incorrect doses:** with several medicines at different times, doses get skipped or doubled.
- **Scattered records:** prescriptions end up as paper slips and photos that are hard to find later.
- **Privacy concerns:** health data is highly sensitive, and many people are uncomfortable uploading prescriptions to cloud AI services.

MediSafe AI addresses this by combining prescription analysis, plain-language explanations, reminders and organised history in one app, with the AI running locally through Ollama to keep health data private.

---

## 3. Technologies Used

### Frontend (this repository)

| Technology | Purpose |
|---|---|
| **Next.js 16** (App Router) | Framework and routing for 11 pages |
| **React 19** | Component-based UI, with Context for authentication state |
| **TypeScript** | Typed models (`User`, `Medicine`, `Prescription`, `Reminder`, `ChatMessage`) |
| **Tailwind CSS v4** | Styling, including a custom glass-style navbar |
| **shadcn/ui + Radix UI** | Accessible components (button, card, input, badge, avatar, sheet, progress, dropdown menu) |
| **lucide-react** | Icons |
| **@vercel/analytics** | Usage analytics in production |

### AI layer (local, via Ollama)

| Technology | Purpose |
|---|---|
| **Ollama** | Runs open-source models locally, with no API key and no per-request cost |
| **Vision-capable model** | Reads the prescription image and extracts medicines |
| **Text/chat model** | Powers the "Ask AI" assistant and explanations |
| **Local AI backend** | A service between the web app and Ollama that handles uploads, prompts and structured JSON output |

Example Ollama models: `llama3.2-vision` or `qwen2.5vl` for image reading, and `llama3.1:8b` for chat. Use whichever models your backend is configured for.

### Why a local AI?

| | Local (Ollama) | Cloud API |
|---|---|---|
| Privacy | Prescription images stay on your machine | Images are sent to a third party |
| Cost | Free to run | Pay per use |
| API key | Not needed | Required |
| Offline use | Yes | No |
| Accuracy | Depends on model and hardware | Often higher |

---

## 4. System Architecture

```mermaid
flowchart LR
    U["User"] --> W["Next.js Web App<br/>localhost:3000"]
    W -->|"upload image, chat"| B["Local AI Backend"]
    B -->|"prompt + image"| O["Ollama<br/>localhost:11434"]
    O --> V["Vision model<br/>reads prescription"]
    O --> C["Chat model<br/>explains and answers"]
    B -->|"structured JSON:<br/>medicines, risk, warnings"| W
    W --> S["Prescription history,<br/>reminders, profile"]
```

### How an analysis works

1. The user uploads a prescription photo on the **Upload** page.
2. The web app sends the image to the local AI backend.
3. The backend sends the image and a structured prompt to a **vision model** in Ollama.
4. The model returns the extracted medicines, dosage, frequency, notes, an overall risk level and warnings.
5. The web app shows an **Analysis Complete** panel with an explanation and a card for each medicine.
6. The user can **Save & View Details**, set reminders, or ask questions in **Ask AI**, which answers using the prescription context.

### Application pages

| Route | Purpose |
|---|---|
| `/` | Landing page, redirects based on login state |
| `/login`, `/signup` | Authentication forms with validation |
| `/dashboard` | Welcome, prescription and medicine counts, recent prescriptions, shortcuts |
| `/prescriptions/upload` | Upload an image and receive the AI analysis |
| `/prescriptions/history` | Search and filter saved prescriptions by doctor, hospital and risk level |
| `/prescriptions/[id]` | Full details: medicines, warnings, interactions, notes |
| `/prescriptions/analysis` | Detailed safety analysis view |
| `/reminders` | Medicine reminders with enable, disable and delete |
| `/ask-ai` | Chat assistant with suggested questions |
| `/profile` | View and edit personal details and preferences |

### Project structure

```
MedSafe/
├── app/
│   ├── layout.tsx                 # Root layout, fonts, analytics
│   ├── page.tsx                   # Landing / redirect
│   ├── login/  signup/            # Authentication pages
│   ├── dashboard/                 # Dashboard (with auth guard layout)
│   ├── prescriptions/
│   │   ├── upload/  history/  analysis/  [id]/
│   ├── reminders/  ask-ai/  profile/
│   └── globals.css                # Theme and glass styles
├── components/
│   ├── navbar.tsx  sidebar.tsx
│   ├── prescription-card.tsx  risk-badge.tsx
│   ├── prescription-chatbot.tsx   # Upload + analysis chat flow
│   ├── auth-form.tsx
│   └── ui/                        # shadcn/ui components
├── lib/
│   ├── types.ts                   # TypeScript models
│   ├── mockData.ts                # Sample prescriptions and reminders
│   ├── auth-context.tsx           # Authentication state
│   └── utils.ts
├── hooks/                         # use-toast, use-mobile
├── public/                        # Icons and placeholders
└── docs/screenshots/              # README images
```

---

## 5. Installation Instructions

### Prerequisites

- **Node.js 20.9 or newer** (required by Next.js 16) and **npm**
- **Git**
- **Ollama** (for the AI features): <https://ollama.com/download>
- About 8 GB of RAM for an 8B text model, and more for vision models (a GPU makes responses much faster)

### Step 1: Clone and run the web app

```bash
git clone https://github.com/<your-username>/MedSafe.git
cd MedSafe

npm install
npm run dev
```

Open `http://localhost:3000`.

> The repository contains both `package-lock.json` and `pnpm-lock.yaml`. Use **npm**, or delete the lockfile you are not using.

**Signing in:** the web app currently runs in demo mode. Use any valid email and a password of at least 6 characters.

### Step 2: Set up Ollama (for AI analysis and chat)

```bash
# Start the Ollama server (the desktop app starts it automatically)
ollama serve

# Download the models used by your backend, for example:
ollama pull llama3.2-vision     # reads prescription images
ollama pull llama3.1:8b         # chat and explanations

# Verify the server and installed models
ollama list
curl http://localhost:11434/api/tags
```

### Step 3: Start the local AI backend

Run the AI backend service that connects the web app to Ollama. Follow its own instructions, and make sure it is configured with the same model names you pulled above. The screenshots below show the app "Connected to Local AI Backend" when this is running.

### Production build

```bash
npm run build
npm start
```

### Troubleshooting

| Problem | Fix |
|---|---|
| `npm install` fails or the app will not start | Check `node -v` is 20.9 or newer |
| AI analysis or chat does not respond | Make sure Ollama and the AI backend are running, and that the models are installed (`ollama list`) |
| Slow analysis | Use a smaller model, close heavy applications, or use a machine with a GPU |
| Wrong or unreadable extraction | Upload a clearer, well-lit, straight-on photo, and always verify the result with your doctor or pharmacist |
| Logged out after refreshing | Expected in the current demo: the session is kept in memory only |

---

## 6. Screenshots / Demo

**Upload and analysis**: the user uploads a prescription image and receives a plain-language explanation and a card for each extracted medicine (name, dose, instructions, side effects).

![Upload prescription and AI analysis](docs/screenshots/upload-analysis.jpg)
<img width="1280" height="618" alt="MediSafe image 3" src="https://github.com/user-attachments/assets/a8db7765-d329-4a1e-ae95-feb956999e79" />

**AI chat**: ask questions about your medicines, powered by a local AI model, with a medical disclaimer in every answer.

![MediSafe AI chat](docs/screenshots/ai-chat.jpg)
<img width="800" height="589" alt="MediSafe image 2" src="https://github.com/user-attachments/assets/5dd20787-09ec-4291-b5f7-e4bd1165d885" />

**Dashboard**: health overview, active medications, quick actions and recent prescriptions.

![Dashboard](docs/screenshots/dashboard.jpg)
<img width="1280" height="618" alt="MediSafe image 1" src="https://github.com/user-attachments/assets/fac78ef1-aa7a-44f2-bff8-37a8fbb5d02e" />

---

## 7. Key Features

| Feature | Description | Status in this repository |
|---|---|---|
| **Prescription upload and analysis** | Upload a prescription image, get an explanation, extracted medicines, risk level and warnings | Interface built; AI analysis is shown in the screenshots and needs the local AI backend (sample results are used without it) |
| **Medicine cards** | Each medicine shows name, dose, frequency, usage tips and common side effects | Working with sample data |
| **Safety badges** | Colour-coded Low, Medium and High risk labels | Working |
| **AI chat assistant** | Ask questions about your medicines, with a disclaimer to consult a doctor | Interface built with suggested questions; answers need the local AI backend |
| **Prescription history** | Search by doctor or hospital and filter by risk level | Working with sample data |
| **Prescription details** | Medicines, warnings, interactions and notes for each prescription | Working with sample data |
| **Medicine reminders** | View reminders and turn them on, off or delete them | Working in the interface; push notifications are not yet implemented |
| **User accounts** | Sign up, log in and edit your profile | Demo mode (any valid credentials), no real accounts yet |
| **Dashboard** | Counts of prescriptions and active medicines, recent prescriptions, quick actions | Working with sample data |
| **Responsive modern UI** | Glass-style navbar, mobile-friendly layout, accessible components | Working |
| **Privacy-first AI** | Local Ollama models keep prescription images off third-party servers | Architecture goal, depends on the backend you run |

---

## 8. Current Status and Roadmap

**Current limitations**

- Prescriptions, reminders and the dashboard use **sample data** (`lib/mockData.ts`). There is no database yet.
- Authentication is a demo: any valid email and password works, and the session is lost on refresh.
- Only the dashboard has a login guard. Other pages can be opened directly.
- Reminders do not send notifications.
- The AI backend is not part of this repository, and AI output has not been clinically validated.
- Drug-interaction results come from model output or sample data, not from a verified drug database.

**Planned improvements**

- Real authentication (for example Auth.js) with route protection.
- A database (PostgreSQL or SQLite) with encrypted storage for prescription images.
- A drug-knowledge layer (for example RxNorm, openFDA or Indian brand-to-generic mapping) to check interactions deterministically, with the AI used only to explain results.
- A "confirm what we read" step so users can correct extracted medicines before saving.
- Push, email or SMS reminders and dose tracking (taken, missed, snoozed) with an adherence chart.
- Streaming chat responses, and an allergy and conditions profile that feeds the safety check.
- Hindi and other regional-language support.
- Automated tests, ESLint, CI and accessibility improvements (including allowing pinch-to-zoom).

**Disclaimer:** MediSafe AI is an educational project. It does not provide medical advice and must not be used to make treatment decisions. Health data is sensitive, so review the applicable privacy law (for example India's DPDP Act 2023) before handling real patient data.



