# Adaptive Learning System — Requirements

**Version:** 1.0 | **Date:** Feb 2026 | **Status:** Final

---

## 1. What We're Building

An AI-powered platform that generates **personalized practice questions** adapted to each user's skill level and weak areas. It closes the gap traditional e-learning leaves open: questions that are actually calibrated to *you*.

**5 domains:** DSA · Programming · Cloud · Math · Aptitude

---

## 2. Business Goals & Success Metrics

| Goal | Metric |
|------|--------|
| Personalized learning that adapts in real-time | 90%+ questions feel appropriately challenging |
| Target weak areas to cut study time | Weak topics auto-identified after 3 attempts |
| Unlimited AI-generated content | <5s question generation, 95th percentile |
| Free option via Gemini API | No paywall, full feature parity |
| Scale for demo + beyond | 100+ concurrent users, 1000 req/min |

**Retention target:** 60%+ DAU return · **Usability target:** SUS score > 80

---

## 3. Functional Requirements

### 3.1 Auth & Profiles
- Register with username / email / password (bcrypt, 6 char min)
- JWT auth (30-min expiry), secure session management
- Select & update preferred domain; persists across sessions

### 3.2 Question Generation (Core)
- LLM generates questions in valid JSON: `question_text`, `correct_answer`, `hints[3]`, `explanation`, `tags`
- **Adaptive difficulty:** topic-specific, based on last 3+ attempts
  - Accuracy ≥80% → advance · 60–80% → hold · <60% → drop
  - Falls back to overall skill if topic data is thin
- **Weak-area targeting:** auto-surfaces topics with <50% accuracy in prompts
- User can pick a topic or let the system choose

### 3.3 Answer & Feedback Loop
- Case-insensitive exact-match validation (<1s)
- AI-generated feedback (2–4 sentences): encouragement if correct, misconception correction if wrong
- Full explanation + correct answer shown on every submission
- Time-per-question tracked in seconds

### 3.4 Progressive Hints
- 3 hints per question, increasing in specificity, revealed one at a time
- Hint usage count stored per submission for analytics

### 3.5 Analytics & Skill Score
- **Skill Score (0–100):** accuracy (40%) + volume (10%) + consistency (20%) + difficulty (30%)
  - <40 → Beginner · 40–69 → Intermediate · 70+ → Advanced
- Weak topics flagged when accuracy <50% (min 3 attempts)
- Learning streak: consecutive days tracked; resets on a missed day
- Dashboard: stat cards, weak areas, domain breakdown, activity history
- Charts: bar (domain), pie (correct/incorrect), line (trend)

### 3.6 UI
- Responsive: mobile 320px+ · tablet 768px+ · desktop 1024px+
- Pages: Login, Register, Dashboard, Practice, Analytics
- Nav bar with active-page indicator, user info, logout

---

## 4. Non-Functional Requirements

| Area | Requirement |
|------|-------------|
| **Performance** | Question gen <5s · Submission <1s · Analytics load <500ms · Nav <200ms |
| **Security** | JWT + bcrypt (cost 12+) · ORM prevents SQL injection · Input sanitization (XSS) · API keys in .env only |
| **Reliability** | Graceful fallback if AI API is down · Auto-retry transient failures · ACID transactions |
| **Usability** | 3-click rule · First practice in <5 min, no training needed |
| **Browsers** | Chrome, Firefox, Safari, Edge — latest 2 versions each |
| **Code Quality** | 70%+ test coverage · Modular architecture · OpenAPI docs |

---

## 5. Tech Stack

| Layer | Choice |
|-------|--------|
| **Backend** | Python 3.9+ · FastAPI · SQLAlchemy 2.0 · Uvicorn |
| **Frontend** | React 18 · Vite · Tailwind CSS · Axios · Recharts |
| **Database** | SQLite (dev) → PostgreSQL 15+ (prod) |
| **AI APIs** | Anthropic Claude API *or* Google Gemini API (free tier) |
| **Auth** | JWT + bcrypt |

---

## 6. Data Model (Core Entities)

```
User          → username, email, hashed_password, skill_level, preferred_domain
Topic         → name, domain, difficulty_range
Question      → topic, difficulty, text, correct_answer, hints[], explanation, tags[]
Submission    → user, question, answer, is_correct, time_taken, hints_used, feedback
UserAnalytics → accuracy, skill_score, domain_stats, topic_performance, weak_topics, streak
```

**Storage estimate:** ~250 MB per 1,000 active users/year

---

## 7. Constraints & Assumptions

**Constraints:**
- $0 budget — free-tier APIs and hosting only
- 2–4 week build window (hackathon timeline)
- Gemini free tier: 60 req/min (queue or notify if exceeded)
- SQLite breaks down at >100 concurrent writes → prod needs Postgres

**Assumptions:**
- Users have broadband internet + modern browser
- English-only content (Phase 1)
- AI APIs remain accessible; dual-API support mitigates risk
- Free-tier API limits are sufficient for the demo

---

## 8. Key Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| AI API downtime | Dual API support (Claude + Gemini) + cached fallback questions |
| Rate-limit hit during demo | Request queuing + user notification |
| SQLite write contention | Migrate to PostgreSQL before scaling |
| Low question quality | 95% relevance target; structured JSON prompts |
