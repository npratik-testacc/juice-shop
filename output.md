# Technical Exercise Output — OWASP Juice Shop



## 1. Repository & Application Details

**Application:** OWASP Juice Shop

**Forked Repository:** https://github.com/npratik-testacc/juice-shop

**Local Runtime:** Docker Desktop (bound to localhost only)



## 2. Steps Followed to Run the Application


1. **Forked the repository on GitHub:**

Navigated to `https://github.com/juice-shop/juice-shop` and clicked **Fork** to create a copy under my GitHub account.



2. **Cloned the forked repository to my machine:**

```bash
git clone https://github.com/npratik-testacc/juice-shop.git
cd juice-shop
git remote -v
```


3. **Built and ran the application using Docker Desktop:**
```bash
docker build -t my-juice-shop .
docker run --rm -p 127.0.0.1:3000:3000 --name juice-shop my-juice-shop
```


4. **Verified the running application:**
Opened `http://localhost:3000` in a browser and confirmed the OWASP Juice Shop storefront loaded successfully. Took a screenshot and saved it to `docs/images/homepage.png`.



## 3. Homepage Screenshot

![OWASP Juice Shop Homepage](docs/images/homepage.png)


## 4. Branch Protection & Direct-Commit Analysis

### 4.1 Is there anything wrong with committing directly to `master`?
Yes, direct commits to the default branch bypass peer review, skip automated CI/CD tests, and bypass security checks(SAST, SCA, and secret scanning). This increases the risk of breaking production code, introducing vulnerabilities, leaking secrets into Git history, accidentally overwriting work via force pushes, and failing change-management expectations under frameworks such as SOC 2, etc.

### 4.2 How would you prevent direct commits to `master`?
Enforce **GitHub Repository Rulesets** , or **Branch Protection Rules** on `master`:
Require a Pull Request before merging (typically 1–2 approving reviews, dismissing stale approvals on new commits, and `CODEOWNERS` sign-off on critical paths).
Require passing CI and security status checks (tests, SAST, SCA, secret scanning) prior to merge.
Restrict branch deletions and block force pushes.
Apply rules to administrators as well (no routine bypasses) and optionally require signed commits.

### 4.3 Repository Settings Changes Made
Enabled an active **Branch Ruleset (`protect-master`)** targeting the default branch (`master`) with:
Restrict deletions: **Enabled**
Block force pushes: **Enabled**
Require a pull request before merging: **Enabled**
Bypass list: **Empty** (enforced for repository admins too)
Required approvals: **`0` for this demo** *GitHub will block self-approval; in a team/production repo, this would typically be set to `1–2` alongside required CI/security status checks and/or `CODEOWNERS` reviews.*


![GitHub Branch Protection Settings](docs/images/branch-protection.png)

#### Verification: Direct Push Rejected
After enabling the ruleset, attempting an empty test commit push directly to `master` was rejected by GitHub.

![Rejected Direct Push to master](docs/images/direct-push-blocked.png)

