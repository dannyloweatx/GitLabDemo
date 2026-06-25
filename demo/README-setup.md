# Demo Project Setup

Set this up on **Day 1, Block 2** (~45–60 minutes).

---

## Step 1: Create Project

1. Log in to https://gitlab.com
2. **New project → Create blank project**
3. Name: `csm-interview-demo` (or similar)
4. Visibility: **Private**
5. Initialize with README: **Yes**
6. Create project

---

## Step 2: Add Pipeline File

**Option A — Web UI (recommended for interview practice)**

1. Go to **Code → Repository**
2. **+ → New file**
3. Filename: `.gitlab-ci.yml`
4. Copy contents from [`.gitlab-ci.yml`](.gitlab-ci.yml) in this folder
5. Commit message: `Add CI/CD demo pipeline`
6. Commit to `main` branch

**Option B — Clone locally**

```bash
git clone git@gitlab.com:YOUR_USERNAME/csm-interview-demo.git
cd csm-interview-demo
# Copy demo/.gitlab-ci.yml to repo root
git add .gitlab-ci.yml
git commit -m "Add CI/CD demo pipeline"
git push
```

---

## Step 3: Verify Runners

1. **Settings → CI/CD → Runners**
2. Confirm at least one **instance runner** is available (green) on GitLab.com
3. No action needed for Free tier in most cases

---

## Step 4: Confirm Pipeline Runs

1. **Build → Pipelines**
2. First pipeline should start automatically after commit
3. Wait for **passed** (green checkmark) — usually 1–3 minutes
4. Click pipeline → view **graph** with build, test, deploy stages

**If pipeline fails:** Open job log, read error. Common fixes:
- YAML indentation (use spaces, not tabs)
- Filename must be exactly `.gitlab-ci.yml`

---

## Step 5: Practice Navigation

Do this twice:

1. Pipelines list → latest pipeline → graph
2. Click each job → skim log
3. Repository → `.gitlab-ci.yml` → explain each section aloud
4. (Optional) **Build → Pipeline editor** — validate YAML

---

## Step 6: Stretch Practice — Live Edit

1. Edit `.gitlab-ci.yml` — add `lint-job` from [04-demo-script-cicd.md](../docs/04-demo-script-cicd.md)
2. Commit, watch new pipeline
3. Confirm `lint-job` appears in **test** stage parallel with other tests

Revert or keep — your choice.

---

## Optional Enhancements (Only If Time Remains)

| Enhancement | Why |
|-------------|-----|
| Create a sample MR | Practice MR pipeline narrative |
| Add `workflow: rules` | Show branch filtering |
| Install GitLab VS Code extension | Duo Chat UI familiarity (limited on Free) |

Don't over-engineer — simple pipeline is better for interview clarity.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Pipeline stuck "pending" | Check Runners settings; GitLab.com may be queuing — wait 5 min |
| "yaml invalid" | Validate indentation; use Pipeline Editor validate tab |
| No pipeline triggered | Confirm file is on default branch and named correctly |
| Permission denied on Settings | You need Maintainer role on your own project — you should have this |

---

## Official Tutorial

GitLab's first pipeline tutorial matches this setup closely:  
https://docs.gitlab.com/ci/quick_start/
