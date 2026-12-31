# Git Commit

Execute git diff to analyze all changes. Summarize and articulate all changes into a suitable git commit message following conventional commit format. Then stage only the files that belong in this commit, by name (never git add -A or git add .), and create the commit with that message. If you are not sure a file belongs, leave it out and say so.

## Usage

```text
/git-commit
```

## Description

This command automates the git commit process by:

1. Running `git diff` to analyze all unstaged changes
2. Creating a descriptive commit message based on the changes
3. Staging only the files that belong in the commit, by name
4. Committing with the generated message

The commit message will follow conventional commit format and accurately describe the nature and purpose of the changes.
