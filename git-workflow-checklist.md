# Git Workflow Checklist - Two Laptops (Solo Developer)

## 🚀 INITIAL SETUP (One-Time Only)

### On Home Laptop (Creating the Project)

- [ ] **Create project folder**
  ```bash
  mkdir my-project
  cd my-project
  ```

- [ ] **Initialize Git repository**
  ```bash
  git init
  ```

- [ ] **Create .gitignore file**
  ```bash
  # Create the file
  touch .gitignore
  
  # Add common ignores (edit based on your project type)
  echo "node_modules/" >> .gitignore
  echo ".env" >> .gitignore
  echo "*.log" >> .gitignore
  echo ".DS_Store" >> .gitignore
  echo "__pycache__/" >> .gitignore
  echo "*.pyc" >> .gitignore
  ```

- [ ] **Make initial commit**
  ```bash
  git add .
  git commit -m "Initial commit: Project setup"
  ```

- [ ] **Install GitHub CLI** (if not already installed)
  ```bash
  # macOS
  brew install gh
  
  # Linux (Debian/Ubuntu)
  sudo apt install gh
  
  # Linux (Fedora/RHEL)
  sudo dnf install gh
  
  # Windows
  winget install --id GitHub.cli
  ```

- [ ] **Authenticate with GitHub**
  ```bash
  gh auth login
  # Follow prompts:
  # - Choose "GitHub.com"
  # - Choose "HTTPS"
  # - Authenticate with your credentials
  ```

- [ ] **Create GitHub repository from terminal**
  ```bash
  # Set default branch name
  git branch -M main
  
  # Create repo on GitHub and push in one command
  gh repo create my-project --public --source=. --push
  
  # Options explained:
  # --public (or use --private for private repo)
  # --source=. (uses current directory)
  # --push (automatically pushes your code)
  
  # Alternative: More control over settings
  # gh repo create my-project --public --source=. --remote=origin
  # git push -u origin main
  ```

- [ ] **Verify upload**
  - Refresh GitHub page - you should see your files!

---

### On Office Laptop (First Time Setup)

- [ ] **Clone the repository**
  ```bash
  # Navigate to where you want the project
  cd ~/projects
  
  # Clone from GitHub
  git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
  
  # Enter the project
  cd YOUR-REPO
  ```

- [ ] **Verify it worked**
  ```bash
  git status
  git log --oneline
  ```

✅ **Setup Complete! Now use the daily workflows below.**

---

## 📅 DAILY WORKFLOW

### Starting Work (On Either Laptop)

- [ ] **Open terminal and navigate to project**
  ```bash
  cd ~/path/to/my-project
  ```

- [ ] **Sync with GitHub (CRITICAL - Always do this first!)**
  ```bash
  git checkout main
  git pull origin main
  ```
  **Why?** Gets any work you did on the other laptop

- [ ] **Check current status**
  ```bash
  git status
  ```

### Making Changes (Small Updates - Direct to Main)

**Use this for:** Quick fixes, minor updates, simple changes

- [ ] **Make your code changes**
  - Edit files in your editor

- [ ] **Check what changed**
  ```bash
  git status
  git diff  # See exact changes (press 'q' to exit)
  ```

- [ ] **Stage changes**
  ```bash
  git add .
  # OR stage specific files:
  # git add filename.js anotherfile.py
  ```

- [ ] **Commit with descriptive message**
  ```bash
  git commit -m "Add user login form validation"
  ```

- [ ] **Push to GitHub**
  ```bash
  git push origin main
  ```

### Making Changes (Larger Features - Using Branches)

**Use this for:** New features, experimental code, major refactoring

- [ ] **Create and switch to feature branch**
  ```bash
  git checkout -b feature-name
  # Examples:
  # git checkout -b add-payment-system
  # git checkout -b refactor-database
  ```

- [ ] **Make your changes**
  - Edit files in your editor

- [ ] **Stage and commit** (can do multiple commits)
  ```bash
  git add .
  git commit -m "Descriptive message about what you did"
  
  # Make more changes...
  git add .
  git commit -m "Another commit message"
  ```

- [ ] **Push branch to GitHub**
  ```bash
  git push origin feature-name
  ```

- [ ] **Merge into main** (once feature is complete)
  ```bash
  # Switch back to main
  git checkout main
  
  # Merge your feature
  git merge feature-name
  
  # Push merged main
  git push origin main
  ```

- [ ] **Delete branch** (optional cleanup)
  ```bash
  # Delete locally
  git branch -d feature-name
  
  # Delete on GitHub
  git push origin --delete feature-name
  ```

### Finishing Work Session

- [ ] **Verify everything is pushed**
  ```bash
  git status
  # Should say: "nothing to commit, working tree clean"
  ```

- [ ] **Check remote sync**
  ```bash
  git log origin/main --oneline -5
  ```

---

## 🔄 SWITCHING BETWEEN LAPTOPS

### Leaving Current Laptop

- [ ] **Commit all work**
  ```bash
  git add .
  git commit -m "Work in progress: Description"
  ```

- [ ] **Push to GitHub**
  ```bash
  git push origin main
  # OR if on a branch:
  # git push origin branch-name
  ```

### Arriving at Other Laptop

- [ ] **Pull latest changes**
  ```bash
  git checkout main  # or your branch name
  git pull origin main
  ```

- [ ] **Continue working!**

---

## 🆘 COMMON COMMANDS & TROUBLESHOOTING

### Check What's Happening

```bash
# See current status
git status

# See commit history
git log --oneline --graph --all

# See what branch you're on
git branch

# See what remote repos are connected
git remote -v
```

### Undo Mistakes (Before Committing)

```bash
# Discard changes to a file
git checkout -- filename.js

# Unstage a file (after git add)
git reset filename.js

# Discard ALL uncommitted changes (⚠️ careful!)
git reset --hard
```

### Undo Mistakes (After Committing)

```bash
# Undo last commit, keep changes
git reset --soft HEAD~1

# Undo last commit, discard changes (⚠️ careful!)
git reset --hard HEAD~1
```

### Forgot to Pull Before Making Changes?

```bash
# If you have uncommitted changes:
git stash  # Hide your changes temporarily
git pull origin main  # Get latest
git stash pop  # Bring back your changes

# Resolve any conflicts if they appear
```

### Merge Conflicts

```bash
# After git pull or git merge shows conflicts:
# 1. Open the conflicted files
# 2. Look for <<<<<<< HEAD markers
# 3. Edit to keep what you want
# 4. Remove the conflict markers
# 5. Then:
git add .
git commit -m "Resolve merge conflict"
git push origin main
```

---

## 🎯 WORKFLOW DECISION TREE

```
Starting work?
│
├─→ YES → git pull origin main
│
└─→ Already working?
    │
    ├─→ Small change? 
    │   └─→ Work directly on main branch
    │
    └─→ Large feature?
        └─→ Create feature branch
```

```
Finishing work?
│
├─→ git add .
├─→ git commit -m "message"
├─→ git push origin [branch-name]
│
└─→ Done! Safe to close laptop.
```

---

## 📋 PRE-FLIGHT CHECKLIST (Before Closing Laptop)

- [ ] All files saved in editor
- [ ] `git status` shows "working tree clean" OR you've committed work in progress
- [ ] `git push` completed successfully
- [ ] Checked GitHub to confirm files are there

---

## 🔥 QUICK REFERENCE CARD

```bash
# Daily essentials
git pull origin main         # Start of day
git add .                    # Stage changes
git commit -m "message"      # Save snapshot
git push origin main         # Upload to GitHub

# Branch workflow
git checkout -b new-feature  # Create branch
git checkout main            # Switch to main
git merge new-feature        # Merge branch into main
git branch -d new-feature    # Delete branch

# Check status
git status                   # What's changed?
git log --oneline           # History
git diff                     # See changes
```

---

## 💡 PRO TIPS

1. **Commit early, commit often** - Better to have many small commits than one giant commit

2. **Write good commit messages:**
   - ❌ Bad: "fixed stuff"
   - ✅ Good: "Fix login button not responding on mobile"

3. **Pull before you push** - Always sync before starting work

4. **Branch names should be descriptive:**
   - ✅ `add-dark-mode`
   - ✅ `fix-payment-bug`
   - ❌ `feature1`

5. **Test before committing** - Make sure your code works!

---

## 🎓 UNDERSTANDING WHAT EACH COMMAND DOES

| Command | What It Does |
|---------|-------------|
| `git add` | Prepares files for commit (staging) |
| `git commit` | Saves a snapshot with a message |
| `git push` | Uploads commits to GitHub |
| `git pull` | Downloads commits from GitHub |
| `git status` | Shows what's changed |
| `git checkout` | Switches branches or restores files |
| `git branch` | Lists, creates, or deletes branches |
| `git merge` | Combines branches together |
| `git clone` | Downloads a repository for first time |

---

## 📞 WHEN TO USE WHAT

**Direct to Main (Simple Flow):**
- Bug fixes
- Documentation updates
- Small tweaks
- Solo projects with simple changes

**Branch Workflow (Organized Flow):**
- New features
- Experimental code
- Major refactoring
- When you want to keep main always working

---

**Last Updated:** Ready for your two-laptop workflow!
**Keep this handy as your Git reference guide!** 🚀
