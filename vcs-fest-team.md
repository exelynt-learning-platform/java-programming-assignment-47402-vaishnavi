

\# Version Control Explained for a College Fest Website Team



\## 1. What is Version Control?



Version Control is a system used to track and manage changes made to files and source code over time. It helps developers maintain different versions of a project, identify changes, and restore previous versions whenever required.



For a team of four students building a College Fest Management System using Java, version control is important because all four members may work on different modules of the same project.



For example:

\- Member 1: Student registration

\- Member 2: Event management

\- Member 3: Ticket booking

\- Member 4: Payment management



Version control allows all four members to work together, share their code, track changes, and avoid losing important work.



\## 2. Three Problems Git Would Solve



\### A. Lost Code



Problem: A developer may accidentally delete files or lose code due to a computer crash.



Example: Member 1 develops the student registration module, but their laptop crashes and the latest code is lost.



How Git helps: Git stores committed versions of the code. The developer can recover the previously committed version instead of writing everything again.



\### B. Overwritten Edits



Problem: Two developers may edit the same file, and one person's changes may accidentally overwrite the other's work.



Example: Member 2 adds event details to Event.java, while Member 3 adds validation code to the same file. One member's changes might replace the other's work.



How Git helps: Git allows developers to create separate branches and merge their changes. If both members edit the same part of a file, Git can identify a merge conflict so they can resolve it.



\### C. No History of Changes



Problem: Without version control, it is difficult to know who changed the code, when it was changed, and why.



Example: A team member changes the ticket booking module, but the new code causes an error. The team cannot easily identify which changes introduced the problem.



How Git helps: Git maintains a history of commits. Each commit contains a record of the changes and a message explaining the work. Developers can review previous versions and restore working code when needed.



\## 3. Difference Between Git and GitHub



Git and GitHub are related, but they are not the same.



Git:

Git is a distributed version control system installed on a developer's computer. It tracks code changes, manages branches, and allows developers to save different versions of their work.



GitHub:

GitHub is an online platform used to host Git repositories. It helps developers share code, collaborate, review changes, and manage projects.



\### Example Using the College Fest Project



Suppose four students are developing a College Fest Management System.



\- Member 1 develops the student registration module.

\- Member 2 develops the event management module.

\- Member 3 develops the ticket booking module.

\- Member 4 develops the payment module.



Each member uses Git on their computer to track changes and commit their work.



They push their branches to GitHub so that everyone can access the code. The team can review changes using pull requests and merge completed modules into the main branch.



Therefore, Git is the tool that tracks and manages code versions, while GitHub is the online platform that helps the team collaborate and share their work.



\## 4. Centralized vs Distributed Version Control



| Basis | Centralized VCS | Distributed VCS |

|---|---|---|

| Repository | One central repository | Every developer has a complete local repository |

| Internet | Usually needs server access | Most operations work offline |

| Backup | Mainly depends on the central server | Multiple copies of the repository exist |

| Speed | Many operations depend on the server | Most operations happen locally |

| Collaboration | Developers work through a central server | Developers can work independently and share changes |

| Examples | SVN, CVS | Git, Mercurial |



\### Which Version Control System Should Our Team Use?



Our four-member team should use Distributed Version Control, specifically Git.



Reasons:



1\. Every team member gets a complete copy of the project.

2\. Members can work independently, even without an internet connection.

3\. Each member can create a separate branch for their module.

4\. Git helps combine changes from different team members.

5\. Previous versions can be recovered if something goes wrong.



The team can use GitHub as the online platform to store the repository and collaborate.



\## Conclusion



Version control is important for managing software development projects, especially when multiple developers work together. By using Git and GitHub, our four-member team can track changes, prevent code loss, avoid overwriting work, and collaborate effectively while developing the College Fest Management System in Java.



