# Git Commit History

## 1. Project Overview

This project demonstrates how to track changes using Git. Two files, watchlist.txt and ratings.txt, were created and committed separately.

## 2. Commit History

The following command displays the commit history:

```bash
git log --oneline
```

Output:

(Paste your actual output here after making the third commit.)

## 3. Common Beginner Mistakes

### Mistake 1: Forgetting to use git add

Beginners sometimes create or modify files but forget to stage them before committing.

**How to avoid it:** Always run `git status` to check whether files are staged or untracked. Use `git add filename` before committing.

### Mistake 2: Using vague commit messages

Beginners sometimes use unclear messages such as "changes", "update" or "done".

**How to avoid it:** Write meaningful commit messages that clearly explain what was changed, such as "Add five sci-fi movies to watchlist".

## 4. Conclusion

Git helps developers track project changes through commits. Staging files separately and using meaningful commit messages makes project history easier to understand and manage.