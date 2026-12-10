\#1. What is the difference between git fetch and git pull? Why did you fetch first in Part B, step 3?

Ans: git fetch downloads updates so I can look at them first. git pull downloads and adds them to my branch. I fetched first to see the teammate’s                            commits before pulling it.



\#2. Paste your rejected-push error from Part C. Explain why GitHub refused, and why git push --force would be a bad fix.

Ans: ! \[rejected] main -> main (fetch first)

error: failed to push some refs

GitHub already had the teammate’s commit, which I didn’t have locally. Force-pushing could overwrite the teammate’s work.



\#3. What do origin and origin/main refer to? What did the -u flag in git push -u set up?

Ans: origin is the nickname for my GitHub repository. origin/main is its main branch. -u links my local branch to the matching GitHub branch for future pushes and pulls.



\#4. What is the difference between a lightweight tag and an annotated tag? Which would you use for an official release, and why?

Ans: A lightweight tag is just a label on a commit. An annotated tag also records details and a message. I’d use an annotated tag for an official release because it includes more information.



\#5. Why should everyone open a pull request instead of pushing straight to main? Give two reasons.

Ans: A pull request lets teammates review changes before they reach `main. It also lets the team discuss changes and catch mistakes.

