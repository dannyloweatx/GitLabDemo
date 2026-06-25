# Duo Agent Platform — Demo Narrative (Ultimate Context)

**You cannot fully demo Duo Agent Platform on a Free GitLab.com account** without purchased credits/tier. This script teaches you to deliver a **value-based walkthrough** using documentation, diagrams, and "on your Ultimate subscription" language — exactly what a CSM does before enablement sessions.

**Duration:** 7–10 minutes  
**Placement:** After CI/CD demo, after summarizing customer pain

---

## Opening Bridge

**Say:**
> "CI/CD is the engine — Duo Agent Platform is how Ultimate customers accelerate the **whole** software lifecycle, not just writing code. Since you're on Ultimate, your teams have access to specialized AI agents that understand your GitLab project context — pipelines, merge requests, issues, and security findings. Let me walk through how that shows up in day-to-day work."

---

## Concept 1: From Chat to Agent Platform (1 min)

**Say:**
> "Many teams start with **Duo Chat** — asking questions in natural language inside GitLab. Agent Platform evolves that into **multiple specialized agents** working asynchronously alongside your team — like having a pipeline expert, reviewer, and planner available 24/7 with access to your repo context."

**Key phrase:** Many-to-many collaboration — developers + multiple agents, not just 1:1 autocomplete.

---

## Concept 2: Why Context Matters (2 min)

**Draw or describe this flow:**

```
Developer pushes code
        ↓
Pipeline fails ←── Duo "Fix CI/CD Pipeline Flow" sees .gitlab-ci.yml + job log
        ↓
MR opened ←── "Code Review Flow" checks standards + suggests improvements
        ↓
Security scan flags issue ←── Ultimate: SAST resolution flows (high-level)
```

**Say:**
> "Generic AI doesn't know your pipeline failed on `test-job2` or that your team requires two approvals. GitLab agents pull context from **your** project — that's why we establish CI foundations first; better data, better AI outcomes."

**CTO sound bite — AI paradox:**
> "AI can make coding faster, but coding is a fraction of delivery time. Agent Platform targets review, CI fixes, planning, and security — where cycle time actually lives."

---

## Concept 3: Flows to Highlight (Pick 2–3 Based on Discovery)

| Flow / Agent | When to mention | Value statement |
|--------------|-----------------|-----------------|
| **Fix CI/CD Pipeline Flow** | Flaky/failing pipelines | "Reduces time spent debugging YAML and logs" |
| **Code Review Flow** | Inconsistent MR quality | "Scales review standards across 500 devs" |
| **Convert to GitLab CI/CD Flow** | Jenkins migration | "Accelerates migration, reduces dual-tool period" |
| **Developer Flow** | Issue → MR toil | "Turns issues into actionable MRs faster" |
| **Software Development Flow** | Complex features | "Plans multi-step work before executing" |
| **Planner Agent** | Backlog chaos | "Connects planning to delivery in one platform" |
| **Custom agents + AGENTS.md** | Mature teams | "Encodes your conventions for AI to follow" |

**Example (Dev Lead pain = pipeline failures):**
> "When a job fails, instead of a developer scrolling logs for 30 minutes, **Fix CI/CD Pipeline Flow** analyzes the failure in context of your configuration and suggests a fix — often as a merge request. Your team stays in GitLab; no copy-paste to external chat tools."

**Example (Dev Manager pain = inconsistent reviews):**
> "**Code Review Flow** automates first-pass review against your standards — not to replace humans, but to free senior devs for architectural feedback."

**Example (CTO pain = AI governance):**
> "Ultimate gives you **agent tool governance** and **AI audit events** — sensitive agent actions can require human approval, and you have a compliance trail. That matters when rolling AI to 500 users."

---

## Concept 4: Credits & Rollout (1 min — if asked)

**Say:**
> "Duo Agent Platform uses **GitLab Credits** — Ultimate includes credits per user monthly. I'd recommend a **pilot squad** measure consumption and value before org-wide rollout. We track time saved on pipeline recovery, review turnaround, and developer satisfaction — not just 'AI usage'."

Don't quote exact dollar amounts unless you've verified current pricing docs.

---

## Visual Demo Options (Free Account)

Use one or more:

1. **Docs walkthrough** — Share screen on https://docs.gitlab.com/user/duo_agent_platform/ (feature table)
2. **Blog** — GitLab Duo Agent Platform getting started guide (search "Duo Agent Platform complete getting started guide")
3. **IDE extension** — If you installed GitLab VS Code extension, show Duo Chat panel (limited on Free, but shows UX)
4. **Whiteboard** — Draw agent + human parallel work (often impresses in panel format)

**Honest framing:**
> "I don't have Ultimate enabled in my practice environment, but on your tenant you'd access this from [GitLab UI / IDE / CLI]. I'd schedule a dedicated Duo enablement with your pilot team once CI baselines are in place."

---

## Duo Demo Close

**Say:**
> "Recommended sequence: **weeks 1–8** nail CI on a pilot, **weeks 8–12** turn on Fix CI/CD and Code Review Flow for that same pilot, measure cycle time, then expand. That way AI investment ties to metrics your CTO already cares about."

**Ask:**
> "Which workflow would save your team the most time tomorrow — pipeline fixes, code review, or migration off your current CI tool?"

---

## Duo Q&A Prep

| Question | Answer direction |
|----------|------------------|
| "Is AI writing code into production?" | Agents propose changes via MRs; humans approve; governance policies available |
| "Does it work with self-managed?" | Yes — GitLab.com, Self-Managed, Dedicated (check version 18.8+ for GA) |
| "How is this different from Copilot?" | Copilot = inline code; Duo Agent Platform = orchestrated agents across GitLab SDLC with project context |
| "We need IP protection" | Point to self-hosted AI gateway option, audit logs, tool governance — offer follow-up with security architect |
| "Devs won't trust AI reviews" | Position as first pass; humans remain decision-makers; pilot proves quality |

---

## Reference

- Docs: https://docs.gitlab.com/user/duo_agent_platform/
- Press release (GA Jan 2026): https://about.gitlab.com/press/releases/2026-01-15-gitlab-announces-duo-agent-platform-general-availability/
