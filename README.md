# 🏥 Multi-Agent AI Healthcare Diagnostic System

## 📌 Project Overview

This is a **practice-level** AI-powered healthcare diagnostic system that uses **multiple AI agents** working together to analyze symptoms, review medical literature, assess risks, and suggest treatments. The system integrates **Google Gemini API** for intelligence, a **medical knowledge graph**, **confidence scoring**, and **human-in-the-loop validation** to simulate a real clinical decision support system.

> ⚠️ **Disclaimer:** This project is for **educational and practice purposes only**. Not intended for real medical diagnosis or production/enterprise use.

---

## 🧠 Core Features

### 🤖 Multi-Agent Architecture
| Agent | Responsibility |
|-------|----------------|
| **Symptom Analysis Agent** | Parses user symptoms, extracts key features |
| **Medical Literature Agent** | Queries Gemini API for relevant medical knowledge |
| **Risk Assessment Agent** | Evaluates severity and risk factors |
| **Treatment Suggestion Agent** | Proposes potential treatment plans |

### 📊 Advanced Capabilities
- **Medical Knowledge Graph** – Relationship mapping between symptoms, diseases, and treatments
- **Confidence Scoring** – Each diagnosis includes a confidence percentage (0-100%)
- **Human-in-the-Loop Validation** – Doctor/validator can review, approve, or reject AI suggestions

### 🎨 Frontend (React)
- Beautiful, responsive UI with Tailwind CSS
- Real-time agent progress tracking
- Confidence meter visualization
- Doctor validation panel

### ⚙️ Backend (Python)
- FastAPI framework
- Gemini API integration
- SQLite/MySQL database
- Modular agent design

---

## 🗂️ Project Structure

---

## 🚀 Getting Started (Step by Step)

### Prerequisites

| Software | Version | Purpose |
|----------|---------|---------|
| Python | 3.10+ | Backend runtime |
| Node.js | 18+ | Frontend runtime |
| npm or yarn | Latest | Package manager |
| SQLite3 | Built-in | Lightweight database |
| Gemini API Key | Free | AI intelligence |

### 🔑 Get Gemini API Key
1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Sign in with Google account
3. Click "Get API Key"
4. Create new API key
5. Copy and save it

---

## 📦 Installation

### 1️⃣ Clone / Create Project Folder
```bash
mkdir multi-agent-healthcare-system
cd multi-agent-healthcare-system

cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

pip install -r requirements.txt

cd ../database
sqlite3 healthcare.db < schema.sql
sqlite3 healthcare.db < seed_data.sql

cd ../frontend
npm install