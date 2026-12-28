# Git Commit History

## 1. Project Overview

This project demonstrates how to track changes using Git. Two files, watchlist.txt and ratings.txt, were created and committed separately.

## 2. Commit History

The following command displays the commit history:

```bash
git log --oneline
```

Output:

PS C:\Users\vaishnavi rajguru\java-programming-assignment-47402-vaishnavi> git log --oneline
937a3ea (HEAD -> tracking-changes-with-git-week1-54) Document Git commit history and beginner mistakes
ef3440b Add ratings for sci-fi movies
4a5524e Add five sci-fi movies to watchlist
4453fb8 (origin/tracking-changes-with-git-week1-54, origin/main, origin/HEAD, main) Initial commit
PS C:\Users\vaishnavi rajguru\java-programming-assignment-47402-vaishnavi>

## 3. Common Beginner Mistakes

### Mistake 1: Forgetting to use git add

Beginners sometimes create or modify files but forget to stage them before committing.

**How to avoid it:** Always run `git status` to check whether files are staged or untracked. Use `git add filename` before committing.

### Mistake 2: Using vague commit messages

Beginners sometimes use unclear messages such as "changes", "update" or "done".

**How to avoid it:** Write meaningful commit messages that clearly explain what was changed, such as "Add five sci-fi movies to watchlist".

## 4. Conclusion

Git helps developers track project changes through commits. Staging files separately and using meaningful commit messages makes project history easier to understand and manage.