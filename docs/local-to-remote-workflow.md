# Publishing a Local Git Repository to GitHub

## 1. Introduction

Git is a distributed version control system that allows
developers to track changes and maintain project history
on their local computers.

GitHub provides remote repository hosting and collaboration
features that allow developers to share and manage their work.

Publishing a local repository connects these two environments.

## 2. Prerequisites

- Git installed and configured.
- A GitHub account.
- An empty GitHub repository.
- A configured Git command-line environment.

## 3. Initialize the Local Repository

Create a project directory and navigate into it.

Initialize Git:

```bash
git init
```

This creates the repository metadata required to track
changes and maintain the project's commit history.

## 4. Stage and Commit Project Files

Add the project files to the staging area.

For example:

```bash
git add README.md
```

Create a commit:

```bash
git commit -m "Add initial project documentation"
```

A commit records the staged changes in the repository history.

## 5. Connect the Remote Repository

Create an empty repository on GitHub.

Connect the local repository to the remote repository:

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

The remote named origin is the conventional alias
for the primary remote repository.

Replace USERNAME and REPOSITORY with the appropriate
GitHub username and repository name.

## 6. Verify the Remote Configuration

Execute:

```bash
git remote -v
```

This displays the remote URLs used for fetching
and pushing repository data.

## 7. Publish the Main Branch

Upload the local main branch to GitHub:

```bash
git push --set-upstream origin main
```

This publishes the branch and establishes an upstream
tracking relationship between the local and remote branches.

## 8. Conclusion

The local-to-remote workflow allows developers to maintain
project history locally while sharing their work through GitHub.

Understanding repository initialization, staging, commits,
remote configuration, and pushing is fundamental to
collaborative software development.