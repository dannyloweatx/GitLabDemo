# Persona Talking Points

Map **features → outcomes → persona**. Use this when the panel splits on priorities.

---

## Quick Reference Matrix

| Topic | Dev Lead cares about | Dev Manager cares about | CTO cares about |
|-------|---------------------|-------------------------|-----------------|
| CI/CD | Fast feedback, debuggability | Consistency, onboarding | Risk reduction, predictability |
| MR workflow | Less friction | Standards enforced | Audit trail |
| Pipelines | Reliable tests | Cross-squad templates | Uptime, compliance |
| Duo / AI | Fix my pipeline now | Scale review quality | ROI, governance, strategy |
| Ultimate | Security scans in workflow | One platform to manage | Tool consolidation cost |

---

## Dev Lead

### What they want to hear
- "Your pipeline failures become MRs with suggested fixes — less log archaeology."
- "Same YAML patterns across repos — copy the template, don't reinvent."
- "Runners on GitLab.com mean you focus on code, not infra — unless you need private runners."

### Questions they'll ask you
- How do parallel jobs work?
- Cache vs artifacts?
- Can I run only MR pipelines?
- How does Duo know my repo?

### Your tone
Peer-adjacent, respectful of craft. Acknowledge toil. Don't lecture.

### Sample line
> "Let's make the pipeline the fastest feedback loop for your team — green means confident merge, red means fix before it hits staging."

---

## Dev Manager

### What they want to hear
- "Pilot one squad, prove metrics, roll out playbook — not big-bang mandate."
- "Required MR pipelines + shared templates = consistency without hiring a platform army."
- "Duo Code Review Flow gives you first-pass consistency while seniors focus on design."

### Questions they'll ask you
- How do we onboard 50 new hires to the same process?
- Can we enforce standards without blocking teams?
- What metrics should we track in 90 days?

### Metrics to suggest
- Pipeline success rate (pilot repos)
- Average MR cycle time
- % repos with CI enabled
- Deployment frequency to staging

### Sample line
> "I'd rather one squad show 20% faster MR cycle time than mandate CI for 500 users on day one with no proof."

---

## CTO

### What they want to hear
- "Ultimate consolidates SCM, CI, security — predictable cost vs. point tools."
- "AI investment ties to delivery metrics, not vanity usage dashboards."
- "Governance and audit for Duo — you're not flying blind at 500 users."

### Questions they'll ask you
- Why aren't people using our licenses?
- What's ROI on Ultimate vs Premium?
- Is AI safe for our IP?
- How fast until value?

### Framework: Time to Value
| Horizon | Outcome |
|---------|---------|
| 30 days | Success plan, pilot team, 50%+ activation path |
| 60 days | CI on pilot, MR gates live |
| 90 days | CD to staging, Duo pilot, executive metrics review |

### Sample line
> "Your Ultimate investment pays off when licenses are active, pipelines gate quality, and AI removes toil on the workflows that slow delivery — we'll measure that on a pilot before scaling."

---

## Handling Persona Tension in the Room

**Dev Lead wants speed; CTO wants gates:**
> "We automate fast feedback in CI and keep manual or approval gates for production — speed with control."

**Dev Manager wants standards; Dev Lead wants autonomy:**
> "Templates give defaults; teams can extend — standardize the boring parts, flex on app-specific steps."

**CTO asks ROI while Dev Lead asks YAML:**
> "Great technical question — [answer briefly]. For the business impact, that reliability shows up in change failure rate and developer time recaptured."

---

## Ultimate Value (All Personas — Use Sparingly)

Don't feature-dump. Pick 2 based on discovery:

1. **Security scanning in pipeline** — shift-left without extra tools
2. **Compliance / audit** — regulated industries
3. **Duo Agent Platform credits** — included with tier
4. **Single DevSecOps platform** — reduce integration tax
5. **Value stream / DORA visibility** — executive reporting

---

## Stories to Prepare (Even Hypothetical)

Prepare 2 short anecdotes (60 seconds each):

1. **CI adoption win** — "A customer piloted MR-required pipelines on 10 repos; change failure rate dropped…"
2. **AI/Duo win** — "Teams using Fix CI/CD Flow reduced pipeline debug time from hours to minutes…"

If you lack real stories, frame as:
> "A pattern we see with similar customers is…"

Honesty beats fabricating customer names.
