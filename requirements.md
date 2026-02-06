# Adaptive Learning System — Requirements

---

## Problem Statement

Traditional e-learning platforms throw static question banks at everyone — beginner and expert alike get the same content. Students waste time on questions that are either too easy (no growth) or too hard (frustration and churn). There's no adaptive targeting of weak areas, no intelligent progression, and no personalized feedback loop. We're solving this with an AI-powered system that generates questions calibrated to *your* current skill level, focuses on *your* weak topics, and adjusts difficulty in real-time as you improve.

## Target Users

| User Type | Need | Frequency |
|-----------|------|-----------|
| **Self-Learners** | Personalized progression without course structure | Daily–Weekly |
| **Students** | Exam prep, domain-specific practice (DSA, Math, Cloud) | Multiple/week |
| **Job Seekers** | Technical interview readiness, weak-area identification | Daily, intensive |
| **Bootcamp Grads** | Fill knowledge gaps post-graduation | Weekly |

**Primary:** Ages 18–35, technical careers, English proficiency. Free tier via Gemini removes cost barrier.

---

## 1. What We're Building

An AI-powered platform that generates **personalized practice questions** adapted to each user's skill level and weak areas. It closes the gap traditional e-learning leaves open: questions that are actually calibrated to *you*.

**5 domains:** DSA · Programming · Cloud · Math · Aptitude

---

## 2. Functional Requirements

### 2.1 Auth & Profiles
- Register with username / email / password (bcrypt, 6 char min)
- JWT auth (30-min expiry), secure session management
- Select & update preferred domain; persists across sessions

### 2.2 Question Generation (Core)
- LLM generates questions in valid JSON: `question_text`, `correct_answer`, `hints[3]`, `explanation`, `tags`
- **Adaptive difficulty:** topic-specific, based on last 3+ attempts
  - Accuracy ≥80% → advance · 60–80% → hold · <60% → drop
  - Falls back to overall skill if topic data is thin
- **Weak-area targeting:** auto-surfaces topics with <50% accuracy in prompts
- User can pick a topic or let the system choose

### 2.3 Answer & Feedback Loop
- Case-insensitive exact-match validation (<1s)
- AI-generated feedback (2–4 sentences): encouragement if correct, misconception correction if wrong
- Full explanation + correct answer shown on every submission
- Time-per-question tracked in seconds

### 2.4 Progressive Hints
- 3 hints per question, increasing in specificity, revealed one at a time
- Hint usage count stored per submission for analytics

### 2.5 Analytics & Skill Score
- **Skill Score (0–100):** accuracy (40%) + volume (10%) + consistency (20%) + difficulty (30%)
  - <40 → Beginner · 40–69 → Intermediate · 70+ → Advanced
- Weak topics flagged when accuracy <50% (min 3 attempts)
- Learning streak: consecutive days tracked; resets on a missed day
- Dashboard: stat cards, weak areas, domain breakdown, activity history
- Charts: bar (domain), pie (correct/incorrect), line (trend)

### 2.6 UI
- Responsive: mobile 320px+ · tablet 768px+ · desktop 1024px+
- Pages: Login, Register, Dashboard, Practice, Analytics
- Nav bar with active-page indicator, user info, logout

---

## 3. Non-Functional Requirements

| Area | Requirement |
|------|-------------|
| **Performance** | Question gen <5s · Submission <1s · Analytics load <500ms · Nav <200ms |
| **Security** | JWT + bcrypt (cost 12+) · ORM prevents SQL injection · Input sanitization (XSS) · API keys in .env only |
| **Reliability** | Graceful fallback if AI API is down · Auto-retry transient failures · ACID transactions |
| **Usability** | 3-click rule · First practice in <5 min, no training needed |
| **Browsers** | Chrome, Firefox, Safari, Edge — latest 2 versions each |
| **Code Quality** | 70%+ test coverage · Modular architecture · OpenAPI docs |

---

## 4. Tech Stack

| Layer | Choice |
|-------|--------|
| **Backend** | Python 3.9+ · FastAPI · SQLAlchemy 2.0 · Uvicorn |
| **Frontend** | React 18 · Vite · Tailwind CSS · Axios · Recharts |
| **Database** | SQLite (dev) → PostgreSQL 15+ (prod) |
| **AI APIs** | Google Gemini API (free tier) |
| **Auth** | JWT + bcrypt |

---

## 5. Data Model (Core Entities)

```
User          → username, email, hashed_password, skill_level, preferred_domain
Topic         → name, domain, difficulty_range
Question      → topic, difficulty, text, correct_answer, hints[], explanation, tags[]
Submission    → user, question, answer, is_correct, time_taken, hints_used, feedback
UserAnalytics → accuracy, skill_score, domain_stats, topic_performance, weak_topics, streak
```

**Storage estimate:** ~250 MB per 1,000 active users/year

---

## 6. API Endpoints Quick Reference

**Base URL:** `http://localhost:8000/api` (dev) | `https://your-domain.com/api` (prod)

### Authentication
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | `/users` | — | Register new user |
| POST | `/login` | — | Login → returns JWT + user object |

### Topics & Domains
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| GET | `/topics` | ✓ | List all topics (filterable by `?domain=DSA`) |
| GET | `/domains` | ✓ | List available domains |

### Questions
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | `/questions/generate` | ✓ | Generate adaptive question (optional: topic_id, difficulty) |
| GET | `/questions/:id/hint` | ✓ | Get progressive hint (query: `?hint_index=0`) |

### Submissions
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | `/submissions` | ✓ | Submit answer → returns feedback, correct answer, explanation |

### Analytics
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| GET | `/analytics/:user_id` | ✓ | Full analytics: skill score, domain stats, weak areas, streaks |
| GET | `/users/:user_id/history` | ✓ | Paginated submission history (query: `?limit=20`) |

**Auth:** JWT Bearer token in `Authorization` header  
**Format:** JSON request/response  
**Errors:** Standard HTTP codes + `{ "detail": "message" }` format

---

**7.Assumptions:**
- Users have broadband internet + modern browser
- English-only content (Phase 1)
- AI APIs remain accessible; dual-API support mitigates risk
- Free-tier API limits are sufficient for the demo

---

## 8. Key Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| AI API downtime | API support (Gemini) + cached fallback questions |
| Rate-limit hit during demo | Request queuing + user notification |
| SQLite write contention | Migrate to PostgreSQL before scaling |
| Low question quality | 95% relevance target; structured JSON prompts |
# Adaptive Learning System — Requirements

---

## Problem Statement

Traditional e-learning platforms throw static question banks at everyone — beginner and expert alike get the same content. Students waste time on questions that are either too easy (no growth) or too hard (frustration and churn). There's no adaptive targeting of weak areas, no intelligent progression, and no personalized feedback loop. We're solving this with an AI-powered system that generates questions calibrated to *your* current skill level, focuses on *your* weak topics, and adjusts difficulty in real-time as you improve.

## Target Users

| User Type | Need | Frequency |
|-----------|------|-----------|
| **Self-Learners** | Personalized progression without course structure | Daily–Weekly |
| **Students** | Exam prep, domain-specific practice (DSA, Math, Cloud) | Multiple/week |
| **Job Seekers** | Technical interview readiness, weak-area identification | Daily, intensive |
| **Bootcamp Grads** | Fill knowledge gaps post-graduation | Weekly |

**Primary:** Ages 18–35, technical careers, English proficiency. Free tier via Gemini removes cost barrier.

---

## 1. What We're Building

An AI-powered platform that generates **personalized practice questions** adapted to each user's skill level and weak areas. It closes the gap traditional e-learning leaves open: questions that are actually calibrated to *you*.

**5 domains:** DSA · Programming · Cloud · Math · Aptitude

---

## 2. Functional Requirements

### 2.1 Auth & Profiles
- Register with username / email / password (bcrypt, 6 char min)
- JWT auth (30-min expiry), secure session management
- Select & update preferred domain; persists across sessions

### 2.2 Question Generation (Core)
- LLM generates questions in valid JSON: `question_text`, `correct_answer`, `hints[3]`, `explanation`, `tags`
- **Adaptive difficulty:** topic-specific, based on last 3+ attempts
  - Accuracy ≥80% → advance · 60–80% → hold · <60% → drop
  - Falls back to overall skill if topic data is thin
- **Weak-area targeting:** auto-surfaces topics with <50% accuracy in prompts
- User can pick a topic or let the system choose

### 2.3 Answer & Feedback Loop
- Case-insensitive exact-match validation (<1s)
- AI-generated feedback (2–4 sentences): encouragement if correct, misconception correction if wrong
- Full explanation + correct answer shown on every submission
- Time-per-question tracked in seconds

### 2.4 Progressive Hints
- 3 hints per question, increasing in specificity, revealed one at a time
- Hint usage count stored per submission for analytics

### 2.5 Analytics & Skill Score
- **Skill Score (0–100):** accuracy (40%) + volume (10%) + consistency (20%) + difficulty (30%)
  - <40 → Beginner · 40–69 → Intermediate · 70+ → Advanced
- Weak topics flagged when accuracy <50% (min 3 attempts)
- Learning streak: consecutive days tracked; resets on a missed day
- Dashboard: stat cards, weak areas, domain breakdown, activity history
- Charts: bar (domain), pie (correct/incorrect), line (trend)

### 2.6 UI
- Responsive: mobile 320px+ · tablet 768px+ · desktop 1024px+
- Pages: Login, Register, Dashboard, Practice, Analytics
- Nav bar with active-page indicator, user info, logout

---

## 3. Non-Functional Requirements

| Area | Requirement |
|------|-------------|
| **Performance** | Question gen <5s · Submission <1s · Analytics load <500ms · Nav <200ms |
| **Security** | JWT + bcrypt (cost 12+) · ORM prevents SQL injection · Input sanitization (XSS) · API keys in .env only |
| **Reliability** | Graceful fallback if AI API is down · Auto-retry transient failures · ACID transactions |
| **Usability** | 3-click rule · First practice in <5 min, no training needed |
| **Browsers** | Chrome, Firefox, Safari, Edge — latest 2 versions each |
| **Code Quality** | 70%+ test coverage · Modular architecture · OpenAPI docs |

---

## 4. Tech Stack

| Layer | Choice |
|-------|--------|
| **Backend** | Python 3.9+ · FastAPI · SQLAlchemy 2.0 · Uvicorn |
| **Frontend** | React 18 · Vite · Tailwind CSS · Axios · Recharts |
| **Database** | SQLite (dev) → PostgreSQL 15+ (prod) |
| **AI APIs** | Google Gemini API (free tier) |
| **Auth** | JWT + bcrypt |

---

## 5. Data Model (Core Entities)

```
User          → username, email, hashed_password, skill_level, preferred_domain
Topic         → name, domain, difficulty_range
Question      → topic, difficulty, text, correct_answer, hints[], explanation, tags[]
Submission    → user, question, answer, is_correct, time_taken, hints_used, feedback
UserAnalytics → accuracy, skill_score, domain_stats, topic_performance, weak_topics, streak
```

**Storage estimate:** ~250 MB per 1,000 active users/year

---

## 6. API Endpoints Quick Reference

**Base URL:** `http://localhost:8000/api` (dev) | `https://your-domain.com/api` (prod)

### Authentication
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | `/users` | — | Register new user |
| POST | `/login` | — | Login → returns JWT + user object |

### Topics & Domains
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| GET | `/topics` | ✓ | List all topics (filterable by `?domain=DSA`) |
| GET | `/domains` | ✓ | List available domains |

### Questions
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | `/questions/generate` | ✓ | Generate adaptive question (optional: topic_id, difficulty) |
| GET | `/questions/:id/hint` | ✓ | Get progressive hint (query: `?hint_index=0`) |

### Submissions
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | `/submissions` | ✓ | Submit answer → returns feedback, correct answer, explanation |

### Analytics
| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| GET | `/analytics/:user_id` | ✓ | Full analytics: skill score, domain stats, weak areas, streaks |
| GET | `/users/:user_id/history` | ✓ | Paginated submission history (query: `?limit=20`) |

**Auth:** JWT Bearer token in `Authorization` header  
**Format:** JSON request/response  
**Errors:** Standard HTTP codes + `{ "detail": "message" }` format

---

**7.Assumptions:**
- Users have broadband internet + modern browser
- English-only content (Phase 1)
- AI APIs remain accessible; dual-API support mitigates risk
- Free-tier API limits are sufficient for the demo

---

## 8. Key Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| AI API downtime | API support (Gemini) + cached fallback questions |
| Rate-limit hit during demo | Request queuing + user notification |
| SQLite write contention | Migrate to PostgreSQL before scaling |
| Low question quality | 95% relevance target; structured JSON prompts |
