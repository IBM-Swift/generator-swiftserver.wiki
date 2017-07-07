**We will deploy the automated release process [soon](https://github.com/IBM-Swift/generator-swiftserver/pull/237), probably on the next release, this page will need a rewrite. For now, there is some detail in the [[Commit format documentation]] since the commit linter is already live and reviewing feature pull requests.**

Currently the release process is manual (it would be nice to automate it).

1. Create a new temporary branch from develop (eg: `git checkout develop && git checkout -b release_2_1_0`)
2. Update the CHANGES.md file

    1. Add a new dated section for the new version at the top of the file
    2. Fill in all the commit summaries since the last release (useful command: `git log --oneline master..develop`)
    3. (Optional) Edit / collapse commit summaries for clarity and brevity if necessary (be sure to retain the pull request ids)
    4. Commit the changes (eg: `git commit -am 'Update CHANGES.md for 2.1.0'`)

3. Update the package version as appropriate for the changes since the last release and [Semantic Versioning
](semver.org) (eg: `npm --no-git-tag-version version minor` for a semver-minor change) and commit the change (eg: `git commit -am '2.1.0'`).
4. Push the branch to github (eg: `git push origin release_2_1_0`)
5. Create a pull request from your branch to `master`
6. Review the PR, ensure tests pass, revise as necessary
7. Merge the pull request to `master` using the green "Create merge commit" button (**don't** use "Squash and Merge" or "Rebase and merge"), using the section added to the CHANGES.md as the merge commit message
8. Tag the resulting merge commit with the release version (eg: `git checkout master && git pull --ff-only origin && git tag 2.1.0 && git push origin 2.1.0`)
9. Update the `develop` branch with the new commits (eg: `git fetch origin && git checkout develop && git merge --ff-only origin/master && git push origin develop`)
10. Delete temporary release branch (you can use the button on the pull request, or the branches page); you may also want to clean up your local repository as well (eg: `git remote prune origin && git branch -d release_2_1_0`)
11. Publish the release to npm:

    1. Ensure up-to-date working directory on `master` (eg: `git checkout master && git pull --ff-only origin`)
    2. Ensure a clean working directory (check `git clean -n` gives no output or `git status` declares "working directory clean")
    3. `npm publish`
