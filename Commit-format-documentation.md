## Message formats

The current commit format is as follows:

`feat: your message`

`feat(topic): your message`

`fix: your message`

`fix(topic): your message`

The `feat` and `fix` formats will update the minor and patch respectively. But to have a major update you will need to add an additional line in, a breaking change could either result from a `feat` or a `fix` e.g.

```
feat: your message
BREAKING CHANGE: reason for the breaking change
```

This is following the [standard-version](https://github.com/conventional-changelog/standard-version#commit-message-convention-at-a-glance) format which allows `standard-version` to automatically update to the current version depending on the commit history and update the `CHANGES.md`. 

There is a commit linter which will check if you are following the format.

If there is only one commit, it will check if you have followed the format in that commit, else, if you have more than one commit it will check the title of the PR.

When merging, use `Squash and merge` and keep the title as is and remove the body of the message, however, if there is a `BREAKING CHANGE` ensure that you keep that message in the body of the message to ensure that we move to the correct version.