# Git Commands - Step by Step Guide

## Step 1: Initialize Git Repository
```bash
git init
```
This creates a new Git repository in your current folder.

---

## Step 2: Check Status
```bash
git status
```
This shows which files are untracked or modified.

---

## Step 3: Add Files to Staging Area
```bash
# Add all files
git add .

# OR add specific files
git add index.html
git add style.css
```
This stages your files, preparing them for commit.

---

## Step 4: Commit Your Changes
```bash
git commit -m "Initial commit: Added Hello Devansh page"
```
This saves your changes with a descriptive message.

---

## Step 5: Create Repository on GitHub
1. Go to https://github.com
2. Click on "New" or "Create repository"
3. Give it a name (e.g., "hello-devansh")
4. Don't initialize with README (we already have files)
5. Click "Create repository"

---

## Step 6: Add Remote Repository
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
```
Replace YOUR_USERNAME and YOUR_REPO_NAME with your actual GitHub username and repository name.

---

## Step 7: Rename Branch to Main (if needed)
```bash
git branch -M main
```
This renames your default branch to "main".

---

## Step 8: Push to GitHub
```bash
git push -u origin main
```
This uploads your code to GitHub. The `-u` flag sets the upstream branch.

---

## Future Updates - Quick Commands

After making changes to your files:

```bash
# 1. Check what changed
git status

# 2. Add changes
git add .

# 3. Commit changes
git commit -m "Description of what you changed"

# 4. Push to GitHub
git push
```

---

## Useful Additional Commands

### View commit history
```bash
git log
```

### View differences
```bash
git diff
```

### Create a new branch
```bash
git branch new-feature
git checkout new-feature
# OR use this shortcut
git checkout -b new-feature
```

### Switch branches
```bash
git checkout main
```

### Pull latest changes from GitHub
```bash
git pull
```

### Clone an existing repository
```bash
git clone https://github.com/USERNAME/REPO_NAME.git
```

---

## Common Issues and Solutions

### If you get "permission denied" error:
- Make sure you're logged into GitHub
- Use HTTPS URL or set up SSH keys

### If you get "rejected" error when pushing:
```bash
git pull origin main --rebase
git push origin main
```

### To undo last commit (keep changes):
```bash
git reset --soft HEAD~1
```

### To discard all local changes:
```bash
git reset --hard HEAD
```

---

## Best Practices

1. **Commit often** - Make small, frequent commits
2. **Write clear messages** - Describe what and why you changed
3. **Pull before push** - Always pull latest changes before pushing
4. **Use branches** - Create branches for new features
5. **Review before commit** - Use `git status` and `git diff` to review changes

---

Happy Coding, Devansh! 🎉
