# Open_Source_Contribution_Workflow

## 1. Check accounts
```bash
gh auth status
gh auth switch --user ACCOUNT_NAME
```

## 2. Check remotes
```bash
git remote -v
```

## 3. Add original repository
```bash
git remote add upstream ORIGINAL_REPOSITORY_URL
```

## 4. Synchronize fork
```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

## 5. Create feature branch
```bash
git switch -c fix/issue-description
```

## 6. Configure commit identity
```bash
git config user.name "Your Name"
git config user.email "YOUR_VERIFIED_EMAIL"
```

## 7. Commit and push
```bash
git add .
git commit -m "Fix issue description"
git push -u origin fix/issue-description
```

## 8. Create Pull Request
- Base: Original repository's main
- Compare: Your fork's feature branch
- Reference issue: `Closes #ISSUE_NUMBER`
- Allow edits by maintainers: Enabled

## 9. Comment on original issue
```text
I've submitted a fix for this issue in PR #PR_NUMBER.
Could you please review it? Thanks!
```

## 10. After merging
Synchronize your fork's main with upstream/main.


# 11. After PR is merged — Start the next contribution

## Step 1: Switch to main
```bash
git switch main
```

## Step 2: Delete the completed feature branch
```bash
git branch -d fix/hello.py
```

## Step 3: Fetch the original repository's latest changes
```bash
git fetch upstream
```

## Step 4: Merge upstream main into your local main
```bash
git merge upstream/main
```

## Step 5: Push the updated main to your fork
```bash
git push origin main
```

## Step 6: Create a new feature branch
```bash
git switch -c fix/new-issue-description
```

## Step 7: Work on the new issue

- Understand the issue.
- Discuss or claim it if required by the project.
- Modify the code.
- Run relevant tests.

## Step 8: Commit and push
```bash
git add .
git commit -m "Fix new issue description"
git push -u origin fix/new-issue-description
```

## Step 9: Create a new Pull Request

- Base: Original repository's main.
- Compare: Your fork's new feature branch.
- Reference the issue using `Closes #ISSUE_NUMBER`.
- Keep "Allow edits by maintainers" enabled.

## Step 10: Comment on the original issue

```text
I've submitted a fix for this issue in PR #PR_NUMBER.
Could you please review it? Thanks!
```

## Repeat

After the PR is merged, return to Step 1.