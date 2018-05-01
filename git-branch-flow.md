Out of the wide range of ways different teams use git branches, we're using a straightforward approach.

# Feature branches

For most work, make a task-specific _"feature branch"_ or _"bugfix branch"_, make a series of edits and commits, merge in changes from master, then merge the result back to master, ideally using a _Pull Request_:
![Feature or bugfix branch](https://user-images.githubusercontent.com/1043120/39462139-49ca29e0-4cc4-11e8-8803-ed9de94b11c0.png)

There will be many such feature branches in progress at a time.

Sometimes it makes sense to continue adding to the feature branch after the Pull Request, but it's useful to delete the branch when you stop working on it to reduce the number of stale branches.

A _"development branch"_ is a term for a feature branch that may be shared by multiple developers and may hold a larger set of changes being staged for merging into master.


# Release branches

A _"release branch"_ is used to prepare and make a public release. After branching it from "master", you might merge in select bug fixes. After making the release, you might cherry-pick a specific bug fix to make a bug-fix release.

![Release branch](https://user-images.githubusercontent.com/1043120/39462196-9efb4296-4cc4-11e8-95e7-5244fa7f0d6c.png)

This diagram also shows a _tag_ on each release.

# Deleting old branches

See [this note in Issue #112, Removing my stale branches](https://github.com/CovertLab/wcEcoli/issues/112#issuecomment-373958095) about tagging and deleting stale branches. One can always go back to a tag (or any findable git commit) and make a branch from there if needed.