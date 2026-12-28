# Git Installation and Configuration Log

## 1. Git Installation

**Command:**
```bash
git --version
```

**Output:**
```text
git version 2.56.1.windows.2
```

## 2. Global Git Configuration

**Command:**
```bash
git config --global --list
```

**Output:**
```text
user.email=vaishnavivr23041@gmail.com
user.name=Vaishnavi Rajguru
```

## 3. Default Branch Configuration

**Command:**
```bash
git config --global init.defaultBranch main
```

**Verification command:**
```bash
git config --global --get init.defaultBranch
```

**Output:**
```text
main
```

**Explanation:**

Setting the default branch name to main ensures that newly initialized Git repositories use main instead of master, maintaining consistency with modern GitHub conventions.

## 4. Basic Terminal Commands

### A. pwd

**Command:**
```powershell
pwd
```

**Output:**
```text
C:\Users\vaishnavi rajguru\java-programming-assignment-47402-vaishnavi
```

**Explanation:**

The pwd command displays the current working directory.

### B. ls

**Command:**
```powershell
ls
```

**Output:**
```text
README.md
```

**Explanation:**

The ls command displays the files and folders present in the current directory.

### C. cd

**Command:**
```powershell
cd ..
```

**Output verified using pwd:**
```text
C:\Users\vaishnavi rajguru
```

**Explanation:**

The cd command changes the current working directory. The cd .. command moves one directory level up.

## 5. Conclusion

Git was successfully installed and configured. The global username and email were verified, the default branch was set to main, and basic terminal commands were executed successfully.