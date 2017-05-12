Currently the release process is manual (it would be nice to automate it).

1. Create a new temporary branch from develop (eg: `git checkout develop && git checkout -b release_2_1_0`)
2. Update the CHANGES.md file

    1. Add a new dated section for the new version at the top of the file
    2. Fill in all the commit summaries since the last release (useful command: `git log --oneline master..develop`)
    3. (Optional) Edit / collapse commit summaries for clarity and brevity if necessary (be sure to retain the pull request ids)
    4. Commit the changes (eg: `git commit -am 'Update CHANGES.md for 2.1.0'`)

3. Update the package version as appropriate for the changes since the last release and [Semantic Versioning
](semver.org) (eg: `npm version minor --tag-version-prefix=''` for a semver-minor change, this command will automatically commit the change and tag it with the version number)
4. Edit the commit message to include the list of changes since the last version (from the CHANGES.md) (eg: `git commit --amend`)
5. Push the branch to github (eg: `git push origin release_2_1_0`)
6. Create a pull request from your branch to `master`
7. Assuming all is well with the PR, either:
    * do a fast-forward merge from the temporary release branch to `master` and push it and the release tag (`git checkout master && git merge --ff-only release_2_1_0 && git push origin master && git push origin 2.1.0`)
    * click the green "Create merge commit" button (**don't** use "Squash and Merge" or "Rebase and merge") and tag the resulting merge commit on master with the version (eg: `git checkout master && git pull --ff-only origin && git tag 2.1.0 && git push origin 2.1.0`); you will also need to update `develop` with the new merge commit (eg: `git checkout develop && git pull --ff-only origin && git merge --ff-only master && git push origin develop`)
8. Delete temporary release branch (you can use the button on the pull request, or the branches page); you may also want to clean up your local repository as well (eg: `git checkout develop && git remote prune origin && git branch -d release_2_1_0`)