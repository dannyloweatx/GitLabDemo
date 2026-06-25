# CI/CD Study Cheatsheet

Quick reference for someone new to GitLab. Read once on Day 1; skim on Day 2.

---

## What Is CI/CD?

| Term | Meaning | Business value |
|------|---------|----------------|
| **CI (Continuous Integration)** | Automatically build and test every code change | Catch bugs early; fewer production surprises |
| **CD (Continuous Delivery/Deployment)** | Automatically prepare (or release) code to environments | Faster, repeatable releases; less manual toil |

**One-liner:** CI proves code works; CD gets it to users safely.

---

## GitLab CI/CD Architecture (Simple)

```
.gitlab-ci.yml  →  GitLab CI/CD  →  Runner  →  Job logs / artifacts
     (what)          (orchestrator)   (where)      (proof)
```

1. You commit `.gitlab-ci.yml` to the repo
2. GitLab reads it and creates a **pipeline**
3. **Runners** pick up **jobs** and run the `script`
4. Results appear in UI; MR can require green pipeline

**GitLab.com Free:** Shared instance runners included — no server setup for demo.

---

## `.gitlab-ci.yml` Structure

```yaml
# Optional: global defaults
default:
  image: ruby:3.2

# Define stage order
stages:
  - build
  - test
  - deploy

# Each key below stage level is a JOB NAME
build-app:
  stage: build
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/

unit-tests:
  stage: test
  script:
    - npm test

deploy-prod:
  stage: deploy
  script:
    - ./deploy.sh
  environment: production
  when: manual          # click-to-deploy
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
```

---

## Essential Keywords

| Keyword | Purpose |
|---------|---------|
| `stages` | Ordered list of stage names |
| `stage` | Which stage a job belongs to |
| `script` | Shell commands to run (required) |
| `image` | Docker image for the job |
| `artifacts` | Files to pass to later jobs |
| `cache` | Speed up repeated dependency installs |
| `variables` | Key-value config for jobs |
| `rules` | When to run/skip jobs (preferred over legacy `only`/`except`) |
| `needs` | Run job early when dependencies finish (DAG pipelines) |
| `environment` | Track deployments (staging, production) |
| `when: manual` | Human approval gate |

---

## Pipeline Behavior Rules

- Stages run **in order**
- Jobs in the same stage run **in parallel** (if runners available)
- If any job in a stage **fails**, next stage usually **doesn't run**
- Pipelines trigger on: push, MR, schedule, manual, API

---

## Merge Request Integration

- Pipeline runs on MR branch
- **Merge request pipelines** show status on the MR
- Protected branches + **required pipelines** = quality gate
- This is how Dev Managers enforce standards without manual policing

---

## Runners (Know for Q&A)

| Type | Description |
|------|-------------|
| **Instance runners** | Shared on GitLab.com |
| **Group runners** | Shared across group projects |
| **Project runners** | Dedicated to one project |

Executors: Docker (common), shell, Kubernetes — don't need depth for CSM interview.

---

## Ultimate Differentiators (Mention, Don't Demo Unless Confident)

- Security scanning in pipeline (SAST, DAST, dependency scanning)
- Compliance frameworks
- Protected environments
- Merge request approval rules + security approvals
- Value stream analytics / DORA metrics

---

## Migration Sound Bites

| From | GitLab message |
|------|----------------|
| Jenkins | Single platform for SCM + CI; Duo can assist conversion |
| GitHub Actions | Similar YAML concepts; CI/CD components for reuse |
| CircleCI/Bamboo | Consolidation reduces toolchain cost (CTO angle) |

---

## Common Interview Questions & Answers

**Q: Where is the pipeline defined?**  
A: In `.gitlab-ci.yml` at the repo root — pipeline as code, version controlled.

**Q: How do you speed up pipelines?**  
A: Parallel jobs, caching dependencies, `needs` for DAG, smaller images, right-sized runners.

**Q: How do you handle secrets?**  
A: CI/CD variables (masked/protected), never commit secrets to YAML.

**Q: What if teams have different stacks?**  
A: Templates at group level, CI/CD components, include keyword — standardize patterns, allow flexibility.

---

## 5-Minute Self-Quiz

1. What triggers a pipeline on GitLab.com when you push a commit with `.gitlab-ci.yml`?
2. What's the difference between a stage and a job?
3. What are artifacts used for?
4. Why would you use `when: manual` on a deploy job?
5. What runs the actual shell commands?

<details>
<summary>Answers</summary>

1. GitLab CI/CD detects the file and creates a new pipeline automatically.
2. Stage = phase/order; job = individual task with scripts.
3. Pass build outputs to downstream jobs or download for debugging.
4. Human approval before production — risk control.
5. A GitLab Runner.

</details>

---

## Official Resources

- [Get started with CI/CD](https://docs.gitlab.com/ci/)
- [Tutorial: First pipeline](https://docs.gitlab.com/ci/quick_start/)
- [Pipeline syntax reference](https://docs.gitlab.com/ci/yaml/)
