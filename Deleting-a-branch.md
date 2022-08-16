## Delete branch locally
`git branch -d localBranchName`

## Delete branch remotely
`git push origin --delete remoteBranchName`

## Delete all stale branches
`git remote prune origin`

## Delete a particular remote-tracking branch
`git branch -d -r origin/mybranch`