# CI/CD Demo Script (GitLab.com Free Tier)

**Duration:** 12–15 minutes (leave time for panel questions)  
**Prerequisite:** Demo project set up per [demo/README-setup.md](../demo/README-setup.md)

---

## Demo Goals

By the end, the panel should understand:

1. CI/CD in GitLab is **code-defined** (`.gitlab-ci.yml`) and **visible** (pipeline graph)
2. **Stages → jobs → scripts** model maps to business workflow (build, test, deploy)
3. GitLab provides **runners** on GitLab.com — low friction to start
4. Ultimate customers extend this with security, environments, and Duo — you connect the dots

---

## Before You Share Screen

- [ ] Pipeline last run = **passed** (green)
- [ ] Browser tabs: Project → Repository → `.gitlab-ci.yml` | Build → Pipelines | (optional) Pipeline editor
- [ ] Zoom/browser zoom ~110% so YAML is readable
- [ ] Close unrelated tabs/notifications

---

## Step-by-Step Script

### 1. Set context (1 min)

**Say:**
> "I'll show how GitLab CI/CD works in practice — this is a simple pipeline, but the same patterns scale to hundreds of repos. As we go, tell me if you want to go deeper on anything."

**Navigate:** Project home → left sidebar **Build → Pipelines**

**Point out:** List of pipeline runs, status icons, branch, duration.

---

### 2. Pipeline visualization (2 min)

**Click** the latest **passed** pipeline.

**Say:**
> "Every push with a `.gitlab-ci.yml` triggers a **pipeline**. Think of it as an automated checklist for your code."

**Click** the **pipeline graph** / visual view.

**Point out:**
- **Stages** run in sequence (build → test → deploy)
- **Jobs** within a stage can run **in parallel** (test-job1 and test-job2)
- If a job fails, the pipeline typically stops — protects downstream environments

**Business tie-in:**
> "For your Dev Manager, this visibility means no more 'works on my machine' black boxes — everyone sees the same status on every merge request."

---

### 3. Walk through a job (2 min)

**Click** `test-job2` (or any job).

**Point out:**
- **Job log** — each command from `script:` section
- **Duration** — feedback loop speed matters for dev productivity
- Predefined variables (if visible in log): `$CI_COMMIT_BRANCH`, `$GITLAB_USER_LOGIN`

**Say:**
> "Each job runs on a **runner** — on GitLab.com, shared runners handle this without you managing servers. Self-managed customers can register their own runners for special hardware or network access."

---

### 4. Show the source of truth — `.gitlab-ci.yml` (4 min)

**Navigate:** **Code → Repository** → open `.gitlab-ci.yml`

**Walk line by line** (use this script):

```yaml
stages:
  - build
  - test
  - deploy
```

**Say:** "Stages define **order**. We build first, then test, then deploy."

```yaml
build-job:
  stage: build
  script:
    - echo "Building application..."
    - echo "Build complete."
  artifacts:
    paths:
      - build-info.txt
```

**Say:** "A **job** is a unit of work. `script` is what runs. **Artifacts** pass files to later jobs — like a compiled binary or report."

```yaml
test-job1:
  stage: test
  script:
    - echo "Running unit tests..."
    - echo "All tests passed."
```

**Say:** "Multiple jobs in the same stage run in **parallel** — shortens feedback time."

```yaml
deploy-staging:
  stage: deploy
  script:
    - echo "Deploying to staging..."
  environment:
    name: staging
  when: manual
```

**Say:** "`environment` tracks deployments in GitLab — Ultimate customers use this for release governance. `when: manual` is a **approval gate** — a human clicks deploy when ready. That addresses risk for your CTO."

**Optional mention (don't deep-dive unless asked):**
- `cache` — speed up dependency installs
- `rules` — control which branches trigger which jobs
- **CI/CD components** — reusable pipeline building blocks at scale

---

### 5. Connect to MR workflow (2 min)

**Say (even if you don't demo MR live):**
> "In practice, this pipeline runs on every **merge request**. You set **merge checks** so code can't merge until the pipeline passes — that's how teams enforce quality without bottlenecks."

**Navigate briefly:** **Settings → Merge requests** (or describe if permissions differ)

**Ultimate tie-in:**
> "On Ultimate, you'd also require security scans in that same gate — SAST, dependency scanning — one platform instead of bolting on tools."

---

### 6. Close the CI/CD section (1 min)

**Say:**
> "The pattern is: define workflow as code, run automatically on every change, visualize results for the whole team. Next I'd connect how **Duo Agent Platform** helps when pipelines fail or when teams need to standardize YAML across 500 developers — but what questions do you have on CI/CD first?"

**Pause for questions.**

---

## Stretch Task — Live Edit (Practice for Interview)

If asked to modify the pipeline live:

### Task A: Add a `lint` job

In `.gitlab-ci.yml`, add before `test-job1`:

```yaml
lint-job:
  stage: test
  script:
    - echo "Running linter..."
    - echo "Lint passed."
```

**Commit message:** `Add lint job to pipeline`

**Say while it runs:** "I'm adding a job in the test stage — it will run in parallel with the other test jobs."

### Task B: Break and fix (only if confident)

Change a script to `exit 1`, push, show red pipeline, revert.

**Fallback:** "I'd revert this commit — in a customer env we'd use a MR so reviewers catch it."

---

## Fallback Plans

| Problem | What to do |
|---------|------------|
| Pipeline fails | Open last **green** pipeline from list; say "Let me show the last successful run while we check runner status" |
| Runner stuck / queued | "GitLab.com runners occasionally queue — in customer env we'd check Settings → CI/CD → Runners" |
| Can't find Pipeline Editor | Use Repository file view — works fine |
| Share screen lag | Narrate from printed YAML in this repo |
| Asked about Jenkins migration | "GitLab has migration tooling and Duo **Convert to GitLab CI/CD Flow** on Ultimate — discovery would map job-by-job" |

---

## Demo Don'ts

- Don't read every YAML keyword
- Don't apologize for simple echo scripts — say "production would run `npm test`, `docker build`, etc."
- Don't skip the **business sentence** after each technical point
- Don't spend >15 min if discovery already ran long

---

## Key Terms (Use Correctly)

| Term | Definition |
|------|------------|
| **Pipeline** | Full CI/CD run for a commit |
| **Stage** | Group of jobs that run after previous stage succeeds |
| **Job** | Single task with a script |
| **Runner** | Agent that executes jobs |
| **Artifact** | Output passed between jobs |
| **Variable** | Config/secrets available to jobs |

Official tutorial: https://docs.gitlab.com/ci/quick_start/
