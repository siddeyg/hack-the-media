# Command Reference - Hack the Media

**Version:** 1.0
**Last Updated:** 2025-11-16
**Audience:** Contributors and maintainers

---

## Overview

This document provides a comprehensive reference for all commands needed to work with the Hack the Media project. Since this is a documentation-only project, the workflow is straightforward and requires only basic git knowledge.

**No Build Tools Required:** This project has no package.json, no build scripts, no test runners, and no deployment tools. You only need git and a text editor.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Getting Started](#getting-started)
3. [Basic Workflow](#basic-workflow)
4. [Git Commands](#git-commands)
5. [File Operations](#file-operations)
6. [Contribution Workflow](#contribution-workflow)
7. [Advanced Git Operations](#advanced-git-operations)
8. [Troubleshooting](#troubleshooting)
9. [Best Practices](#best-practices)

---

## Prerequisites

### Required Software
- **Git** (version 2.0+)
- **Text Editor** (any: vim, nano, VSCode, Sublime, etc.)
- **Terminal/Command Line** access

### Recommended Software
- **Markdown Viewer** (for previewing changes)
  - Browser extensions (Markdown Preview Plus for Chrome)
  - VSCode with Markdown preview
  - Dedicated apps (Typora, MacDown, etc.)

### Skills Needed
- Basic git knowledge (clone, commit, push, pull)
- Basic markdown syntax
- Text editing

### No Installation Required
❌ No npm install
❌ No pip install
❌ No gem install
❌ No package managers needed

---

## Getting Started

### 1. Clone the Repository

```bash
# Clone via HTTPS
git clone https://github.com/siddeyg/hack-the-media.git

# Or clone via SSH (if you have SSH keys set up)
git clone git@github.com:siddeyg/hack-the-media.git

# Navigate into the project
cd hack-the-media
```

**Expected Output:**
```
Cloning into 'hack-the-media'...
remote: Enumerating objects: 150, done.
remote: Counting objects: 100% (150/150), done.
remote: Compressing objects: 100% (95/95), done.
remote: Total 150 (delta 55), reused 130 (delta 45)
Receiving objects: 100% (150/150), 45.21 KiB | 2.26 MiB/s, done.
Resolving deltas: 100% (55/55), done.
```

### 2. Explore the Repository

```bash
# List all files
ls -la

# View the main guide
cat README.md

# View project structure
tree
# Or if tree is not installed:
find . -type f -name "*.md" | sort
```

**Expected Files:**
```
.
├── README.md
├── software-engineers-media-guide.md
├── financial-media-guide.md
├── contributions.md
├── contributor_code.md
├── claude.md
└── docs/
    ├── INDEX.md
    ├── COMMAND_REFERENCE.md
    └── [other documentation]
```

### 3. Configure Git (First Time Only)

```bash
# Set your name
git config --global user.name "Your Name"

# Set your email
git config --global user.email "your.email@example.com"

# Verify configuration
git config --list
```

### 4. Set Up Your Fork (For Contributors)

```bash
# Fork the repository on GitHub (via web interface)
# Then add your fork as a remote

git remote add fork https://github.com/YOUR_USERNAME/hack-the-media.git

# Verify remotes
git remote -v
```

**Expected Output:**
```
origin  https://github.com/siddeyg/hack-the-media.git (fetch)
origin  https://github.com/siddeyg/hack-the-media.git (push)
fork    https://github.com/YOUR_USERNAME/hack-the-media.git (fetch)
fork    https://github.com/YOUR_USERNAME/hack-the-media.git (push)
```

---

## Basic Workflow

### Standard Contribution Flow

```bash
# 1. Make sure you're on the main branch
git checkout main

# 2. Pull latest changes
git pull origin main

# 3. Create a new branch for your work
git checkout -b feature/add-new-example

# 4. Make your edits
vim README.md  # Or use any text editor

# 5. Check what you changed
git status
git diff

# 6. Stage your changes
git add README.md

# 7. Commit with a clear message
git commit -m "Add example of social media manipulation from 2025"

# 8. Push to your fork
git push fork feature/add-new-example

# 9. Create a Pull Request via GitHub web interface
```

---

## Git Commands

### Status and Information

#### Check Repository Status
```bash
git status
```
**Use Case:** See which files have been modified, staged, or are untracked.

**Example Output:**
```
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  modified:   README.md

Untracked files:
  docs/NEW_FILE.md
```

#### View Commit History
```bash
# View recent commits
git log

# View last 5 commits with one line each
git log --oneline -5

# View commits with file changes
git log --stat

# View commits by specific author
git log --author="Your Name"

# View commits affecting a specific file
git log -- README.md
```

**Example Output:**
```
a1b4a15 Updated broken image links
66f04a6 Merge pull request #10 from tra38/outside_media
54c0408 Replace foreign with non-US
c1723be Add suggestion for 'outside media' consumption
```

#### View Changes
```bash
# View unstaged changes
git diff

# View staged changes
git diff --staged

# View changes in a specific file
git diff README.md

# View changes between branches
git diff main..feature/new-content

# View word-level diff (better for prose)
git diff --word-diff README.md
```

#### View Remote Information
```bash
# List all remotes
git remote -v

# Show details about a remote
git remote show origin

# List all branches (local and remote)
git branch -a
```

### Making Changes

#### Create a New Branch
```bash
# Create and switch to a new branch
git checkout -b feature/my-new-feature

# Or use the newer syntax
git switch -c feature/my-new-feature
```

**Naming Conventions:**
- `feature/description` - New content or features
- `fix/description` - Bug fixes or corrections
- `docs/description` - Documentation improvements
- `refactor/description` - Restructuring without changing content

#### Stage Changes
```bash
# Stage a specific file
git add README.md

# Stage multiple files
git add README.md software-engineers-media-guide.md

# Stage all markdown files
git add *.md

# Stage all changes in current directory
git add .

# Stage all changes in the repository
git add -A

# Interactively stage parts of files
git add -p README.md
```

#### Commit Changes
```bash
# Commit with inline message
git commit -m "Add example of tech conference manipulation"

# Commit with detailed message (opens editor)
git commit

# Commit all tracked changes (skip staging)
git commit -am "Fix typo in financial guide"

# Amend the last commit (use carefully!)
git commit --amend
```

**Good Commit Message Examples:**
```
Add Cambridge Analytica example to social media section
Fix broken link to NYT article about Cecil the Lion
Update financial media guide with 2025 examples
Refactor README structure for better readability
```

**Bad Commit Message Examples:**
```
Update
Fixed stuff
WIP
asdf
```

#### Push Changes
```bash
# Push to your fork
git push fork branch-name

# Push and set upstream tracking
git push -u fork branch-name

# Force push (use with extreme caution!)
git push --force fork branch-name

# Push to origin (if you have write access)
git push origin branch-name
```

### Syncing Changes

#### Pull Latest Changes
```bash
# Pull from main repository
git pull origin main

# Pull from your fork
git pull fork main

# Pull with rebase instead of merge
git pull --rebase origin main

# Fetch without merging
git fetch origin
```

#### Merge Changes
```bash
# Merge main into your feature branch
git checkout feature/my-feature
git merge main

# Merge with a commit message
git merge main -m "Merge latest changes from main"

# Abort a merge if there are conflicts
git merge --abort
```

#### Rebase Changes
```bash
# Rebase your branch onto main
git checkout feature/my-feature
git rebase main

# Interactive rebase (squash, edit, reorder commits)
git rebase -i HEAD~3

# Continue after resolving conflicts
git rebase --continue

# Abort a rebase
git rebase --abort
```

### Branch Management

#### List Branches
```bash
# List local branches
git branch

# List all branches (including remote)
git branch -a

# List branches with last commit
git branch -v
```

#### Switch Branches
```bash
# Switch to existing branch
git checkout main

# Or use newer syntax
git switch main

# Create and switch to new branch
git checkout -b new-branch

# Or newer syntax
git switch -c new-branch
```

#### Delete Branches
```bash
# Delete a local branch (safe - prevents deleting unmerged)
git branch -d feature/old-feature

# Force delete a local branch
git branch -D feature/old-feature

# Delete a remote branch
git push origin --delete feature/old-feature
```

### Undoing Changes

#### Discard Unstaged Changes
```bash
# Discard changes in a specific file
git checkout -- README.md

# Or newer syntax
git restore README.md

# Discard all unstaged changes
git checkout -- .

# Or newer syntax
git restore .
```

#### Unstage Changes
```bash
# Unstage a specific file
git reset HEAD README.md

# Or newer syntax
git restore --staged README.md

# Unstage all changes
git reset HEAD
```

#### Undo Commits
```bash
# Undo last commit but keep changes
git reset --soft HEAD~1

# Undo last commit and unstage changes
git reset HEAD~1

# Undo last commit and discard changes (dangerous!)
git reset --hard HEAD~1

# Revert a commit by creating a new commit
git revert abc123def
```

---

## File Operations

### Reading Files

```bash
# View entire file
cat README.md

# View file with pagination
less README.md

# View first 20 lines
head -20 README.md

# View last 20 lines
tail -20 README.md

# Search for text in a file
grep "confirmation bias" README.md

# Search recursively in all markdown files
grep -r "astroturfing" *.md
```

### Editing Files

```bash
# Edit with vim
vim README.md

# Edit with nano
nano README.md

# Edit with default editor
$EDITOR README.md

# Edit with VSCode
code README.md
```

### Creating Files

```bash
# Create a new empty file
touch docs/new-guide.md

# Create a file with content using heredoc
cat > docs/new-guide.md << 'EOF'
# New Guide Title

Content goes here...
EOF

# Or simply open in editor
vim docs/new-guide.md
```

### File Information

```bash
# Count lines in a file
wc -l README.md

# Count words
wc -w README.md

# Show file size
ls -lh README.md

# View file type
file README.md
```

---

## Contribution Workflow

### Complete Example: Adding a New Example

```bash
# Step 1: Start fresh from main
git checkout main
git pull origin main

# Step 2: Create a feature branch
git checkout -b feature/add-theranos-example

# Step 3: Edit the file
vim README.md
# Add your example to the appropriate section

# Step 4: Preview your changes
cat README.md | grep -A 10 -B 10 "Theranos"
# Or use a markdown previewer

# Step 5: Check what you changed
git diff README.md

# Step 6: Stage the changes
git add README.md

# Step 7: Commit with clear message
git commit -m "Add Theranos as example of access journalism

Details how tech media failed to critically investigate
Theranos due to access journalism incentives and PR control."

# Step 8: Push to your fork
git push -u fork feature/add-theranos-example

# Step 9: Create Pull Request
# Go to GitHub and create PR from your fork
```

### Complete Example: Fixing a Typo

```bash
# Quick fix workflow
git checkout main
git pull origin main
git checkout -b fix/readme-typo

# Make the fix
sed -i 's/teh/the/g' README.md

# Commit and push
git add README.md
git commit -m "Fix typo: 'teh' -> 'the'"
git push -u fork fix/readme-typo

# Create PR on GitHub
```

### Complete Example: Creating a New Guide

```bash
# Start from main
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/healthcare-media-guide

# Create the new file
cat > healthcare-media-guide.md << 'EOF'
# Healthcare and Medical Media Guide

[Your content here...]
EOF

# Edit and refine
vim healthcare-media-guide.md

# Add to git
git add healthcare-media-guide.md

# Commit
git commit -m "Add healthcare and medical media guide

New domain-specific guide covering:
- Pharmaceutical advertising influence
- Medical journal access issues
- Healthcare reporter incentives
- Clinical trial reporting bias"

# Push
git push -u fork feature/healthcare-media-guide

# Create PR
```

---

## Advanced Git Operations

### Interactive Rebase

```bash
# Squash last 3 commits into one
git rebase -i HEAD~3

# In the editor, change 'pick' to 'squash' for commits to combine
# Save and edit the combined commit message
```

**Example Interactive Rebase Session:**
```
pick abc123 Add first example
squash def456 Add second example
squash ghi789 Fix typo in examples

# All three commits will be combined into one
```

### Cherry-Picking

```bash
# Apply a specific commit from another branch
git cherry-pick abc123def

# Cherry-pick multiple commits
git cherry-pick abc123 def456 ghi789

# Cherry-pick without committing
git cherry-pick --no-commit abc123
```

### Stashing Changes

```bash
# Save current changes temporarily
git stash

# Save with a description
git stash save "Work in progress on new example"

# List all stashes
git stash list

# Apply most recent stash
git stash apply

# Apply and remove most recent stash
git stash pop

# Apply a specific stash
git stash apply stash@{1}

# Delete a stash
git stash drop stash@{0}

# Delete all stashes
git stash clear
```

### Searching History

```bash
# Search for a string in commit messages
git log --grep="Theranos"

# Search for when a string was added/removed
git log -S "confirmation bias" -- README.md

# Find when a file was deleted
git log --full-history -- deleted-file.md

# Show commits touching specific lines
git blame README.md
```

### Tags

```bash
# Create a tag
git tag v1.0

# Create an annotated tag
git tag -a v1.0 -m "Version 1.0 release"

# List all tags
git tag

# Push tags to remote
git push origin --tags

# Delete a tag
git tag -d v1.0

# Delete remote tag
git push origin --delete v1.0
```

---

## Troubleshooting

### Merge Conflicts

```bash
# When you encounter a merge conflict:

# 1. See which files have conflicts
git status

# 2. Open the conflicting file
vim README.md

# 3. Look for conflict markers:
<<<<<<< HEAD
Your changes
=======
Their changes
>>>>>>> main

# 4. Edit to resolve, removing markers

# 5. Stage the resolved file
git add README.md

# 6. Complete the merge
git commit

# Or if rebasing:
git rebase --continue
```

### Accidentally Committed to Wrong Branch

```bash
# If you haven't pushed yet:

# 1. See your commit hash
git log --oneline -1

# 2. Reset to before the commit
git reset --soft HEAD~1

# 3. Stash your changes
git stash

# 4. Switch to correct branch
git checkout correct-branch

# 5. Apply your changes
git stash pop

# 6. Commit on the right branch
git add .
git commit -m "Your message"
```

### Undo a Push

```bash
# If you pushed something wrong (use carefully!):

# 1. Reset locally
git reset --hard HEAD~1

# 2. Force push (DANGER: coordinate with team!)
git push --force fork branch-name
```

### Recover Deleted Commits

```bash
# View reflog (history of HEAD)
git reflog

# Find the commit you want to recover
# Look for entries like: abc123 HEAD@{1}: commit: Your message

# Recover it
git cherry-pick abc123

# Or reset to it
git reset --hard abc123
```

### Clean Up Repository

```bash
# Remove untracked files (dry run first!)
git clean -n

# Actually remove untracked files
git clean -f

# Remove untracked files and directories
git clean -fd

# Remove ignored files too
git clean -fdx
```

---

## Best Practices

### Commit Practices

1. **Atomic Commits:** Each commit should represent one logical change
   ```bash
   # Good: One fix per commit
   git commit -m "Fix broken link to NYT article"
   git commit -m "Add new example of social media manipulation"

   # Bad: Multiple unrelated changes in one commit
   git commit -m "Fix link and add example and update dates"
   ```

2. **Clear Messages:** Write commit messages that explain WHY, not WHAT
   ```bash
   # Good
   git commit -m "Add Theranos example to illustrate access journalism

   The Theranos case demonstrates how tech media failed to critically
   investigate due to PR access control and fear of losing access."

   # Bad
   git commit -m "Update README"
   ```

3. **Commit Often:** Small, frequent commits are better than large, infrequent ones
   ```bash
   # Better to have:
   - "Add background section to healthcare guide"
   - "Add examples to healthcare guide"
   - "Add antibodies to healthcare guide"

   # Than:
   - "Complete healthcare guide"
   ```

### Branch Practices

1. **Descriptive Names:** Use clear, descriptive branch names
   ```bash
   # Good
   feature/add-healthcare-guide
   fix/broken-link-readme
   docs/update-contribution-guide

   # Bad
   new-stuff
   test
   branch1
   ```

2. **Short-Lived Branches:** Merge branches quickly to avoid drift
   - Aim for branches that live < 1 week
   - Pull from main frequently
   - Keep scope focused

3. **Clean History:** Rebase before merging to keep history clean
   ```bash
   git checkout feature/my-feature
   git fetch origin
   git rebase origin/main
   git push --force-with-lease fork feature/my-feature
   ```

### Pull Request Practices

1. **Good PR Descriptions:**
   ```markdown
   ## Summary
   Adds a new healthcare media guide covering pharmaceutical
   advertising influence and medical journal access issues.

   ## Changes
   - Created healthcare-media-guide.md
   - Added link to main README
   - Updated INDEX.md

   ## Related Issues
   Closes #42
   ```

2. **Small PRs:** Easier to review and merge
   - Aim for < 500 lines changed
   - Focus on one feature/fix per PR
   - Split large changes into multiple PRs

3. **Self-Review:** Review your own PR before asking others
   ```bash
   # Check your diff before creating PR
   git diff origin/main..HEAD

   # Review on GitHub's "Files changed" tab
   # Look for: typos, debug code, sensitive info, consistency
   ```

### Workflow Best Practices

1. **Always Pull Before Starting Work:**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/new-work
   ```

2. **Test Locally:**
   ```bash
   # Even though there's no code, check:
   # - Markdown renders correctly
   # - Links are valid
   # - No typos

   # Use a markdown viewer or GitHub preview
   ```

3. **Keep Fork Synced:**
   ```bash
   # Regularly sync your fork with upstream
   git fetch origin
   git checkout main
   git merge origin/main
   git push fork main
   ```

---

## Quick Reference Cheat Sheet

### Daily Commands
```bash
git status                    # Check status
git pull origin main          # Get latest changes
git checkout -b feature/name  # Create branch
git add file.md               # Stage changes
git commit -m "message"       # Commit
git push fork branch-name     # Push to fork
```

### Common Workflows
```bash
# Quick fix
git checkout main && git pull origin main
git checkout -b fix/typo
# Edit file
git add file.md && git commit -m "Fix typo"
git push -u fork fix/typo

# Sync fork
git fetch origin
git checkout main
git merge origin/main
git push fork main

# Update feature branch
git checkout feature/my-feature
git merge main
# Or: git rebase main
```

### Emergency Commands
```bash
git stash                 # Save work temporarily
git reset --hard HEAD     # Discard all changes
git reflog                # Find lost commits
git merge --abort         # Cancel merge
git rebase --abort        # Cancel rebase
```

---

## Additional Resources

### Documentation
- [Git Official Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Markdown Guide](https://www.markdownguide.org/)

### Tools
- [GitHub Desktop](https://desktop.github.com/) - GUI for Git
- [GitKraken](https://www.gitkraken.com/) - Advanced Git GUI
- [VSCode](https://code.visualstudio.com/) - Editor with Git integration

### Learning
- [GitHub Learning Lab](https://lab.github.com/)
- [Git Immersion](http://gitimmersion.com/)
- [Learn Git Branching](https://learngitbranching.js.org/)

---

## Getting Help

### Within the Project
- Read [contributions.md](../contributions.md)
- Review [contributor_code.md](../contributor_code.md)
- Check existing Issues on GitHub
- Ask in Pull Request comments

### Git Help
```bash
# General help
git --help

# Help for specific command
git commit --help
git log --help

# Quick help (shorter)
git commit -h
```

### Community
- Stack Overflow: [git tag](https://stackoverflow.com/questions/tagged/git)
- Reddit: [r/git](https://www.reddit.com/r/git/)
- GitHub Community: [community.github.com](https://github.community/)

---

*This command reference is maintained as part of the Hack the Media documentation. Last updated: 2025-11-16*
