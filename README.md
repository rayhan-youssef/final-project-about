# Full-Stack AI Learning Assistant

A **MERN-stack** (MongoDB, Express, React, Node.js) application built with **TypeScript** and styled with **Tailwind CSS**, powered by **Google Gemini AI**. This app turns PDFs into interactive study experiences with AI chat, auto-generated flashcards, quizzes, summaries, and progress tracking.

---

## Overview

The AI Learning Assistant helps students and lifelong learners study more effectively by:

- **Uploading PDFs** and extracting their content for analysis
- **Chatting with AI** about the material using Google Gemini
- **Generating flashcards** automatically from the PDF content
- **Creating quizzes** to test understanding
- **Summarizing** sections or full documents
- **Tracking progress** across study sessions and topics

The project is developed as a **solo project** and is structured for clear separation between backend (API + AI logic) and frontend (React UI).

---

## Tech Stack

| Layer      | Technologies                          |
| ---------- | ------------------------------------- |
| **Frontend** | React 18, TypeScript, Tailwind CSS, Vite |
| **Backend**  | Node.js, Express, TypeScript          |
| **Database** | MongoDB (with Mongoose)               |
| **AI**       | Google Gemini API                     |
| **PDF**      | PDF parsing (e.g. pdf-parse or similar) |

---

## Project Structure

```
project/
├── client/                 # React + TypeScript + Tailwind frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   └── ...
├── server/                 # Node.js + Express + TypeScript backend
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── services/       # Gemini AI, PDF processing
│   │   └── middleware/
│   └── ...
├── README.md
└── package.json            # Root scripts (optional)
```

---

## Features

### 1. PDF Upload & Processing
- Upload PDF study materials
- Extract text and structure for use in AI and study tools
- Store metadata and processed content in MongoDB

### 2. AI-Powered Chat
- Ask questions about your uploaded PDFs
- Context-aware answers using Google Gemini
- Conversation history per document or topic

### 3. Auto-Generated Flashcards
- AI generates question/answer pairs from PDF content
- Review and edit flashcards before saving
- Spaced repetition–style review (optional enhancement)

### 4. Quizzes
- Auto-generated multiple-choice or short-answer quizzes
- Score tracking and feedback
- Link quizzes to specific documents or chapters

### 5. Summaries
- Generate short or long summaries for sections or full documents
- Bullet points or paragraph format
- Save summaries for quick revision

### 6. Progress Tracking
- Track completed flashcards, quizzes, and study sessions
- View progress per document and overall
- Simple dashboard for streaks and stats (optional)

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended)
- **MongoDB** (local or Atlas)
- **Google Gemini API key** ([Google AI Studio](https://makersuite.google.com/app/apikey))

### Installation

1. **Clone the repository** (or use this folder as your draft repo):

   ```bash
   git clone <your-repo-url>
   cd project
   ```

2. **Install dependencies** for backend and frontend:

   ```bash
   cd server && npm install
   cd ../client && npm install
   ```

3. **Environment variables**

   - **Server** (`server/.env`):
     - `PORT` – server port (e.g. `5000`)
     - `MONGODB_URI` – MongoDB connection string
     - `GEMINI_API_KEY` – your Google Gemini API key

   - **Client** (`client/.env`):
     - `VITE_API_URL` – backend URL (e.g. `http://localhost:5000`)

4. **Run the app**

   - Start backend: `cd server && npm run dev`
   - Start frontend: `cd client && npm run dev`
   - Open the client URL (e.g. `http://localhost:5173`) in your browser

---

## API Overview (Planned)

| Method | Endpoint              | Description                |
| ------ | --------------------- | -------------------------- |
| POST   | `/api/documents`      | Upload & process PDF       |
| GET    | `/api/documents`      | List user documents        |
| POST   | `/api/chat`           | Send message to Gemini     |
| GET    | `/api/documents/:id/flashcards` | Get flashcards for doc |
| POST   | `/api/documents/:id/flashcards` | Generate flashcards   |
| GET    | `/api/documents/:id/quiz`       | Get quiz for doc      |
| POST   | `/api/documents/:id/summary`    | Generate summary      |
| GET    | `/api/progress`       | Get user progress          |

*(Exact routes and request/response shapes can be refined during implementation.)*

---

## Development Notes

- **TypeScript** is used in both `client` and `server` for type safety.
- **Tailwind CSS** is used for all UI styling in the React app.
- **Google Gemini** is used for chat, flashcard generation, quiz generation, and summarization.
- This is a **solo project**; the structure is kept straightforward for one developer to maintain and extend.

---

## License

MIT (or your preferred license).

---

## Author

Solo project — developed independently for the GOMYCODE Lab Phase.
