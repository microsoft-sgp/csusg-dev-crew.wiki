# GitLab Flow with Release Branches

## Acronyms & Definitions

| Acronym | Definition / Workflow Name | Description |
| :--- | :--- | :--- |
| **MBS** | Main Branch to SIT | GitHub Action workflow that deploys the `main` branch continuously to the SIT environment. |
| **RBUPP** | Release Branch $\rightarrow$ UAT $\rightarrow$ Pre-prod $\rightarrow$ Production | GitHub Action workflow that manages the progressive deployment of a release branch across environments. |
| **HBPP** | Hotfix Branch $\rightarrow$ Pre-prod $\rightarrow$ Production | GitHub Action workflow that deploys hotfix branches to Pre-Prod and Prod, safely bypassing SIT and UAT. |
| **DoD** | Definition of Done | The criteria that must be met before a backlog item is considered complete. |


***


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
<br />

# Release Flow Scenario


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

<br />

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/1a287de7-b219-4282-9676-04caeb9b955f" />

<br />

### Developer Pseudo Flow 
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

### Notes

* Each backlog item must strictly meet the DoD before merging.
* Pull Requests (PRs) should always reference their corresponding issue number (Base: main ← Compare: feat/1).
* The MBS Pipeline automatically triggers a continuous deployment to SIT on every push to main to catch integration or build failures early.
* Best Practice: Ensure automated API and UI testing suites run inside the pipeline to guard against regressions.

<br />

## 2. UAT Release Workflow

### Branching Flow 

`main` $\rightarrow$ Create `release/v1.4` branch

```mermaid
			
 gitGraph
  commit id: "A (main)"
  branch release/1.4
  checkout release/1.4
  commit id: "A"
			
```

### Developer Pseudo Flow

```bash

# 1. Ensure your local main branch matches remote tracking
git checkout main
git pull origin main

# 2. Cut the release branch from main
git checkout -b release/v1.4

# 3. Push the release branch upstream to trigger UAT deployment
git push -u origin release/v1.4

```

### When

<b>Release Thursday - Every Thursday at 2:00 PM. <b/>

### How Execution Handled:
  1. The DevOps Lead broadcasts a main branch freeze to the team.
  2. `main` remains frozen (verbally/chat announced, 1–2 hours maximum). No feature branch PR merges are permitted during this window.
  3. Cut the new release/v1.4 branch directly from the frozen main baseline.
  4. The RBUPP Pipeline detects the new branch and automatically deploys it to the UAT environment.
  5. Run automated and manual smoke tests to validate the UAT deployment state.
  6. Once the UAT deployment is verified as successful, the DevOps Lead officially declares main open for feature merges again.

<br />
<br />

## 3. UAT / Pre-Production Bug Fix Workflow

### Branching Flow

`main` $\rightarrow$ Create `bugfix/1` $\rightarrow$ Merge to `main` $\rightarrow$ `Cherry-pick commit hash` $\rightarrow$ Apply to `release/v1.4`

<br />

```mermaid

gitGraph
    commit id:"init"

    %% --- Main (SIT lane) ---
    commit id:"feature A"
    commit id:"feature B"
    commit id:"[SIT] baseline deploy"

    %% --- Release branch (UAT / PROD lane) ---
    branch release/v1.4
    checkout release/v1.4
    commit id:"release baseline"
    commit id:"[UAT] baseline deploy"

    %% --- BUGFIX FLOW ---
    checkout main
    branch bugfix/1
    checkout bugfix/1
    commit id:"fix bug"

    %% Merge PR into main
    checkout main
    merge bugfix/1 id:"merge abc1234"
    commit id:"[SIT] deploy fix"

    %% Cherry-pick into release
    checkout release/v1.4
    commit id:"cherry-pick abc1234"
    commit id:"[UAT] validate fix"

```

<br />

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/15ce4050-c3bc-42af-b623-b4f43f6d2bc7" />

<br />

### Developer Pseudo Flow

```bash

# 1. Download tracking info for all branches from the remote repository
git fetch origin

# 2. Branch from main to isolate and fix the bug
git checkout main
git checkout -b bugfix/1

# [Make code changes and commit your fix]

# 3. Open a PR to merge bugfix/1 into main
git checkout main
git merge bugfix/1
git push origin main

# 4. The MBS pipeline automatically deploys this fix to SIT for baseline validation

# 5. Extract the specific merge commit hash from main for cherry-picking
git log -1

# 6. Switch to the release branch and cherry-pick the fix
git checkout release/v1.4
git cherry-pick <insert-commit-hash-abc1234>
git push origin release/v1.4

# 7. The RBUPP Pipeline deploys the updated release branch straight to UAT
# 8. Verify and sign off on the bug fix inside the UAT environment

```

<br />
<br />

## 4. User Feedbacks for UAT, Pre-Production and Production

### Note

non-critical UAT bugs, feedbacks from UAT, Pre-Production and Production can record as backlog items and let sprint planning decide when to work on feedbacks

