# Adaptive Learning System — Design Document

**Version:** 1.0 | **Date:** Feb 2026 | **Status:** Final

---

## 1. Architecture

**Pattern:** Three-tier client-server (React SPA → FastAPI → SQLite/PostgreSQL)

```
┌─────────────────────────────────────────────────┐
│  PRESENTATION        React SPA                   │
│                      Routes · Components · Axios │
└────────────────────────┬────────────────────────┘
                         │  HTTP/REST + JWT
┌────────────────────────┴────────────────────────┐
│  APPLICATION         FastAPI                     │
│                      Routes · Services · Pydantic│
│                                                  │
│    ┌──────────────┐   ┌───────────────────┐     │
│    │  AIService   │   │ AnalyticsService  │     │
│    │  (LLM calls) │   │ (scores, streaks) │     │
│    └──────────────┘   └───────────────────┘     │
└────────┬────────────────────────┬───────────────┘
         │                        │
┌────────┴───────┐    ┌───────────┴──────────┐
│  DATA          │    │  EXTERNAL            │
│  SQLAlchemy    │    │  Claude API          │
│  SQLite (dev)  │    │    OR                │
│  PostgreSQL    │    │  Gemini API (free)   │
│  (prod)        │    └──────────────────────┘
└────────────────┘
```

**Key flows:**
- **Generate question:** Frontend → `POST /questions/generate` → AnalyticsService picks difficulty → AIService builds prompt with weak-area context → LLM → save → return
- **Submit answer:** Frontend → `POST /submissions` → validate → AIService generates feedback → save submission → AnalyticsService updates all scores/streaks → return result

---

## 2. Tech Stack

| Layer | Tech | Why |
|-------|------|-----|
| Frontend | React 18 · Vite · Tailwind · Recharts | Fast iteration, component reuse, chart-ready |
| Backend | FastAPI · Pydantic · Uvicorn | Auto-docs, async, typed validation out of the box |
| ORM | SQLAlchemy 2.0 | DB-agnostic, handles SQLite → Postgres migration cleanly |
| Auth | JWT (python-jose) + bcrypt (passlib) | Stateless, industry standard |
| AI | Anthropic Claude *or* Google Gemini SDK | Dual-API: quality option + free option |
| Charts | Recharts | Native React, no extra bundle bloat |

---

## 3. Component Design

### Frontend structure
```
App
├── Login / Register
└── Authenticated Routes
    ├── Nav (persistent header)
    ├── Dashboard      → stat cards, weak areas, domain bars
    ├── Practice
    │   ├── Setup      → topic/difficulty picker
    │   ├── Question   → textarea, hints, submit
    │   └── Result     → feedback, explanation, next
    └── Analytics      → bar/pie/line charts, activity table
```

State is kept local (React hooks). No Redux — the data model is simple and there's no deep cross-component sharing. JWT + user object live in `localStorage`; server state is fetched on demand.

### Backend structure
```
main.py          → FastAPI app, all routes, CORS, DB init
models.py        → SQLAlchemy ORM models
database.py      → Engine, session factory, get_db() dependency
ai_service.py    → LLM prompt building, question + feedback generation, fallback
analytics.py     → Skill score, weak areas, streaks, difficulty recommendation
```

**Service layer pattern:** `AIService` and `AnalyticsService` own all business logic. Routes are thin — they validate input, call a service, return the result. This makes testing and reuse straightforward.

---

## 4. Database

### Schema
```sql
users              → id, username, email, hashed_password, skill_level, preferred_domain
topics             → id, name, domain, difficulty_range, description
questions          → id, topic_id, difficulty, question_text, correct_answer,
                     explanation, hints (JSON), tags (JSON)
submissions        → id, user_id, question_id, user_answer, is_correct,
                     time_taken_seconds, hints_used, feedback, submitted_at
user_analytics     → id, user_id, skill_score, accuracy_rate, domain_stats (JSON),
                     topic_performance (JSON), weak_topics (JSON),
                     current_streak, longest_streak, last_practice_date
```

### JSON field shapes (stored as TEXT)
```json
// domain_stats
{ "DSA": { "correct": 15, "total": 20, "accuracy": 75.0 } }

// topic_performance
{ "3": { "correct": 5, "total": 8, "accuracy": 62.5, "last_attempt": "..." } }

// hints (per question)
["Think about time complexity", "Try a hash table", "Iterate once, track seen values"]
```

### Why JSON fields?
Avoids a sprawl of join tables for metrics that evolve over time. Read-heavy access pattern makes the trade-off (harder to query *inside* JSON) worth it.

### Indexes
`users.username`, `users.email`, `topics.domain`, `questions(topic_id, difficulty)`, `submissions(user_id, submitted_at)` — covers login lookups, topic filtering, question selection, and history queries.

---

## 5. API

| Method | Route | Auth | Purpose |
|--------|-------|------|---------|
| POST | `/api/users` | — | Register |
| POST | `/api/login` | — | Login → returns JWT |
| GET | `/api/topics` | ✓ | List topics (filterable by domain) |
| POST | `/api/questions/generate` | ✓ | Generate adaptive question |
| GET | `/api/questions/:id/hint` | ✓ | Get hint by index (0–2) |
| POST | `/api/submissions` | ✓ | Submit answer → feedback + analytics update |
| GET | `/api/analytics/:user_id` | ✓ | Full analytics snapshot |
| GET | `/api/users/:user_id/history` | ✓ | Paginated submission history |

**Auth flow:** Login → bcrypt verify → sign JWT (30 min expiry, payload: `{sub, user_id, exp}`) → client stores token → sends as `Bearer` header on every request.

**Error format:** `{ "detail": "message" }` — Pydantic validation errors include field-level info automatically.

---

## 6. Core Algorithms

### Adaptive difficulty
```
get_difficulty(user, topic):
    stats = topic_performance[topic]
    if stats missing or attempts < 3:  return user.current_skill_level
    if accuracy ≥ 80%:                 return "advanced"
    if accuracy ≥ 60%:                 return "intermediate"
    else:                              return "beginner"
```
Topic-specific, not global. Falls back to overall skill when data is thin. O(1).

### Skill score (0–100)
```
score = accuracy × 0.4
      + min(attempts/100, 1) × 10          // volume
      + min(streak/30, 1) × 20             // consistency
      + (accuracy/100) × 30                // difficulty proxy

< 40  → Beginner
40–69 → Intermediate
≥ 70  → Advanced
```

### Weak area detection
Flag any topic where `attempts ≥ 3` and `accuracy < 50%`. Runs after every submission. O(n) over practiced topics.

### Streak logic
```
if last_practice == today:    do nothing
if last_practice == yesterday: streak += 1; update longest if needed
else:                          streak = 1
```

### AI context builder
Before calling the LLM, the system packages: the user's weak topic names, recent wrong-answer patterns (topic + difficulty), and the target difficulty. This goes into the prompt so generated questions are targeted, not random.

---

## 7. UI Design

### Design tokens
- **Primary:** `#0ea5e9` · **Success:** `#10b981` · **Error:** `#ef4444`
- **Font:** System stack, 16px base
- **Cards:** 8px radius · **Spacing:** 4/8/16/24/32px scale

### Page layouts (responsive: mobile-first)

**Dashboard** — 4 stat cards across the top, then weak areas + domain performance side by side (stacks on mobile). One CTA to start practice.

**Practice** — Question text → answer textarea → hint button with counter → submit. Result screen overlays with feedback, correct answer, explanation, and a "Next" button.

**Analytics** — Bar chart (domain comparison), pie chart (correct/incorrect), line chart (recent trend), activity table below. All charts via Recharts.

### Breakpoints
Mobile <768px → single column, stacked cards. Tablet 768–1024px → 2-col where it helps. Desktop >1024px → full layout, max-width 1280px.

---

## 8. Security

| Layer | What's done |
|-------|-------------|
| Passwords | bcrypt, cost factor 12, salted automatically |
| Tokens | JWT HS256, 30-min expiry, secret in `.env` only |
| Input | Pydantic validates all request bodies server-side |
| DB | SQLAlchemy ORM → parameterized queries, no raw SQL |
| CORS | Explicit origin allowlist |
| API keys | Server-side only, never sent to frontend |
| Data isolation | Every query filters by the authenticated `user_id` |

**Not yet implemented (post-hackathon):** rate limiting, CSRF headers, CSP, pen testing.

---

## 9. Deployment

**Dev:** `uvicorn` on `:8000`, Vite on `:5173`, SQLite file locally. Run with `python main.py` + `npm run dev`.

**Prod (recommended):**
```
Vercel (or Netlify)   → React SPA, static hosting
Railway (or Heroku)   → FastAPI backend
Heroku Postgres       → Production DB (or Railway's built-in Postgres)
```
All secrets via platform env vars. HTTPS everywhere. CI: run `pytest` on push, deploy on green.

---

## 10. Design Decisions

| Decision | Chosen | Why not alternatives |
|----------|--------|----------------------|
| Dual AI (Claude + Gemini) | Both | Claude = quality; Gemini = free tier. Covering both makes the demo accessible and the product flexible |
| SQLite → Postgres | Phased | Zero-config for hackathon speed; clean migration path via SQLAlchemy for production |
| JWT auth | Stateless tokens | No shared session store needed; scales horizontally; short expiry limits risk |
| JSON fields in DB | Flexible metrics | Avoids 3–4 extra join tables; read-heavy pattern makes it a net win |
| React hooks (no Redux) | Local state only | State is shallow and not shared across distant components; hooks are enough |
| Monorepo, flat backend | Single FastAPI app | Microservices would be overkill at this scale; easy to split later if needed |
