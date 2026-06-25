# Duo Agent Platform Study Cheatsheet

For the interview scenario (Ultimate customer asking about AI productivity). You explain **value and workflow** — not model internals.

---

## What Is GitLab Duo Agent Platform?

An **AI-native orchestration layer** embedded in GitLab where **multiple specialized agents** collaborate with developers across the SDLC — planning, coding, review, CI/CD, security.

**Evolution:**
- **Duo Chat / Code Suggestions** → 1:1 developer assistance
- **Duo Agent Platform** → many-to-many: teams + multiple agents working in parallel on repo-aware tasks

**Tier:** Premium and Ultimate (interview customer has Ultimate)

**Docs:** https://docs.gitlab.com/user/duo_agent_platform/

---

## Why GitLab's Position Is Different

| Generic AI tool | GitLab Duo Agent Platform |
|-----------------|---------------------------|
| No project context | Reads MRs, pipelines, issues, scan results |
| Copy-paste between tools | Stays inside DevSecOps workflow |
| Code-only focus | Full lifecycle: plan → verify → release → secure |

**CSM line:** "Duo isn't a bolt-on chatbot — it's wired into where work already happens."

---

## Key Agents & Flows (GA — Know These Names)

| Name | What it does | Best for persona |
|------|--------------|------------------|
| **Duo Chat (agentic)** | Q&A, create/edit files with context | Dev Lead — daily questions |
| **Code Suggestions** | Inline code completion | Dev Lead |
| **Fix CI/CD Pipeline Flow** | Diagnose/fix failing pipelines | Dev Lead — #1 demo narrative |
| **Code Review Flow** | Automated review against standards | Dev Manager — consistency |
| **Convert to GitLab CI/CD Flow** | Migrate legacy CI config | Dev Lead + Manager — migration |
| **Developer Flow** | Issue → MR automation | Dev Manager — throughput |
| **Software Development Flow** | Multi-step plan then execute | Dev Lead — complex work |
| **Planner Agent** | Plan/prioritize/track work | Dev Manager |
| **Data Analyst Agent** | Metrics/insights from dev data | CTO — ROI storytelling |
| **Custom agents** | Team-specific automation | Mature adoption phase |

**Ultimate-only examples (high level):** Security Analyst Agent, SAST vulnerability resolution flows.

---

## Beta Features Worth Mentioning (Governance / Maturity)

| Feature | Value |
|---------|-------|
| **Agent tool governance** | Human approval before sensitive agent actions |
| **AI audit event report** | Compliance trail of agent activity |
| **Improve CI/CD setup** | MR with suggested pipeline improvements |
| **AGENTS.md / project context** | Documents conventions for agents |
| **Custom flows** | Chain agents for business processes |

---

## GitLab Credits (High Level)

- Usage-based billing for Agent Platform capabilities
- Premium/Ultimate subscriptions include **monthly credits per user**
- Pilot first; measure consumption before org-wide rollout
- Don't memorize pricing — say "included credits with Ultimate, we track usage in enablement"

---

## The AI Paradox (For CTO)

Developers report large gains in **coding** speed with AI, but coding is ~**20%** of software delivery time. Without accelerating review, CI, testing, and security, **overall delivery speed** gains stay incremental.

**Agent Platform thesis:** Spread AI impact across the whole lifecycle.

Source: GitLab Jan 2026 GA press release — use concept, not exact stats, unless confident.

---

## Recommended Rollout (CSM View)

```
1. Pilot team with working CI/CD
2. Enable Duo Chat + Code Suggestions (adoption)
3. Add Fix CI/CD Flow (quick win — visible time saved)
4. Add Code Review Flow (scale standards)
5. Introduce custom agents / governance (enterprise scale)
```

**Anti-pattern:** Turn on all AI for 500 users day one with no CI foundation or governance → shadow AI tools, trust issues, unclear ROI.

---

## Governance Talking Points (CTO)

- Agents propose changes via **merge requests** — humans merge
- **Tool governance** gates risky operations
- **Audit events** for compliance reviews
- Self-hosted AI gateway option for data residency (mention as follow-up resource)

---

## Duo vs. Competitors (Simple)

| Tool | Gap |
|------|-----|
| GitHub Copilot | Strong code assist; less native SDLC orchestration in one platform |
| ChatGPT / external LLM | No native GitLab pipeline/MR/security context |
| GitLab Duo | Context + workflow + governance in Ultimate investment they already made |

Stay consultative — don't trash competitors.

---

## 3 Duo Sound Bites to Memorize

1. **Context:** "Agents know your pipeline failed on job X — not just generic coding tips."
2. **Scale:** "Code Review Flow scales your senior dev standards to every MR."
3. **ROI:** "We pilot on one squad, measure cycle time and pipeline MTTR, then expand — same playbook as CI adoption."

---

## Self-Quiz

1. Why establish CI/CD before broad Duo rollout?
2. Name two flows that help a team migrating from Jenkins.
3. What would you tell a CTO worried about AI compliance?
4. What's the difference between Duo Chat and Agent Platform?

<details>
<summary>Answers</summary>

1. Agents need project context (pipelines, MRs); broken CI = weak signals; foundations first.
2. Convert to GitLab CI/CD Flow; Fix CI/CD Pipeline Flow; Improve CI/CD setup (beta).
3. Agent tool governance, AI audit events, MR-based approvals, optional self-hosted AI gateway — offer security follow-up.
4. Chat = 1:1 assist; Agent Platform = multiple specialized agents orchestrated across SDLC asynchronously.

</details>

---

## Resources

- [Duo Agent Platform docs](https://docs.gitlab.com/user/duo_agent_platform/)
- [Getting started guide (blog)](https://about.gitlab.com/blog/gitlab-duo-agent-platform-complete-getting-started-guide/)
- [GA announcement](https://about.gitlab.com/press/releases/2026-01-15-gitlab-announces-duo-agent-platform-general-availability/)
