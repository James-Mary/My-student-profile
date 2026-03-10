# 🚀 Git & GitHub Quick Reference Cheat Sheet

## Essential Commands You'll Use

### ⚙️ Initial Setup (First Time Only)

```bash
# Configure your identity
git config --global user.name "ENGR. IFEANYI JAMES CHIBUEZE"
git config --global user.email "your-email@example.com"

# Initialize a new repository
git init

# Check git version
git --version
```

---

### 📤 Pushing Code to GitHub (Most Important)

```bash
# 1. Check what files are modified
git status

# 2. Stage all changes
git add .

# 3. Create a commit with a message
git commit -m "Your message here"

# 4. Push to GitHub
git push origin main
```

**One-liner for updates:**
```bash
git add . && git commit -m "Update: Description" && git push origin main
```

---

### 🔗 Connecting to GitHub

```bash
# Add remote repository
git remote add origin https://github.com/USERNAME/repository-name.git

# Set default branch to 'main'
git branch -M main

# Verify remote is connected
git remote -v

# First push (use -u flag)
git push -u origin main
```

---

### 📋 Checking History & Status

```bash
# View all commits
git log

# View commit history (short version)
git log --oneline

# See current status
git status

# Difference between last change and current
git diff

# Show specific commit
git show <commit-id>
```

---

### 🌿 Working with Branches

```bash
# Create new branch
git branch feature-name

# Switch to branch
git checkout feature-name

# Create and switch in one command
git checkout -b feature-name

# List all branches
git branch -a

# Delete branch
git branch -d branch-name

# Merge branch into main
git checkout main
git merge feature-name
```

---

### ↩️ Undoing Changes

```bash
# Undo changes in current working directory
git checkout -- filename.html

# Unstage a file
git reset filename.html

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# Revert specific commit
git revert <commit-id>
```

---

### 📥 Pulling Updates

```bash
# Fetch latest from GitHub
git fetch origin

# Pull and merge latest changes
git pull origin main

# Fetch all branches
git fetch --all
```

---

### 👤 Authentication Tips

**For HTTPS:**
- First push may ask for credentials
- Enter GitHub username and password
- Or use Personal Access Token: https://github.com/settings/tokens

**For SSH (Advanced):**
```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your-email@example.com"

# Add SSH key to GitHub
# Copy from: ~/.ssh/id_ed25519.pub
# Instructions: https://github.com/settings/ssh/new
```

---

## 🔄 Typical Workflow

```bash
# 1. Make changes to your files (index.html, css, etc.)

# 2. Check what changed
git status

# 3. Stage changes
git add .

# 4. Commit with meaningful message
git commit -m "Fix: Update profile styling"

# 5. Push to GitHub
git push origin main

# ✅ AWS Amplify automatically deploys!
```

---

## 📝 Commit Message Best Practices

Use clear, descriptive messages:

```bash
✅ GOOD:
git commit -m "Add social media links to profile"
git commit -m "Fix: Mobile responsiveness issue"
git commit -m "Update skills section with new technologies"

❌ BAD:
git commit -m "update"
git commit -m "fix bug"
git commit -m "changes"
```

**Conventional Commits Format:**
```
feat: Add new feature
fix: Fix a bug
docs: Update documentation
style: Format code
refactor: Reorganize code
test: Add tests
chore: Maintenance tasks
```

---

## 🆘 Common Issues & Solutions

### Issue: "Please tell me who you are"
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Issue: "Permission denied (publickey)"
```bash
# Use HTTPS instead of SSH (easier for beginners)
git remote set-url origin https://github.com/USERNAME/repo.git
```

### Issue: "error: src refspec main does not match any"
```bash
# You haven't committed anything yet
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

### Issue: "fatal: destination path exists and is not an empty directory"
```bash
# Don't use 'git clone' in existing folder
# Go to parent folder and clone there
```

---

## 📊 Command Cheatsheet at a Glance

| Command | What It Does |
|---------|-------------|
| `git init` | Start tracking project |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Save changes locally |
| `git push` | Send to GitHub |
| `git pull` | Get latest from GitHub |
| `git status` | See what changed |
| `git log` | View history |
| `git branch` | Manage branches |
| `git checkout` | Switch branches |
| `git merge` | Combine branches |
| `git diff` | See exact changes |
| `git clone` | Copy repository |

---

## 🎯 For AWS Amplify Deployment

```bash
# After every change to your profile:
git add .
git commit -m "Update: [describe change]"
git push origin main

# Amplify automatically detects the push and redeploys!
# Monitor at: https://console.aws.amazon.com/amplify/
```

---

## 📚 Additional Resources

- **Official Git Quick Start:** https://git-scm.com/docs
- **GitHub Learning Lab:** https://lab.github.com/
- **Atlassian Git Tutorials:** https://www.atlassian.com/git
- **Try Git Interactive:** https://try.github.io/

---

**REMEMBER:** 
Every `git push` to main branch = Automatic AWS Amplify deployment! 🚀

---

Last Updated: March 2026
For: ENGR. IFEANYI JAMES CHIBUEZE
