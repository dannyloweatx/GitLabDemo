# Customer Journey — Adoption Path

## Guiding Principle

**CI/CD foundations first, Duo acceleration second.**

AI amplifies good workflows; it doesn't fix absent pipelines. For an early-stage Ultimate customer with 500 users, GitLab CSM thinking follows: **Onboarding → Implementation → Adoption → Optimize/Grow**.

---

## Phase Overview

```mermaid
flowchart LR
    A[Phase 1<br/>Align & Activate] --> B[Phase 2<br/>CI Foundations]
    B --> C[Phase 3<br/>CD & Quality]
    C --> D[Phase 4<br/>Duo Acceleration]
    D --> E[Phase 5<br/>Scale & Optimize]
```

| Phase | Timeline | Objective | Key signals |
|-------|----------|-----------|-------------|
| **1. Align & Activate** | Weeks 1–4 | Success plan, champions, license activation | Executive sponsor, pilot team named |
| **2. CI Foundations** | Weeks 4–10 | Reliable build/test pipelines on GitLab CI | >60% repos with CI, green pipeline rate improving |
| **3. CD & Quality** | Weeks 10–16 | Deploy automation, environments, MR quality gates | Deploy frequency up, rollback process exists |
| **4. Duo Acceleration** | Weeks 12–20 | AI assists high-friction workflows | Duo usage, time saved on MR review / CI fixes |
| **5. Scale & Optimize** | Ongoing | Templates, components, metrics, expand teams | 80%+ license activation, DORA trends positive |

Phases overlap — start Duo conversations in Phase 2, but **pilot Duo on teams that already have working CI**.

---

## Phase 1: Align & Activate (Weeks 1–4)

**Business outcome:** Everyone agrees what "success" means and who owns it.

| Activity | Owner | Deliverable |
|----------|-------|-------------|
| Executive kickoff / success plan | CSM + CTO | 90-day goals, metrics, risks |
| License activation campaign | Dev Manager + IT | Target: 50%+ active in 30 days |
| Identify pilot team (1–2 squads) | Dev Lead + Manager | 5–15 repos, friendly stakeholders |
| Document current CI landscape | Platform/Dev Lead | "What runs where" inventory |
| Enablement plan | CSM | Workshop calendar, office hours |

**Talk track for CTO:**
> "Before we optimize pipelines, we align on outcomes and activate your investment — unused licenses don't deliver ROI."

**Milestone:** Success plan signed off; pilot team committed.

---

## Phase 2: CI Foundations (Weeks 4–10)

**Business outcome:** Developers trust GitLab CI for build and test on every MR.

### Recommended sequence

1. **First pipeline** — Simple `build → test` on default branch and MRs
2. **MR workflow** — Required pipeline before merge
3. **Standard template** — Shared `.gitlab-ci.yml` template or CI component for pilot repos
4. **Runners** — Confirm SaaS runners or register group runners if needed
5. **Observability** — Pipeline failure notifications, basic dashboard

### Technical foundations to establish

| Concept | Why it matters |
|---------|----------------|
| Stages & jobs | Predictable workflow |
| Artifacts | Pass build output to test/deploy |
| Cache | Faster feedback loops |
| `rules` | Control when pipelines run |
| Variables | Secrets and environment config |

### Common early pitfalls (call these out proactively)

- Every repo invents its own YAML → **templates/components**
- No required MR pipelines → **quality escapes**
- Long sequential pipelines → **parallel test jobs, `needs` keyword later**

**Milestone:** Pilot team: 100% of repos with CI; MR merge requires green pipeline.

---

## Phase 3: CD & Quality (Weeks 10–16)

**Business outcome:** Repeatable, controlled releases with less manual toil.

| Step | Description |
|------|-------------|
| Environment strategy | dev → staging → production in GitLab |
| Deploy jobs | Manual or automatic with approval gates |
| Rollback plan | Documented, tested once |
| Security in pipeline | SAST/dependency scan (Ultimate differentiator) |
| Release tagging | Connect commits to deployments |

**Talk track for Dev Manager:**
> "Consistency across squads comes from shared deploy patterns — not every team owning bespoke release scripts."

**Milestone:** Pilot team deploys to staging via GitLab; production with approval.

---

## Phase 4: Duo Agent Platform Acceleration (Weeks 12–20)

**Business outcome:** Reduce toil on repetitive SDLC tasks; improve cycle time without sacrificing governance.

### Why after CI foundations

Duo agents use **project context** — pipelines, MRs, issues, scan results. Weak CI = weak context = limited AI value.

### Recommended Duo rollout (Ultimate customer)

| Stage | Duo capability | Use case |
|-------|----------------|----------|
| **Intro** | Duo Chat (agentic) | Answer "how do I…" questions in GitLab context |
| **Quick win** | Fix CI/CD Pipeline Flow | Auto-diagnose failing pipelines |
| **Team scale** | Code Review Flow | Consistent MR reviews, standards enforcement |
| **Migration** | Convert to GitLab CI/CD Flow | Jenkins → GitLab YAML assistance |
| **Advanced** | Custom agents + flows | Team-specific automation |
| **Governance** | Agent tool governance, AI audit events | CTO/compliance comfort |

### The "AI paradox" (CTO-ready sound bite)

Developers may code faster with AI, but coding is ~20% of delivery time. **Duo Agent Platform** orchestrates agents across the full SDLC (plan → code → review → CI → security) so AI impact shows up in **cycle time and delivery**, not just lines of code.

### Credits model (know at high level)

Premium/Ultimate include monthly **GitLab Credits** per user for Duo Agent Platform usage. Position as predictable enablement — start with pilot, measure consumption, expand.

**Milestone:** Pilot team uses Fix CI/CD + Code Review Flow weekly; time-to-merge or pipeline recovery time improves.

---

## Phase 5: Scale & Optimize (Ongoing)

**Business outcome:** Platform scales across remaining teams; continuous improvement.

| Lever | Action |
|-------|--------|
| **CI/CD Catalog** | Reuse community/ internal pipeline components |
| **Group-level templates** | Enforce standards without blocking teams |
| **Metrics** | Track DORA metrics; GitLab value stream analytics (high-level) |
| **Expand** | Roll pilot playbook to next 3 squads |
| **Executive QBR** | Outcomes vs. success plan |

**GitLab adoption benchmark (from CS handbook):** Adoption "complete" when ~**80% license activation** and customers use purchased capabilities for original intent.

---

## 90-Day Success Plan Template (Present This)

| Week | Focus | Customer action | GitLab/CSM action |
|------|-------|-----------------|-------------------|
| 1–2 | Align | Name sponsor + pilot team | Success plan workshop |
| 3–4 | Activate | SSO/group structure, dev access | License activation guide |
| 5–8 | CI pilot | MR-required pipelines on pilot repos | CI workshop + office hours |
| 9–12 | CD + security | Staging deploy, enable SAST on pilot | CD workshop |
| 10–12 | Duo intro | Enable Duo on pilot; Fix CI/CD flow | Duo enablement session |
| 12 | Review | Measure cycle time, pipeline stats | QBR prep, phase 2 expansion |

---

## Metrics to Reference (Don't Overclaim Precision)

| Metric | Persona | Plain-language |
|--------|---------|----------------|
| Deployment frequency | CTO, Dev Manager | "How often you ship safely" |
| Lead time for changes | Dev Manager | "Commit to production duration" |
| Change failure rate | CTO | "How often releases cause incidents" |
| MTTR | Dev Lead | "How fast you recover" |
| Pipeline success rate | Dev Lead | "CI reliability" |
| License utilization | CTO | "ROI on Ultimate investment" |
| MR throughput | Dev Manager | "Team velocity with quality gates" |

---

## One-Paragraph Recommendation (Practice Aloud)

> "Given you're early in your Ultimate journey with 500 users, I'd recommend a **pilot-first approach**: activate licenses and stand up **consistent CI** on one or two squads in the next 30–60 days. Once MR pipelines are trusted, we layer **controlled CD** and your Ultimate **security scans**. In parallel — not instead — we introduce **Duo Agent Platform** on that same pilot for high-return flows like **pipeline troubleshooting** and **code review**, where AI has full project context. That gives you measurable wins for leadership while building the foundation to scale across the org."
