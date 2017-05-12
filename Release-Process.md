Currently the release process is manual (it would be nice to automate it).

1. Create a new temporary branch from develop (eg: `git checkout develop && git checkout -b release_2_1_0`)
2. Update the CHANGES.md file

    1. Add a new dated section for the new version at the top of the file
    2. Fill in all the commit summaries since the last release (useful command: `git log --oneline master..develop`)
    3. (Optional) Edit / collapse commit summaries for clarity and brevity if necessary (be sure to retain the pull request ids)
    4. Commit the changes (eg: `git commit -am 'Update CHANGES.md for 2.1.0'`)

3. Update the package version as appropriate for the changes since the last release and [Semantic Versioning
](semver.org) (eg: `npm version minor --tag-version-prefix=''` for a semver-minor change, this command will automatically commit the change and tag it with the version number)
4. Push the branch to github (eg: `git push origin release_2_1_0`)
5. Create a pull request from your branch to `master`
6. Assuming all is well with the PR, either:
    * do a fast-forward merge from branch to `master` and push (`git checkout master && git merge --ff-only release_2_1_0 && git push origin master`)
    * click the green merge button (**don't** use "Squash and Merge" or "Rebase and merge")