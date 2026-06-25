# Mock Panel Script — Full 60-Minute Practice Run

Use this to rehearse alone or with a friend playing the panel. One person reads **PANEL** lines; you respond as the **CSM (you)**.

**Related files:** [09-meeting-agenda-template.md](09-meeting-agenda-template.md) · [02-discovery-guide.md](02-discovery-guide.md) · [04-demo-script-cicd.md](04-demo-script-cicd.md) · [05-demo-narrative-duo.md](05-demo-narrative-duo.md)

---

## Fictional Customer: Meridian Payments

| Detail | Value |
|--------|-------|
| Industry | Fintech (payment processing APIs) |
| GitLab tier | Ultimate, 500 licenses |
| Active users | ~180 / 500 weekly |
| Stage | Early adoption — bought GitLab 4 months ago |
| Trigger | Board pressure on delivery speed + AI strategy |
| Legacy CI | Jenkins (still ~60% of repos) |
| Pilot candidate | "Platform API" squad — 12 devs, 8 repos |

---

## Panel Characters

| Name | Role | Personality |
|------|------|-------------|
| **Alex** | Dev Lead, Platform API squad | Practical, skeptical, tired of flaky tests, knows YAML |
| **Jordan** | Dev Manager, 4 squads (~45 devs) | Process-focused, wants consistency, measured |
| **Sam** | CTO | Business outcomes, ROI, AI governance, time-to-value |

---

## How to Practice

### Solo mode
1. Read **PANEL** lines aloud (or record them on your phone).
2. Pause and respond as CSM before reading **COACH NOTE** / **MODEL ANSWER**.
3. Use a timer — stay within each section's window.

### Partner mode
1. Partner reads all **PANEL** lines and throws **INTERRUPT** lines randomly.
2. You run discovery, summarize, demo (screen share), and close.

### Success criteria (self-score 1–5 after each run)
- [ ] Discovery felt conversational, not interrogative
- [ ] Summarize-back matched what panel said
- [ ] Demo tied to stated pain points
- [ ] Duo connected to CI foundation (not a separate pitch)
- [ ] Clear 90-day next steps at the end

---

# ACT 1: Opening (0:00 – 0:05)

---

**PANEL — Sam (CTO):**
> "Thanks for joining. We bought Ultimate a few months back and honestly we're not where we wanted to be yet. Alex's team is further along, but a lot of org is still on Jenkins. We reached out because leadership wants a CI/CD refresher and we keep hearing about Duo — our board is asking about AI. We've got an hour — does that work for your agenda?"

**COACH NOTE:** They gave you context early. Don't skip discovery — acknowledge and still ask questions.

**MODEL CSM OPENING:**
> "Absolutely — an hour is perfect. I'd love to start with a few questions so I focus on what matters to Platform API and the broader org, then walk through CI/CD live in GitLab and connect Duo to workflows you're already running. Jump in anytime — does that work?"

**PANEL — Jordan:**
> "Works for us. Alex might get in the weeds — we'll pull him back."

**PANEL — Alex:**
> "Fair. I just don't want another slide deck that doesn't match how our pipelines actually break."

**COACH NOTE:** Acknowledge Alex's concern — builds trust immediately.

**MODEL CSM:**
> "No slides from me today — we'll look at a live pipeline and talk about your real failure modes. Alex, I'll want your input when we get there."

---

# ACT 2: Discovery (0:05 – 0:25)

Ask questions from [02-discovery-guide.md](02-discovery-guide.md). Panel responses below match the questions in order.

---

## Universal Questions

**YOU ASK:** "What prompted this conversation right now — a specific initiative or milestone?"

**PANEL — Sam:**
> "Two things. Q2 board review — they want faster release cadence without more incidents. And our CISO asked for a plan to introduce AI tooling without creating shadow IT. We have Ultimate; we need to show we're using it."

---

**YOU ASK:** "Which teams or applications should we focus on first?"

**PANEL — Jordan:**
> "Platform API squad first — Alex's group. They're our highest-visibility services. If we prove it there, I can roll the playbook to three other squads. Org-wide mandate day one won't fly."

**PANEL — Alex:**
> "Agreed, as long as we're not the only ones maintaining a 'golden template' everyone else breaks."

---

**YOU ASK:** "Walk me through what happens today when a developer pushes code — commit to production."

**PANEL — Alex:**
> "On GitLab repos: push, MR, sometimes a pipeline runs — depends on the repo. Jenkins jobs still handle most build and test for legacy services. Deploy is mostly manual scripts run by whoever's on call. Staging gets updated weekly if we're lucky."

**PANEL — Jordan:**
> "Every squad does it slightly differently. Onboarding a new hire takes two weeks just to understand release mechanics."

---

**YOU ASK:** "What's running CI/CD today — GitLab CI, external, or a mix?"

**PANEL — Alex:**
> "Mix. Maybe 40% of repos have `.gitlab-ci.yml`. Rest Jenkins. We started copying a template but teams forked it and now I can't tell what's standard."

---

**YOU ASK:** "Of 500 licenses, how many developers are active weekly in GitLab?"

**PANEL — Sam:**
> "We're around 180 active. SSO is fine — people just haven't moved workflow. Some still push to mirrors that sync to Jenkins."

**COACH NOTE:** License activation is a CTO pain — note it aloud.

**MODEL CSM (brief acknowledgment):**
> "I'm noting activation as a success metric — we should address that in parallel with CI, not after."

---

**YOU ASK:** "If we're here in 90 days and this went really well — what changed?"

**PANEL — Sam:**
> "Pilot squad deploying to staging via GitLab with required MR pipelines. Activation above 300. A credible Duo pilot with governance Sam — I mean, our security team — signed off on."

**PANEL — Jordan:**
> "Same template across pilot repos. Pipeline success rate above 90%. New hire runs an MR through CI in week one."

**PANEL — Alex:**
> "When a pipeline fails, devs fix it in minutes not hours. And I'm not the only person who understands our YAML."

---

**YOU ASK:** "Any hard constraints — compliance, release windows, runners?"

**PANEL — Sam:**
> "PCI scope on payment APIs — production deploys need approval and audit trail. No customer data in CI logs. We use GitLab.com SaaS. Runners are shared today; security asked about dedicated runners for prod deploy jobs — TBD."

**PANEL — Jordan:**
> "Release freeze last week of each month."

---

## Persona-Specific Questions

**YOU ASK (Alex):** "Where do pipelines fail most often?"

**PANEL — Alex:**
> "Test stage. Integration tests are flaky — devs re-run until green. They don't trust red means broken. Also Docker image tags using `latest` — broke us twice last month."

---

**YOU ASK (Alex):** "If you could fix one pipeline pain this quarter?"

**PANEL — Alex:**
> "Flaky tests and nobody owning the shared template. Second place: debugging YAML when a job fails at 2 AM."

---

**YOU ASK (Jordan):** "What metrics do you track today?"

**PANEL — Jordan:**
> "Deployment frequency loosely. Change failure rate when we're honest. We don't have DORA in a dashboard — leadership gets anecdotes."

---

**YOU ASK (Sam):** "What drove the Ultimate investment — and how does AI fit the ROI story?"

**PANEL — Sam:**
> "Consolidation — we were paying for GitHub, Jenkins maintenance, and three security tools. Ultimate for security in the pipeline. AI is board optics unless we tie it to cycle time. I need governance before 500 people prompt random code into prod."

---

## Discovery Interrupt (optional — practice handling)

**INTERRUPT — Alex (mid-discovery):**
> "Can we just see the pipeline? I learn by looking."

**MODEL CSM:**
> "We will — in about ten minutes. Three more questions so I show the pieces that matter for flaky tests and templates, not a generic tour. Fair?"

---

## Summarize Back (0:23 – 0:28)

**COACH NOTE:** This is mandatory before demo. Practice this verbatim shape, then customize.

**MODEL CSM SUMMARIZE-BACK:**
> "Let me reflect what I heard. Leadership needs faster, safer delivery and a governed AI story — Sam, that's your board and CISO. Jordan, you need consistency across squads starting with Platform API, metrics you can actually report, and faster onboarding. Alex, the fires are flaky integration tests, broken template sprawl, and painful pipeline debugging — especially the test stage and `latest` image tags.
>
> You're hybrid Jenkins and GitLab today, ~180 of 500 active, PCI constraints on deploys and audit. Ninety-day success: pilot squad on required MR pipelines, staging deploys through GitLab, activation toward 300, and a Duo pilot security can approve.
>
> I'd focus the demo on stages, parallel test jobs, manual deploy gates for PCI, and template patterns — then Duo for pipeline troubleshooting and review consistency. Did I miss anything?"

**PANEL — Jordan:**
> "That's accurate."

**PANEL — Alex:**
> "Yeah — especially the flaky tests part."

**PANEL — Sam:**
> "Add license activation — that's my headline."

**MODEL CSM:**
> "Got it — activation stays on the success plan. Let's look at CI/CD."

---

# ACT 3: CI/CD Demo (0:28 – 0:43)

Run live demo per [04-demo-script-cicd.md](04-demo-script-cicd.md). Panel interjects below at marked moments.

---

**YOU:** Navigate to **Build → Pipelines** → open green pipeline → show graph.

**PANEL — Alex:**
> "We have this view — it's when jobs fail I lose people. They re-run and hope."

**MODEL CSM (while showing graph):**
> "This visibility is step one — red should mean stop. For flaky tests, we'd separate unit from integration, quarantine flaky suites, and require fix-not-rerun culture. Jordan, that's where MR required pipelines help — you can't merge on a re-run lottery."

---

**YOU:** Open `.gitlab-ci.yml` — explain stages, parallel test jobs, artifacts.

**PANEL — Jordan:**
> "Could one template produce this for all eight pilot repos?"

**MODEL CSM:**
> "Yes — group-level CI template or a CI/CD component. Teams override variables, not copy-paste entire files. Alex maintains the golden template once; squads extend with app-specific test commands."

---

**YOU:** Show `deploy-staging` with `when: manual` and `environment`.

**PANEL — Sam:**
> "Manual staging — does that satisfy our PCI audit trail?"

**MODEL CSM:**
> "Environments track who clicked deploy and when — paired with protected branches and MR approvals on Ultimate, you get traceability from commit to staging. Production would stay manual or approval-gated; we'd map that to your release freeze calendar in the success plan."

---

## Demo Interrupt — Live Edit Task

**INTERRUPT — Alex:**
> "Can you add a lint job right now? Our template is supposed to have it but half the repos don't."

**COACH NOTE:** Do the stretch task from demo script. Add:

```yaml
lint-job:
  stage: test
  script:
    - echo "Running linter..."
    - echo "Lint passed."
```

**MODEL CSM (while committing):**
> "Adding lint in the test stage — runs parallel with unit and integration tests. In your pilot, we'd add this to the shared template and enable required pipelines on MRs so lint can't be skipped."

**PANEL — Alex:**
> "That's the kind of thing I wanted to see."

---

**PANEL — Jordan:**
> "How long until pilot repos look like this?"

**MODEL CSM:**
> "Realistic: 4–6 weeks for eight repos if we workshop the template week one, migrate two repos as exemplars, then expand. Jenkins repos migrate in waves — not big bang."

---

# ACT 4: Duo Agent Platform (0:43 – 0:52)

Follow [05-demo-narrative-duo.md](05-demo-narrative-duo.md). No live Duo on Free tier — use docs or whiteboard.

---

**YOU:** Bridge from CI to Duo — context-aware agents, Fix CI/CD Flow, Code Review Flow.

**PANEL — Sam:**
> "Is AI writing code into production without review?"

**MODEL CSM:**
> "Agents propose changes through merge requests — humans approve. Ultimate gives you agent tool governance and AI audit events so security sees what agents did. Pilot scope: Fix CI/CD and Code Review on Platform API only, with policies CISO signs off on before expand."

---

**PANEL — Alex:**
> "Fix CI/CD — does it actually understand our failure logs or is it generic ChatGPT?"

**MODEL CSM:**
> "It reads your `.gitlab-ci.yml`, job logs, and project context in GitLab — so when integration tests fail on `test-job2`, it's not guessing from a pasted snippet. That's why we establish CI in GitLab first — better context, better fixes. I'd measure success by mean time to fix failed pipelines on the pilot."

---

**PANEL — Jordan:**
> "Code Review Flow — will my seniors push back?"

**MODEL CSM:**
> "Position it as first pass — style, obvious issues, standard checks — so seniors focus on architecture. Dev Manager win: consistent bar across MRs; Dev Lead win: less bikeshedding. We don't replace reviewers; we remove toil."

---

**INTERRUPT — Sam:**
> "What's the cost model? Board will ask."

**MODEL CSM:**
> "Ultimate includes monthly GitLab Credits per user for Agent Platform usage. We pilot one squad, track credit consumption and time saved, then build the ROI narrative before org-wide rollout — avoids surprise bills and shadow AI tools."

---

**PANEL — Alex (skeptical):**
> "We tried Copilot. People liked it, leadership couldn't prove delivery improved."

**MODEL CSM:**
> "Common pattern — coding speed up, delivery barely moved because review and CI didn't. Agent Platform targets those bottlenecks you just described: 2 AM YAML debugging, flaky test reruns, inconsistent review. Same pilot squad, same metrics Jordan wants — MR cycle time, pipeline recovery time."

---

# ACT 5: Adoption Path & Close (0:52 – 1:00)

---

**MODEL CSM — 90-Day Recommendation:**
> "Here's how I'd partner with you as CSM:
>
> **Weeks 1–2:** Success plan with you Sam — activation target, PCI deploy rules, Duo governance with security. Jordan identifies pilot repos; Alex co-owns template design.
>
> **Weeks 3–6:** CI workshop — one golden template, required MR pipelines, lint and test stages separated to attack flaky integration tests. Migrate two Jenkins repos as proof points.
>
> **Weeks 6–10:** Staging deploy via GitLab environments with manual gates. Start measuring pipeline success rate and MR cycle time.
>
> **Weeks 8–12:** Duo pilot — Fix CI/CD Flow and Code Review Flow on Platform API. Monthly check-in with metrics for your board.
>
> **Parallel:** License activation campaign — goal 300 active by day 90.
>
> Next step I'd propose: 90-minute success plan workshop next week with the three of you plus one security stakeholder. Does that match how you want to proceed?"

**PANEL — Sam:**
> "That's aligned. Send something I can share with our CISO."

**PANEL — Jordan:**
> "I want the template workshop on the calendar before month-end freeze."

**PANEL — Alex:**
> "If I maintain the template alone, this fails."

**MODEL CSM:**
> "Agreed — we define maintainer rotation or platform-champion model in the workshop. Alex sets technical direction; squads propose template changes via MR to the template repo itself."

---

# ACT 6: Panel Questions TO YOU (0:58 – 1:00+)

Interviewers may switch roles and ask **you** behavioral questions. Practice these.

---

**PANEL — Sam:**
> "Why Customer Success — and why GitLab?"

**MODEL CSM (90 sec):**
> "I'm energized by helping customers realize value from investments they've already made — not selling features, but outcomes. GitLab sits at the center of how software gets delivered, and Ultimate customers especially need a partner who can connect CI, security, and AI to business metrics. This scenario is exactly that — hybrid adoption, board pressure, technical skepticism — and I'd rather be in the room facilitating that transformation than on the sidelines."

---

**PANEL — Jordan:**
> "A customer isn't using GitLab six months in. What do you do?"

**MODEL CSM (STAR outline):**
> "First, diagnose — activation vs. workflow fit vs. sponsorship. I'd review usage data, interview champions and detractors, compare to original purchase intent. Then align with the executive sponsor on a 30-day recovery plan: usually one pilot use case, executive visibility, and removing blockers — training, template, or integration. Measure weekly, adjust. Escalate to account team if it's a product gap, not an enablement gap."

---

**PANEL — Alex:**
> "What if I say Jenkins is fine and GitLab CI isn't worth the migration?"

**MODEL CSM:**
> "I'd respect that and get specific — which Jenkins jobs, what's the cost of dual tooling, what breaks when mirrors sync. Often 'Jenkins is fine' means 'migration risk is scary.' We'd map one low-risk repo, time-box a migration, compare maintainability. If Jenkins truly wins for a workload, hybrid is OK short term — but I'd quantify the tax of two systems for Sam."

---

**CLOSE — YOU:**
> "Thank you — I enjoyed the conversation. Your hybrid state and PCI constraints are real, and a pilot-first plan de-risks this for everyone. I'm excited about the role and would welcome the chance to support customers through exactly this kind of journey."

---

# Quick Reference: Panel Cheat Sheet

Print this for a practice partner.

| Topic | Alex says… | Jordan says… | Sam says… |
|-------|-----------|-------------|-----------|
| CI pain | Flaky tests, YAML debug at 2 AM | Inconsistent squads | Need audit trail |
| Jenkins | Still 60% of repos | Onboarding takes 2 weeks | Dual tooling cost |
| Duo | Skeptical after Copilot | Worried seniors reject AI review | Needs governance + ROI |
| Success | Trust pipeline red/green | 90% pipeline success | 300+ active licenses |
| Objection | "Show me don't tell" | "Timeline before freeze?" | "AI in prod?" |

---

# Abbreviated 30-Minute Version

If short on time, run this compressed version:

| Time | Activity |
|------|----------|
| 0–3 | Opening + 3 discovery questions (trigger, current state, 90-day success) |
| 3–5 | Summarize back |
| 5–18 | CI/CD demo + lint job edit |
| 18–25 | Duo narrative (Fix CI/CD + governance only) |
| 25–30 | 90-day path + one behavioral question |

Use abbreviated panel answers — first sentence of each response only.

---

# After Your Mock: Self-Debrief

Answer in writing:

1. Did I talk more than 40% of the time in discovery? (Goal: no)
2. Did my summarize-back include activation, flaky tests, and PCI?
3. Did I tie manual deploy gates to Sam's audit question?
4. Did I position Duo after CI foundation?
5. What question stumped me?

Re-run once. Second pass is usually 10 minutes faster and more natural.

---

## Add to README

After practicing, check off Day 2 mock block in [README.md](../README.md).
