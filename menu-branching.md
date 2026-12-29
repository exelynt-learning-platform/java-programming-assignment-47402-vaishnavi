
# Git Branching and Merging Assignment

## 1. Branch Creation

Created a new branch named `add-desserts` using:

`git checkout -b add-desserts`

This command creates a new branch and switches to it.

## 2. Switching Between Branches

Used the following commands to switch branches:

- `git switch main` - Switches to the main branch.
- `git checkout -b add-desserts` - Creates and switches to the add-desserts branch.
- `git switch add-desserts` - Switches back to the add-desserts branch.

## 3. Adding Desserts

Added three desserts to the existing menu.txt file on the add-desserts branch:

1. Chocolate Brownie
2. Gulab Jamun
3. Cheesecake

Committed the changes using:

`git add menu.txt`

`git commit -m "Add three desserts to menu"`

## 4. Merging Branches

Switched to the main branch and merged add-desserts using:

`git switch main`

`git merge add-desserts`

The merge was successful, and the three desserts are now available in the main branch.

## 5. Git Commit History

Command:

`git log --oneline --graph`

Output:

* 54405f0 (HEAD -> main, add-desserts) Add three desserts to menu
* 2dfdf62 (branching-merging-week1-54) Add initial restaurant menu
* 4453fb8 (origin/main, origin/branching-merging-week1-54, origin/HEAD) Initial commit

## 6. Understanding Merge Conflicts

A merge conflict occurs when two branches modify the same part of a file, especially the same line, and Git cannot automatically decide which change to keep.

For example:

- Suppose the main branch changes a menu item on a particular line.
- At the same time, the add-desserts branch changes that same line differently.
- When we merge the branches, Git may report a merge conflict.

### How to Resolve a Merge Conflict

1. Run `git status` to identify the file with a conflict.
2. Open the conflicting file in VS Code.
3. Find the conflict markers:
   - `<<<<<<< HEAD` indicates the changes from the current branch.
   - `=======` separates the two versions.
   - `>>>>>>> add-desserts` indicates the incoming branch changes.
4. Edit the file and choose the correct content or combine both changes.
5. Remove all conflict markers.
6. Save the file.
7. Run `git add menu.txt`.
8. Run `git commit` to complete the merge if Git requires a merge commit.

## Conclusion

Git branching allows developers to work on separate features without directly changing the main branch. Merging combines changes from different branches, while merge conflicts can be resolved manually by reviewing and editing the affected files.
