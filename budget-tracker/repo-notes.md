
# Budget Tracker - Git Repository Notes

## 1. What does the .git folder store?

The `.git` folder stores all the information Git needs to track and manage a repository.

Important components:

- **objects:** Stores Git objects, including file contents, commits and directory information.
- **refs:** Stores references to branches and tags.
- **HEAD:** Indicates the currently checked-out branch or commit.
- **config:** Stores repository-specific configuration settings.
- **index:** Stores information about files in the staging area.
- **hooks:** Contains scripts that can execute during Git events.
- **info:** Stores additional repository information.
- **description:** Contains a short description of the repository.

## 2. Git Status Before Staging

Command:
`git status`

Output:

On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        expenses.txt
        repo-notes.md

nothing added to commit but untracked files present (use "git add" to track)

Explanation:

Both files are untracked because Git knows they exist in the folder but they have not yet been added to the staging area.

## 3. Git Status After Staging

Command:
`git add expenses.txt`

Then:
`git status`

Output:

On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   expenses.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        repo-notes.md

Explanation:

After running `git add expenses.txt`, the expenses.txt file moved into the staging area. It is now ready to be included in the next commit.

The repo-notes.md file is still untracked because it has not been staged.

## 4. Three Git File States

### 1. Working Directory

The working directory is where we create and modify files.

Example: When we create expenses.txt, it exists in the working directory. Initially, Git identifies it as an untracked file.

### 2. Staging Area

The staging area contains changes selected for the next commit.

Example: When we execute `git add expenses.txt`, the file moves into the staging area and becomes ready to commit.

### 3. Repository

The repository stores committed changes in Git history.

Example: When we execute `git commit`, the staged version of expenses.txt is saved in the local Git repository.

## Conclusion

Git helps us track changes through three main stages: the working directory, staging area and repository. Commands such as `git status`, `git add` and `git commit` help us manage these stages.
