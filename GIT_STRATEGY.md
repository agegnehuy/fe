## Git Strategy for This Project

This document explains the Git branching and workflow strategy used in this project.

## 1. Branching Strategy
We are using a Git Flow inspired workflow:

**main**:  
Production-ready code
Always stable
Only merges from develop or hotfixes

**develop:** 
Integration branch for new features
Regularly merged into main after testing

**feature/[feature-name]:**  
Created from develop for individual features
Example: feature/login-form

**hotfix/[hotfix-name]:** 
Created from main to fix urgent issues
Example: hotfix/typo-fix


## Commit Guidelines 
Use present tense in commit messages:  
✅ Add login form validation
❌ Added login form validation
Prefix commits for clarity (optional but recommended):
feat: → new feature
fix: → bug fix
chore: → maintenance tasks
docs: → documentation changes


## 3. Pull Requests (PRs)
Always create PRs from feature branches to develop
PRs should be reviewed by at least one team member
Use descriptive titles and link relevant issue numbers

## 4.Merging Strategy
Use Squash and Merge for feature branches to keep history clean
Hotfix branches can be merged directly into both main and develop
## 5. Tips
Always pull latest changes before starting a new feature:
git checkout develop
git pull origin develop

