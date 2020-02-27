## Github Cheat Sheet

### Checking out a remote example x10rework
git checkout -b x10rework --track origin/x10rework

### Reseting
git clean -d -x -f
will remove untracked files, including directories (-d) and files ignored by git (-x). Replace the -f argument with -n to perform a dry-run or -i for interactive mode, and it will tell you what will be removed.

### Delete a local branch
$ git branch -d OVRC-0000-remove-schedule-status 

### Delete a remote branch
git push origin --delete OVRC-0000-remove-schedule-status

### Done with a feature branch?
1. Pull into stable w/ Github web UI
1. From the applications local directory (i.e. ~/code/_applicationName_)
    1.  Be sure that the deleting branch isn't checked out by checking out stable:
 
            $ git checkout stable
    1.  Might as well 'pull' to make sure we're up to date and get our newly merged feature into our local:

            $ git pull

    1.  Delete the remote feature branch:

            $ git push origin -delete feature/<featureName>

    1.  Now delete the local feature branch:

            $ git branch -d feature/<featureName>

    1.  Now prune the origin:

            $ git remote prune origin --dry-run
            $ git remote prune origin

    1.  Check refs with:

            $ git show-ref

    1.  Check branches with

            $ git branch
            $ git branch -r

### Catching up to someone else's feature merge?
1. Checkout Stable

        $ git checkout stable
1. Prune the old stuff

        $ git remote prune origin --dry-run
        $ git remote prune origin
1. Pull stable down into local

        $ git pull origin stable

