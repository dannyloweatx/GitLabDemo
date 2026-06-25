# Discovery Guide

## Framework: GOAL → PAIN → CONTEXT → SUCCESS

Use this flow for the first 20 minutes. You drive; they talk 70% of the time.

| Phase | Your intent | Time |
|-------|-------------|------|
| **G**oals | Why CI/CD refresh? Why AI now? | 5 min |
| **P**ain | What's broken or inconsistent today? | 5 min |
| **C**ontext | Current tools, team structure, maturity | 5 min |
| **S**uccess | What does 90-day success look like? | 5 min |

---

## Opening Script (Memorize the Shape, Not Word-for-Word)

> "Thanks for making time. I know you asked for a CI/CD refresher and to explore how Duo can help with productivity — before we jump in, I'd love to understand where you are today so we focus on what matters most. I'll ask a few questions, summarize back, then we can walk through CI/CD and how AI fits your workflow. Does that work?"

---

## Universal Questions (All Personas)

Ask these first — they set the table for everyone.

1. **Trigger:** "What prompted this conversation right now — a specific initiative, incident, or milestone?"
2. **Scope:** "Which teams or applications should we focus on first — one pilot team or org-wide?"
3. **Current state:** "Walk me through what happens today when a developer pushes code — from commit to production."
4. **Tooling:** "What's running CI/CD today, if anything? GitLab CI, external tools, or a mix?"
5. **Adoption:** "Of the 500 licenses, roughly how many developers are active in GitLab weekly?"
6. **Success:** "If we're sitting here in 90 days and this went really well, what changed?"
7. **Constraints:** "Any hard constraints — compliance, release windows, hybrid/self-managed runners, legacy apps?"

**Listen for:** migration in progress, parallel CI tools, low license activation, AI governance concerns.

---

## Persona-Specific Questions

### Dev Lead (Technical depth, practitioner view)

| Question | Why you're asking |
|----------|-------------------|
| "What does your typical `.gitlab-ci.yml` look like — standardized template or per-repo?" | Maturity + sprawl |
| "Where do pipelines fail most often — build, test, deploy, or environment?" | Targeted enablement |
| "How are merge requests gated — required pipelines, approvals, security scans?" | Quality culture |
| "What's your local dev vs. CI parity — do devs trust pipeline results?" | Dev experience |
| "If you could fix one pipeline pain this quarter, what would it be?" | Prioritization hook |

**Follow-ups when they answer:**
- "How often does that happen?"
- "Who fixes it when it breaks — the author or a platform team?"

---

### Dev Manager (Team scale, process, consistency)

| Question | Why you're asking |
|----------|-------------------|
| "How many squads/repos are in scope — and do they share pipeline patterns?" | Standardization need |
| "How do you onboard a new developer to your delivery process today?" | Time-to-productivity |
| "What metrics do you track — lead time, deployment frequency, change failure rate?" | DORA / outcome alignment |
| "Where do teams duplicate effort — copy-pasting YAML, rebuilding the same jobs?" | CI components / templates opportunity |
| "What would 'consistent delivery' mean across your teams?" | Manager success definition |

**Follow-ups:**
- "Is that measured today or aspirational?"
- "Which team would be the best pilot — high visibility or friendly sandbox?"

---

### CTO (Strategy, ROI, risk)

| Question | Why you're asking |
|----------|-------------------|
| "What business outcomes drove the Ultimate investment — speed, security, consolidation, AI?" | Tie-back to purchase intent |
| "How does faster delivery connect to revenue, risk reduction, or cost this year?" | Executive language |
| "What's your appetite for AI in the SDLC — copilot-style assist vs. autonomous agents?" | Duo positioning |
| "What would make you confident this platform bet is working — board-level indicators?" | Success plan anchor |
| "Are there compliance or IP concerns with AI-generated code we should address early?" | Trust + governance |

**Follow-ups:**
- "Is consolidation of toolchain part of the ROI story?"
- "Who owns platform engineering vs. application teams?"

---

## Summarize Back (Critical — Do This Before Demo)

Template:

> "Let me reflect what I heard. Your near-term priority is **[goal]**, and the friction today is **[pain]**. You're **[context — e.g., migrating from Jenkins, 40% license activation]**, and success in 90 days looks like **[success metric]**. Given that, I'd suggest we focus the demo on **[CI topic]** and connect Duo to **[specific workflow — e.g., fixing failed pipelines, MR review]** rather than trying to cover everything. Does that match your expectations?"

---

## Discovery → Demo Bridge

| If they say… | Demo emphasis |
|--------------|---------------|
| "Pipelines are inconsistent" | Stages, templates, CI components mention |
| "Deploys are scary" | Environments, manual gates, deploy job |
| "CI is slow" | Parallel jobs, cache/artifacts mention |
| "Devs don't understand CI" | Simple YAML, pipeline visual, Duo "Fix CI/CD Pipeline Flow" |
| "We want AI productivity" | Duo flows after CI foundation — don't skip CI basics |
| "Security/compliance" | Ultimate value: SAST in pipeline, audit (high-level) |

---

## Objection Handling (Discovery Phase)

| Objection | Response shape |
|-----------|----------------|
| "We still use Jenkins" | "Many customers run hybrid during migration — what's still on Jenkins and what's the timeline to consolidate?" |
| "Teams aren't using GitLab" | "That's common early on — what's blocking activation: training, workflow fit, or leadership sponsorship?" |
| "AI makes me nervous" | "Valid concern — Ultimate gives you governance options. What policies would you need before expanding Duo usage?" |
| "We don't have time for CI standards" | "Short-term pain of standardizing vs. long-term cost of every team inventing their own — where's the biggest fire today?" |

---

## Practice Exercise (15 min)

Write answers **as if you are the panel** for a fictional company:

- Industry: fintech
- 500 users, ~200 active
- Migrating from Jenkins
- CTO wants faster releases; Dev Lead tired of flaky tests; Dev Manager wants squad consistency

Then practice your summarize-back in 60 seconds.
