# GitLab Flow with Release Branches

## Acronyms & Definitions

| Acronym | Definition / Workflow Name | Description |
| :--- | :--- | :--- |
| **MBS** | Main Branch to SIT | GitHub Action workflow that deploys the `main` branch continuously to the SIT environment. |
| **RBUPP** | Release Branch $\rightarrow$ UAT $\rightarrow$ Pre-prod $\rightarrow$ Production | GitHub Action workflow that manages the progressive deployment of a release branch across environments. |
| **HBPP** | Hotfix Branch $\rightarrow$ Pre-prod $\rightarrow$ Production | GitHub Action workflow that deploys hotfix branches to Pre-Prod and Prod, safely bypassing SIT and UAT. |
| **DoD** | Definition of Done | The criteria that must be met before a backlog item is considered complete. |

---

## Core Characteristics & Strategy

* **Version Management:** In standard GitLab flow, a release branch tracks a minor version series (e.g., `release/v1.4` handles versions `1.4.0`, `1.4.1`, `1.4.2`, etc.). Patch increments are managed via **Git tags**, not by creating new branches.
* **Branch Lifespan:** A release branch is long-lived for the duration of that version's lifecycle and accumulates fixes over time.
* **Upstream First Philosophy:** GitLab heavily advocates fixing bugs upstream first. Both approaches below are valid depending on the scenario:
    * **Upstream First (`main` $\rightarrow$ Release):** *Default Approach.* Use this if the bug exists in both `main` and the release branch, provided the code hasn't diverged enough to cause massive merge conflicts.
    * **Release First (Release $\rightarrow$ `main`):** *Exception Approach.* Use this only if the bug is strictly isolated to the release branch (e.g., integration quirks unique to that release package) or if `main` has undergone major architectural changes that prevent clean cherry-picking. Fix it where it's broken first, then manually adapt it to `main`.

### Supported Scenarios
* Orchestrates 4 distinct environments: **SIT, UAT, Pre-Production, and Production**.
* Handles target bug fixes originating from UAT/Pre-Prod testing.
* Provides a fast-track lane for Production Hotfixes.
* Seamlessly supports maintaining multiple system versions concurrently.

### Branches in Play
* `main` (The continuous integration line)
* `feat/*` (Short-lived feature branches)
* `bugfix/*` (Short-lived bug mitigation branches)
* `hotfix/*` (Emergency production fix branches)
* `release/v*.*` (Stable deployment tracks)

---

## Release Flow Scenario

## 1. New Feature Workflow

### Branching Flow
`main` $\rightarrow$ Create `feat/1` $\rightarrow$ Merge `feat/1` into `main` $\rightarrow$ Delete `feat/1`


```mermaid
gitGraph
    commit id: "A"
    branch feat/1
    checkout feat/1
    commit id: "1"
    branch feat/2
    checkout feat/2
    commit id: "2"
    checkout main
    merge feat/1
    merge feat/2
```

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/1a287de7-b219-4282-9676-04caeb9b955f" />


```bash

# 1. Start on main and ensure it is up to date
git checkout main
git pull origin main

# 2. Create and switch to the new feature branch
git checkout -b feat/1

# [Make code changes and commit them here]

# 3. Merge feature branch back into main via Pull Request
git checkout main
git pull origin main          # Fetch latest remote changes
git merge feat/1              # Fast-forward or merge commit

# 4. Clean up the feature branch
git branch -d feat/1              # Delete locally
git push origin --delete feat/1   # Delete from remote repository
```

Engineering Notes:
* Each backlog item must strictly meet the DoD before merging.
* Pull Requests (PRs) should always reference their corresponding issue number (Base: main ← Compare: feat/1).
* The MBS Pipeline automatically triggers a continuous deployment to SIT on every push to main to catch integration or build failures early.
* Best Practice: Ensure automated API and UI testing suites run inside the pipeline to guard against regressions.