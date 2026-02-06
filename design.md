# Adaptive Learning System — Design Document

**Version:** 1.0 | **Date:** Feb 2026 | **Status:** Final

---

## 1. Architecture

**Pattern:** Three-tier (React → FastAPI → SQLite/PostgreSQL)

```
┌─────────────────────────────────────────┐
│  PRESENTATION    React SPA              │
│                  Vite · Tailwind · Axios│
└──────────────────┬──────────────────────┘
                   │ HTTP/REST + JWT
┌──────────────────┴──────────────────────┐
│  APPLICATION     FastAPI                │
│  ┌─────────┐   ┌──────────────────┐    │
│  │AIService│   │AnalyticsService  │    │
│  └─────────┘   └──────────────────┘    │
└────────┬─────────────────┬─────────────┘
         │                 │
┌────────┴──────┐   ┌──────┴────────────┐
│ DATA          │   │ EXTERNAL          │
│ SQLAlchemy    │   │ Claude/Gemini API │
│ SQLite/PG     │   └───────────────────┘
└───────────────┘
```

**Key flows:**
- **Question:** Analytics → difficulty → AI → prompt → LLM → save → return
- **Answer:** Validate → AI feedback → save → update analytics → return

---

## 2. Tech Stack

| Layer | Tech | Why |
|-------|------|-----|
| Frontend | React 18 · Vite · Tailwind · Recharts · Axios | Fast, component-based, chart-ready |
| Backend | FastAPI · Pydantic · Uvicorn | Auto-docs, async, validation |
| ORM | SQLAlchemy 2.0 | DB-agnostic, SQLite → Postgres path |
| Auth | JWT + bcrypt | Stateless, industry standard |
| AI | Claude *or* Gemini | Quality + free option |

---

## 3. Components

### Frontend
```
App
├── Login / Register
└── Authenticated
    ├── Dashboard    → stats, weak areas, domain bars
    ├── Practice     → question → hints → submit → result
    └── Analytics    → charts, activity table
```
**State:** React hooks, localStorage for JWT

### Backend
```
main.py       → Routes, CORS, DB init
models.py     → SQLAlchemy ORM
ai_service.py → LLM prompts, Q&A generation
analytics.py  → Scores, streaks, difficulty
```
**Pattern:** Thin controllers, service layer owns logic

---

## 4. Database

### Schema
```sql
users          → id, username, email, password, skill_level, domain
topics         → id, name, domain, difficulty_range
questions      → id, topic_id, difficulty, text, answer, hints(JSON), tags(JSON)
submissions    → id, user_id, question_id, answer, is_correct, feedback
user_analytics → id, user_id, skill_score, accuracy, domain_stats(JSON),
                 topic_performance(JSON), weak_topics(JSON), streaks
```

### ER Diagram
```
USER (1) ←→ (1) USER_ANALYTICS
  │
  └─→ (*) SUBMISSION (*) ←→ (1) QUESTION (*)←→ (1) TOPIC
```

**Relationships:** 1:1 User↔Analytics · 1:* User→Submissions · 1:* Question→Submissions · 1:* Topic→Questions

**Indexes:** username, email, domain, (topic_id, difficulty), (user_id, submitted_at)

---

## 5. API

| Method | Route | Auth | Purpose |
|--------|-------|------|---------|
| POST | `/api/users` | — | Register |
| POST | `/api/login` | — | Login → JWT |
| GET | `/api/topics` | ✓ | List topics |
| POST | `/api/questions/generate` | ✓ | Generate question |
| GET | `/api/questions/:id/hint` | ✓ | Get hint (0–2) |
| POST | `/api/submissions` | ✓ | Submit → feedback |
| GET | `/api/analytics/:user_id` | ✓ | Stats snapshot |
| GET | `/api/users/:user_id/history` | ✓ | Submission history |

**Auth:** JWT HS256, 30min expiry, `Bearer` header  
**Errors:** `{"detail": "message"}`

### Key Examples

**Register:**
```json
POST /api/users
{"username": "alice", "email": "alice@test.com", "password": "pass123", "preferred_domain": "DSA"}
→ 201 {"id": 1, "username": "alice", "skill_level": "beginner"}
```

**Login:**
```json
POST /api/login
{"username": "alice", "password": "pass123"}
→ 200 {"access_token": "eyJ...", "user": {...}}
```

**Generate Question:**
```json
POST /api/questions/generate
{"user_id": 1, "topic_id": 3, "difficulty": "intermediate"}
→ 200 {"id": 42, "question_text": "...", "hints_available": 3}
```

---

## 6. Algorithms

### Adaptive Difficulty (O(1))
```python
def get_difficulty(user, topic):
    stats = topic_performance[topic]
    if not stats or attempts < 3: return user.skill_level
    if accuracy >= 80: return "advanced"
    if accuracy >= 60: return "intermediate"
    return "beginner"
```

### Skill Score (0–100)
```python
score = accuracy×0.4 + min(attempts/100,1)×10 + 
        min(streak/30,1)×20 + (accuracy/100)×30

<40: Beginner | 40–69: Intermediate | ≥70: Advanced
```

### Weak Areas (O(n))
```python
weak = [topic for topic, perf in topic_performance.items() 
        if perf.attempts >= 3 and perf.accuracy < 50]
```

### Streak
```python
if last == today: pass
elif last == yesterday: streak += 1
else: streak = 1
```

---

## 7. UI Design

**Colors:** Primary `#0ea5e9` · Success `#10b981` · Error `#ef4444`  
**Typography:** System fonts, 16px base  
**Spacing:** 4/8/16/24/32px · **Radius:** 8px

**Layouts:**
- **Dashboard:** 4 stat cards → weak areas + domain bars (stacks mobile)
- **Practice:** Question → textarea → hints → submit → result overlay
- **Analytics:** Bar/pie/line charts + activity table

**Breakpoints:** <768px mobile · 768–1024px tablet · >1024px desktop (max 1280px)

---

## 8. User Flow

```
Landing → Register/Login → Dashboard → Practice Setup
         → Question → [Hints] → Submit → Result
         → Next Question (adaptive) / Analytics
```

**Key decisions:** Register vs Login · Topic (pick/auto) · Hint usage · Continue/Review

---

## 9. Security

| Layer | Implementation |
|-------|----------------|
| Passwords | bcrypt cost 12 |
| Tokens | JWT HS256, 30min, `.env` secret |
| Input | Pydantic server validation |
| DB | SQLAlchemy ORM (parameterized) |
| CORS | Origin allowlist |
| Data | User-scoped queries |

**Future:** Rate limiting, CSRF, CSP

---

## 10. Deployment

**Dev:** Uvicorn `:8000` + Vite `:5173` + SQLite local

**Prod:**
```
Frontend: Vercel/Netlify (static)
Backend:  Railway/Heroku (FastAPI)
DB:       Heroku/Railway Postgres
CI/CD:    pytest → deploy on green
```

---

## 11. Design Decisions

| Decision | Chosen | Rationale |
|----------|--------|-----------|
| Dual AI | Claude + Gemini | Quality + free accessibility |
| DB | SQLite → Postgres | Zero-config dev → prod scale |
| Auth | JWT | Stateless, horizontal scaling |
| JSON fields | Flexible metrics | Avoid join tables, read-heavy |
| State | React hooks | Simple, no Redux needed |
| Architecture | Monorepo | Right-sized, easy to split later |
