# 💸 Smart Expense Splitter

An elegant, mobile-first, production-ready fintech monorepo designed to track group spending, calculate optimized settle-up balances, and dynamically parse natural language expense logs using state-of-the-art AI.

---

## 🏗️ Architecture & Data Flow

The project is structured as a modern decoupled monorepo. It features a high-performance **FastAPI backend** managing database models, transaction calculations, and AI services, alongside a beautiful **Next.js 15 frontend** leveraging Tailwind CSS, `shadcn/ui`, and React Query for smooth, dynamic interactions.

```mermaid
graph TD
    subgraph Frontend [Next.js 15 Client]
        UI[Mobile-First UI & Dashboard]
        Modal[Smart AI Entry Modal]
        RQ[React Query Cache & Hooks]
        UI --> Modal
        UI & Modal --> RQ
    end

    subgraph Backend [FastAPI Server]
        API[Router Endpoints]
        Split[Split Solver Engine]
        AI[AI Parsing Service]
        DB_ORM[SQLAlchemy ORM Layer]
        
        RQ -- HTTP REST Requests --> API
        API --> Split
        API --> AI
        API & Split --> DB_ORM
    end

    subgraph External [External Services]
        OpenAI[OpenAI Structured Outputs API]
        PG[(PostgreSQL Database)]
        
        AI -- Schema Parsers --> OpenAI
        DB_ORM -- SQL Transactions --> PG
    end
```

---

## ⚡ Technology Stack Choice

### Backend
* **FastAPI**: Exceptionally fast, asynchronous web framework built on Python type hints, ensuring automated Swagger documentation and clean endpoint validation.
* **SQLAlchemy**: Robust SQL toolkit and Object-Relational Mapper (ORM) for secure database transactions.
* **PostgreSQL**: Industry-standard relational database for high-performance ACID-compliant transactions.
* **OpenAI (GPT-4o)**: Utilized with **Structured Outputs** via Pydantic schema constraints to guarantee 100% type-safe JSON returns from LLM prompts.

### Frontend
* **Next.js 15 & React 19**: Next-generation React framework enabling fast page load speeds, optimized asset bundle delivery, and clean routing.
* **React Query (TanStack Query)**: Premium asynchronous state-management framework handling client-side caching, automated mutations, and real-time query invalidation.
* **Tailwind CSS & shadcn/ui**: Curated, HSL coordinate-driven design tokens providing rich glassmorphism, responsive grids, and subtle micro-animations.
* **Lucide Icons**: Consistent, high-fidelity iconography for visual elegance.

---

## 🛠️ Local Setup Instructions

Ensure you have **Docker**, **Node.js (v18+)**, and **Python 3.10+** installed on your system.

### 1. Database Setup
Start a local, persistent PostgreSQL instance using Docker Compose:
```bash
# From the workspace root
docker compose -f infra/docker-compose.yml up -d
```

### 2. Backend Configuration & Execution
1. Navigate to the backend directory and set up your environment:
   ```bash
   cd backend
   cp .env.example .env
   ```
2. Configure `.env` variables (see the Environment Variables section below).
3. Create a python virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   
   # On Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   
   # On macOS/Linux
   source .venv/bin/activate

   pip install -r requirements.txt
   ```
4. Start the FastAPI development server:
   ```bash
   uvicorn app.main:app --reload
   ```
   The backend API will be available at `http://localhost:8000`. You can inspect the interactive OpenAPI spec at `http://localhost:8000/docs`.

### 3. Frontend Configuration & Execution
1. Navigate to the frontend directory:
   ```bash
   cd ../frontend
   cp .env.example .env.local
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Next.js development server:
   ```bash
   npm run dev
   ```
   Open your browser and navigate to `http://localhost:3000` to view the beautiful dashboard.
4. Run compiler typechecks to verify type safety:
   ```bash
   npm run typecheck
   ```

---

## 🔑 Environment Variables

### FastAPI Backend (`backend/.env`)
| Variable | Description | Example |
| :--- | :--- | :--- |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql+asyncpg://postgres:postgres@localhost:5432/splitter` |
| `OPENAI_API_KEY` | OpenAI API key for AI text parsing | `sk-proj-...` |

### Next.js Frontend (`frontend/.env.local`)
| Variable | Description | Example |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_API_BASE_URL` | The REST endpoint of the FastAPI server | `http://localhost:8000/api` |

---

## 🔌 API Overview

All API endpoints are prefixed with `/api`.

### Groups & Members
| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/groups` | `GET` | List all active billing groups |
| `/groups` | `POST` | Create a new billing group |
| `/groups/{group_id}` | `GET` | Fetch specific group details |
| `/groups/{group_id}/members` | `GET` | Fetch display names and full names of group members |
| `/groups/{group_id}/balances` | `GET` | Calculate optimized settle-up transfer recommendations |

### Expenses & AI Parsing
| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/expenses` | `GET` | Retrieve and paginate recorded group expenses |
| `/expenses` | `POST` | Record a new expense with dynamic splits |
| `/expenses/{expense_id}` | `GET` | Fetch a single expense breakdown |
| `/ai/expenses/parse` | `POST` | Parse natural language text into split configurations |

---

## 🧠 State-of-the-Art AI Features

The **Smart AI Expense Entry Modal** employs an intelligent parsing layer powered by GPT-4o. 

### Structured Parsing Specification
Unlike traditional regular expressions or basic LLM outputs, this application enforces a strict Pydantic schema constraint on the OpenAI model:
1. **Fuzzy Member Resolution**: Automatically maps colloquial names mentioned in the prompt (e.g. "Aman", "Priya") to unique, registered group IDs in the database.
2. **Split Type Identification**: Successfully detects the mathematical distribution intent:
   * **Equal**: Split evenly among everyone.
   * **Subset**: Split evenly among a designated selection.
   * **Custom**: Explicit currency shares for each person.
   * **Weighted**: Explicit weight ratios (e.g. Priya split 2 shares, Aman 1 share).
3. **Confidence Level Scale**: Returns a scalar float between `0` and `1` reflecting LLM certainty, driving HSL color-coded feedback banners inside the UI.
4. **Missing Fields Roster**: Automatically highlights attributes the AI was unsure about (e.g. Date, Payer, or Description) to guide user manual inspection.

---

## 🎯 Assumptions
1. **Currency Standards**: The application default currency is hardcoded to Indian Rupees (INR) inside the AI parsing prompt constraints and visual displays.
2. **Strict Participation Rule**: The payer of any expense *must* be included in the participants list (mandatory database constraint in the backend splitter engine).
3. **Identity Priority**: Member profiles default to their user account full names, prioritizing display names if they are customized within a group.

---

## ⚠️ Known Limitations
1. **Ambiguous Name Resolution**: If a group has multiple members with the exact same first name, the AI fuzzy parser may select the first matching ID. Users should use full names or inspect the interactive editor carefully.
2. **Payment Settlements**: Settlements are recorded as specialized "custom" expenses in the system. The payer is marked as the debtor, and the creditor is assigned 100% of the custom share (which mathematically reduces their net debt).

---

## 🚀 Future Improvements Roadmap
- [ ] **Receipt OCR Integration**: Upload paper receipt photos to automatically extract items, tax totals, and match split participants using GPT-Vision.
- [ ] **Interactive Forex Conversions**: Real-time integration with live foreign currency API exchanges (supporting USD, EUR, INR, GBP splits).
- [ ] **Real Settlements Gateway**: Connect real payment gateway deep-links (such as UPI QR Code generation, Stripe invoices, or PayPal webhooks) directly in the Settle-Up Suggestion card.
- [ ] **Dynamic Push Notifications**: Set up WhatsApp, SMS, or Web-push notification alerts to remind group debtors of outstanding balances.
