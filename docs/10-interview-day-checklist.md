# Interview Day Checklist

## Night Before

- [ ] Run demo pipeline once — confirm green
- [ ] Skim cheatsheets (`06`, `07`) — don't cram new material
- [ ] Review summarize-back template with your fictional customer notes
- [ ] Prepare 2 questions **you** want to ask them (shows engagement)
- [ ] Sleep — rested > one extra hour of study

---

## 60 Minutes Before

- [ ] Test screen share (Zoom/Teams/Google Meet)
- [ ] Close Slack/email notifications
- [ ] Browser: only GitLab + bookmarked docs
- [ ] Login to GitLab.com verified
- [ ] Open project: **Build → Pipelines** and **`.gitlab-ci.yml`**
- [ ] Have this repo open on second device/monitor for fallback notes
- [ ] Glass of water ready

---

## Browser Tabs (Suggested Order)

1. GitLab project — Pipelines page
2. GitLab project — `.gitlab-ci.yml`
3. https://docs.gitlab.com/user/duo_agent_platform/
4. (Optional) Pipeline editor for live edit task

---

## Opening Reminders

- Smile, pace yourself — 60 min feels long if you rush
- **Ask before telling**
- Use names if panel introduces themselves
- "Jump in anytime" — and mean it

---

## If Live Demo Fails

| Issue | Recovery |
|-------|------------|
| Pipeline red | "Let me show our last successful run" — open previous pipeline |
| GitLab slow | Narrate from local `demo/.gitlab-ci.yml` file in this repo |
| Screen share breaks | "I'll describe the workflow — Build → Pipelines → job log" |
| Live edit goes wrong | "In a customer env we'd do this via MR for review — here's the change I'd make…" revert or abandon gracefully |
| Asked to do something you haven't practiced | "I'd want to validate in your environment — conceptually the steps are…" |

**Never panic-apologize repeatedly.** One calm acknowledgment, switch to fallback.

---

## Likely Panel Questions (You, Not the Customer)

Prepare short answers:

1. **Why Customer Success / GitLab?**
2. **How do you handle a customer who isn't adopting?**
3. **Tell me about a time you turned around a difficult relationship.**
4. **How do you prioritize when everything is urgent?**
5. **How would you learn GitLab quickly on the job?** → "Hands-on labs, shadow PS/SA, handbook, customer calls — this prep is an example."

Use STAR format (Situation, Task, Action, Result) — 90 seconds max.

---

## Body Language & Presence

- Camera on if virtual
- Look at camera when making key points
- Pause after summarize-back — let them correct you
- When Dev Lead goes technical, lean in; when CTO speaks, sit up and use business language

---

## Post-Interview (Optional)

- [ ] Send thank-you email within 24 hours
- [ ] Reference one specific thing they said (proves listening)
- [ ] One sentence on how you'd support their CI/Duo goals

---

## Emergency One-Pager (Memorize)

**CI/CD:** YAML defines stages/jobs → runners execute → MR gates quality

**Duo:** Repo-aware agents across SDLC; Fix CI/CD + Code Review = quick wins

**Journey:** Activate → CI pilot → CD/security → Duo pilot → scale

**CSM:** Discover → align → enable → measure → expand

---

## You've Got This

They said they don't expect a GitLab expert. They expect someone who can **lead a customer conversation with confidence and empathy**. Your discovery structure and outcome language matter more than perfect YAML.
