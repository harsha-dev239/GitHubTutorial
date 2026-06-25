- type C:\Users\hrjan\.ssh\config for ssh key of this project

# Git Learning Notes: Handling File Deletions
## Scenario 1: Deletion without Commit
- **State:** File added to staging area, then deleted from working directory.
- **Git Action:** `git add -A`
- **Result:** The deletion is staged. The file is effectively removed from the staging area. Git "forgets" the file.
## Scenario 2: Deletion after Commit
- **State:** File added, committed, then deleted from working directory.
- **Git Action:** `git add -A` followed by `git commit -m "..."`
- **Result:** The deletion is recorded in the commit history. The file remains in previous commits 


### Commands
#### 1. **git remote add origin <url>:** It creates a connection between the local folder on computer and repository on a remote server like GitHub.
  - **git remote :** It tells git you are managing remote connections
  - **add :** The specific command to create a new entry.
  - **origin :** The nickname for URL
  - **< url > :** The actual web address of the repository.

