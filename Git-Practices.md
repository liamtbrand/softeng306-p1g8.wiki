# Git Practice
We should have made this document a long time ago, but better late than never.

## Branches
**Always** branch and merge from master. If someone else needs your code, add it to master, it is likely other people will need it too.

Single commit changes can be made directly to master without a merge, follow the pulling section, and make sure the tests pass.

## Branch Lifetime
Branches should be deleted when they are no longer needed. It is the responsibility of the person who made the branch to delete it.

## Merging
Merge into master on your local machine, run the tests and if they pass you can push. If they don't pass, run `git reset --hard` to undo the merge on master. Then go back to your other branch and fix the errors. Make sure that semantic conflicts are fixed when you merge. You can run the code in the middle of a merge and make changes.

Never merge master into your own branch and then fast-forward master to the merged commit. (This is mostly to remind myself not to do this). It makes the Git history hard to follow.

## Pulling
Always pull before pushing.

If there are new commits on the remote and you have local commits use `git pull --rebase` this avoids local commits causing merges.

If you have uncommitted changes run `git stash; git pull; git stash pop;`.

In both cases you may have merge conflicts, if you do complete the merge and pull more often next time, frequent pull will stop this happening.