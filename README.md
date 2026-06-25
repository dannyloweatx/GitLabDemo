# GitLab CSM Panel Interview — Prep Package

**Scenario:** Early-stage customer meeting · GitLab Ultimate · 500 licensed users · CI/CD refresher + Duo Agent Platform for productivity

**Your profile:** New to GitLab · GitLab.com Free account · 2 days to prepare · Moderate hands-on comfort

---

## What GitLab Is Evaluating

They are **not** testing whether you are a GitLab expert. They want to see:

| Skill | What "good" looks like |
|-------|------------------------|
| **Discovery** | Structured questions that uncover goals, pain, and constraints — not a feature dump |
| **Business outcomes** | You connect CI/CD and AI to delivery speed, quality, risk, and cost |
| **Consultative leadership** | You facilitate; the panel talks more than you present |
| **Adoption thinking** | A phased path from foundations → scale → AI acceleration |
| **Demo ability** | Short, purposeful walkthrough tied to what you learned in discovery |

---

## Package Contents

| File | Purpose |
|------|---------|
| [docs/01-interview-brief.md](docs/01-interview-brief.md) | Scenario, personas, 60-min agenda |
| [docs/02-discovery-guide.md](docs/02-discovery-guide.md) | Discovery framework + questions by persona |
| [docs/03-customer-journey.md](docs/03-customer-journey.md) | Recommended adoption path (CI/CD → Duo) |
| [docs/04-demo-script-cicd.md](docs/04-demo-script-cicd.md) | Step-by-step CI/CD demo (Free tier) |
| [docs/05-demo-narrative-duo.md](docs/05-demo-narrative-duo.md) | Duo Agent Platform talk track (Ultimate narrative) |
| [docs/06-study-ci-cd-cheatsheet.md](docs/06-study-ci-cd-cheatsheet.md) | CI/CD concepts you must know |
| [docs/07-study-duo-cheatsheet.md](docs/07-study-duo-cheatsheet.md) | Duo Agent Platform concepts |
| [docs/08-persona-talking-points.md](docs/08-persona-talking-points.md) | What Dev Lead, Dev Manager, CTO care about |
| [docs/09-meeting-agenda-template.md](docs/09-meeting-agenda-template.md) | Script for opening and closing the meeting |
| [docs/10-interview-day-checklist.md](docs/10-interview-day-checklist.md) | Day-of checklist + fallbacks |
| [docs/11-mock-panel-script.md](docs/11-mock-panel-script.md) | **Full 60-min mock panel** with sample persona answers |
| [demo/README-setup.md](demo/README-setup.md) | Set up your practice project |
| [demo/.gitlab-ci.yml](demo/.gitlab-ci.yml) | Pipeline file to copy into GitLab |

---

## 2-Day Study Plan

### Day 1 — Foundations + Hands-On (≈4–5 hours)

| Block | Time | Activity |
|-------|------|----------|
| **1** | 45 min | Read `01-interview-brief`, `08-persona-talking-points`, `06-study-ci-cd-cheatsheet` |
| **2** | 60 min | Set up demo project per `demo/README-setup.md`; run pipeline twice |
| **3** | 60 min | Walk through `04-demo-script-cicd.md` out loud; practice explaining each YAML section |
| **4** | 45 min | Study `02-discovery-guide`; write 3 questions you'd ask each persona |
| **5** | 30 min | Read `03-customer-journey`; sketch adoption phases on one page |

**Day 1 exit criteria:** Pipeline runs green; you can explain stages/jobs/runners without reading notes.

---

### Day 2 — Integration + Mock Interview (≈4–5 hours)

| Block | Time | Activity |
|-------|------|----------|
| **1** | 45 min | Study `07-study-duo-cheatsheet` + `05-demo-narrative-duo.md` |
| **2** | 60 min | Full mock: 60 min timed run using `11-mock-panel-script` + `09-meeting-agenda-template` |
| **3** | 45 min | Practice live YAML edit (add a `lint` job) — see demo script "Stretch task" |
| **4** | 30 min | Review `10-interview-day-checklist`; prepare 2 customer stories (even hypothetical) |
| **5** | 30 min | Light review only — no cramming |

**Day 2 exit criteria:** You can run discovery → journey → demo → Q&A in under 60 min with smooth transitions.

---

## Recommended 60-Minute Flow

```
0:00–0:05   Opening + agenda + success criteria for today
0:05–0:25   Discovery (you ask; panel answers)
0:25–0:30   Summarize back what you heard + propose focus
0:30–0:45   CI/CD demo (live on GitLab.com Free)
0:45–0:52   Duo Agent Platform narrative (Ultimate customer context)
0:52–0:58   Adoption path recommendation
0:58–1:00   Next steps + Q&A
```

Adjust based on panel energy — if discovery runs long, shorten demo; always summarize before showing anything.

---

## Free Account vs. Ultimate Scenario

Your GitLab.com **Free** account fully supports the **CI/CD demo**. Duo Agent Platform requires **Premium/Ultimate** — use the narrative in `05-demo-narrative-duo.md` and say:

> "On your Ultimate subscription, your team would see this in [specific UI location]. Let me walk through the workflow and value, and I can share enablement resources for a hands-on session with your admins."

This is honest, consultative, and expected for a CSM role.

---

## Quick Links (Bookmark These)

- [GitLab CI/CD docs](https://docs.gitlab.com/ci/)
- [First pipeline tutorial](https://docs.gitlab.com/ci/quick_start/)
- [Duo Agent Platform docs](https://docs.gitlab.com/user/duo_agent_platform/)
- [GitLab Customer Success Handbook — CI Adoption](https://handbook.gitlab.com/handbook/customer-success/csm/adoption-landing-zones/ci/)

Good luck — lead with curiosity and outcomes.
