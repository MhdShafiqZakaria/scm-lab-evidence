# Session 2 reflection

## Q1. How do Issues and pull requests together support change control?

The Issue records why a change is needed and what "done" looks like, so every change starts from an agreed reason with acceptance criteria. The pull request carries the actual change from a separate branch and gives a place to review and discuss it before it reaches main. Because my commit said "refs #1" and the PR said "Closes #1", GitHub linked them, and merging PR #2 closed Issue #1 automatically. This chain of Issue, branch, PR, review and merge means anyone can later trace a line in main back to the reason it was changed.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

Both branch-a and branch-b were created from the same commit on main, and both changed the same line of `session2/conflict-demo.md` in different ways (staging and production). After branch-a was merged, Git could not tell which version of that line was correct when merging branch-b, so it stopped and asked me to choose. A team can reduce such conflicts by keeping branches small and short-lived, pulling or merging main into their branch often, and agreeing in the Issue who is working on which file. Talking before two people edit the same setting also prevents conflicting decisions, not just conflicting text.

## Q3. What would be lost if people merged straight into main without a pull request?

There would be no review step, so mistakes, unrelated files or even secrets could go into main without a second person checking them. The link between the change and its Issue would also be weaker, because there would be no PR description with a closing keyword and no discussion attached to the change. The review comments and approval history that serve as evidence of control would disappear. In the end, main would be harder to trust and harder to audit, since nobody could easily show who checked a change and why it was accepted.
