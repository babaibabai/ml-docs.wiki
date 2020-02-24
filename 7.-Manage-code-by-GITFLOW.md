# Developing phase
During developing phase only use **develop**, **feature** and **bugfix** branches
* Do not use **master** any more. We will only merge into **master** from **release** branch after actual release
* Use **develop** branch to branch your **feature** and **bugfix** branches off.
* Name you **feature** branches in the following convention: _feature/TASK-[task name]_. Every task = one branch
* Name your **bugfix **brnaches in the following convention: _bugfix/BUG-[bug name]_. Every bug = one branch.
* After **pull request** is approved please merge your **feature** and **bugfix** branches back to **develop** branch
* You may use git extentions built in gitflow plugin to preserve the naming convention.
# Pre-release phase
During the pre-release phase we create **release** branch off the **develop** branch. We apply fixes to **release** branch itself then (no **feature** or **bugfix** branches)
# After release
After release we merge release branch into **master** and **develop** and create version tag in **master**. Given fixes are needed after release we create **hotfix** branch off the corresponding version in **master** for each fix and then after fix merge it back to master

