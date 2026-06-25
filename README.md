# Git Learning Notes: Handling File Deletions
## Scenario 1: Deletion without Commit
- **State:** File added to staging area, then deleted from working directory.
- **Git Action:** `git add -A`
- **Result:** The deletion is staged. The file is effectively removed from the staging area. Git "forgets" the file.
## Scenario 1: Deletion after Commit
- **State:** File added, committed, then deleted from working directory.
- **Git Action:** `git add -A` followed by `git commit -m "..."`
- **Result:** The deletion is recorded in the commit history. The file remains in previous commits 
