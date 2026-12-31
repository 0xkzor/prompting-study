# GitHub

Keep your work safe, step by step. 36 words.

## Step by step

### Repository

Instead of: save my project online
Meaning: A project folder that remembers every version. People say "repo".
Use it when: You start any project you care about.
What you get: You never lose work, and you can go back to any day.
Say: Set up a repository for this folder and tell me each command before you run it.
Steps:
1. On github.com press +, then New repository.
2. Give it a name, choose Private, then create it.
3. In PowerShell, inside your folder, run `git init -b main`

### .gitignore

Instead of: don’t upload this file
Meaning: A list of files that must stay on your computer.
Use it when: Before the first time you save to GitHub.
What you get: Passwords and junk files never go online.
Say: Write a .gitignore for this project. It must include .env and node_modules.
Steps:
1. Make a file with the exact name `.gitignore`
2. Put `.env` on one line and `node_modules` on the next.
3. Do this before your first commit.

### Commit

Instead of: save this version
Meaning: A saved point in your project, with a short note.
Use it when: Something works and you want to keep that moment.
What you get: A clear history, where you can see what changed and when.
Say: Build my notes app step by step. Make a commit after each working step, with a message that says what changed.
Steps:
1. Run `git add .`
2. Run `git commit -m "First version"`
3. If it asks who you are, set `git config --global user.name` and `user.email` once.

### Remote

Instead of: connect it to GitHub
Meaning: The online copy that your folder is linked to.
Use it when: The project is only on your computer.
What you get: Your computer knows where to send your work.
Say: Connect this folder to my GitHub remote and check that the link is right.
Steps:
1. Copy the address from your repo page.
2. Run `git remote add origin https://github.com/YOU/my-site.git`
3. Check it with `git remote -v`

### Push

Instead of: upload it
Meaning: Sending your saved versions to GitHub.
Use it when: You want your saved work online.
What you get: Your work is safe online, even if the laptop dies.
Say: Push the main branch to GitHub and tell me when it’s done.
Steps:
1. Run `git push -u origin main`
2. The first time, sign in when the browser opens.
3. Refresh the repo page. Your files are there.

### README

Instead of: explain what this project is
Meaning: The front page of a repo. It says what it is and how to run it.
Use it when: Someone else, or you next year, will open it.
What you get: You, or anyone else, can understand it a year later.
Say: Write a short README: what it does, how to run it, and one screenshot.
Steps:
1. Make a file called `README.md`
2. Write what it is, how to start it, and what is missing.
3. Commit and push it.

### Branch

Instead of: try something without breaking it
Meaning: A separate copy of the project where you can experiment.
Use it when: You want to try an idea safely.
What you get: The working version stays safe while you test.
Say: Make a new branch for the new header. Don’t touch main.
Steps:
1. Run `git switch -c new-header`
2. Work and commit as usual.
3. Go back any time with `git switch main`

### Pull request

Instead of: check it before adding it
Meaning: A request to add your branch to the main version.
Use it when: You want to look before it joins the real one.
What you get: You see every change in one place before it goes in.
Say: Open a pull request with a short summary and a list of what I should test.
Steps:
1. Run `git push -u origin new-header`
2. On GitHub press Compare and pull request.
3. Read the Files changed tab.
4. Happy? Press Merge.

### Revert

Instead of: go back, it broke
Meaning: Undoing one saved version by adding a new one.
Use it when: The last change broke it.
What you get: The mistake is gone, and the history stays honest.
Say: Revert the last commit and tell me what comes back.
Steps:
1. Find the version with `git log --oneline`
2. Run `git revert abc1234`, using its real number.
3. Run `git push`

### GitHub Actions

Instead of: test it by itself every time
Meaning: Small jobs that GitHub runs for you after each push.
Use it when: You keep forgetting to test.
What you get: Tests run without you, and broken code gets caught.
Say: Add a GitHub Actions workflow that runs my tests on every push.
Steps:
1. Ask Claude to write `.github/workflows/test.yml`
2. Commit and push it.
3. Open the Actions tab. Green means it worked.

## Everyday commands

### Clone

Instead of: get the project on my laptop
Meaning: Copies a whole project with its history.
Use it when: The project is only online.
What you get: You can work on it at home.
Say: Clone this repository into my Documents folder and tell me how to run it.

### Pull

Instead of: get the latest changes
Meaning: Brings new changes to your computer.
Use it when: You or a friend changed it elsewhere.
What you get: You work on the newest version.
Say: Pull the latest main before we start.

### Staging

Instead of: choose what to save
Meaning: Picking which changes go in the next commit.
Use it when: You changed many things at once.
What you get: Clean, small saves.
Say: Stage only the header changes, not the settings file.

### Diff

Instead of: what did I change?
Meaning: Shows each changed line.
Use it when: You forgot what you did.
What you get: No surprises.
Say: Show me the diff and explain it in plain words before we commit.

### Commit history

Instead of: what did we do last week?
Meaning: The list of all saved versions.
Use it when: You come back after a break.
What you get: You can see the story.
Say: Read the commit history and tell me what happened this week.

### Merge

Instead of: put my changes in
Meaning: Joins one branch into another.
Use it when: Your idea works.
What you get: Your idea becomes real.
Say: Merge the header branch into main, if all tests pass.

### Merge conflict

Instead of: it says conflict
Meaning: Two people changed the same line.
Use it when: Git stops and shows strange marks.
What you get: You choose which one stays.
Say: There’s a merge conflict. Show both versions and ask me which one to keep.

### Stash

Instead of: put this aside for a minute
Meaning: Hides unfinished work for later.
Use it when: You must fix something else now.
What you get: A clean start without losing anything.
Say: Stash my changes, switch to main, then bring them back.

### Rebase

Instead of: make the history clean
Meaning: Moves your work on top of the newest version.
Use it when: Your branch is behind main.
What you get: A straight, simple history.
Say: Explain what rebase would do here. Do it only on my own branch.

### Tag

Instead of: mark this version
Meaning: A name on one exact version.
Use it when: You release something.
What you get: You can always find 1.0.
Say: Tag this version as v1.0.0.

### Amend

Instead of: I forgot one file
Meaning: Changes the last commit.
Use it when: You notice a small mistake right away.
What you get: No extra "oops" commit.
Say: Amend the last commit with the missing file. We haven’t pushed yet.

### Cherry-pick

Instead of: only take that one change
Meaning: Copies one commit to another branch.
Use it when: You need one change, not all.
What you get: You get the fix without the rest.
Say: Cherry-pick only the login fix into main.

### Git blame

Instead of: who changed this line?
Meaning: Shows who changed each line, and when.
Use it when: A line looks strange.
What you get: You know whom to ask.
Say: Use git blame on this line and tell me why it was changed.

## Working on GitHub

### Issue

Instead of: write down this problem
Meaning: A note about a bug or an idea.
Use it when: You find a bug but can’t fix it now.
What you get: Nothing is forgotten.
Say: Open an issue: what happens, what should happen, steps to repeat.

### Fork

Instead of: my own copy of his project
Meaning: Your copy of someone’s repository.
Use it when: You want to change someone’s project.
What you get: You can change it freely.
Say: Fork this project and tell me what the licence lets me do.

### Open source

Instead of: can I use this for free?
Meaning: Code that everyone can read.
Use it when: Someone has surely built it already.
What you get: You don’t start from zero.
Say: Find an open source project for this and check its licence and last update.

### License

Instead of: am I allowed to use it?
Meaning: The rules for using the code.
Use it when: You share or use code.
What you get: No trouble later.
Say: Which license should I pick if anyone may use it but must name me?

### Release

Instead of: give people a file to download
Meaning: A packaged version with notes.
Use it when: People ask where to download it.
What you get: People get the right file.
Say: Make a release v1.2 with the APK and 5 lines of what’s new.

### Changelog

Instead of: what’s new?
Meaning: A list of changes for people.
Use it when: You update the app.
What you get: Users know what changed.
Say: Write a changelog from the commits, in words my users understand.

### Private repository

Instead of: don’t let others see it
Meaning: Only people you add can see it.
Use it when: It’s for a client or not ready.
What you get: Your work stays yours.
Say: Make this a private repository and list who has access.

### Branch protection

Instead of: nobody should break main
Meaning: Rules before main can change.
Use it when: More than one person works on it.
What you get: The live version stays safe.
Say: Turn on branch protection: no direct push to main, tests must pass.

### Collaborator

Instead of: let my friend work on it
Meaning: A person who may change the project.
Use it when: Someone joins you.
What you get: You work together.
Say: Add my friend as a collaborator and tell me what he will be able to do.

### Actions secret

Instead of: where do I put the key on GitHub?
Meaning: A hidden value for GitHub Actions.
Use it when: A workflow needs a key.
What you get: Keys stay out of the code.
Say: Tell me how to add the Cloudflare key as an Actions secret. I’ll type it myself.

### GitHub Pages

Instead of: free website from GitHub
Meaning: Free hosting for simple sites.
Use it when: You need a small free page.
What you get: A live page in minutes.
Say: Put this simple site on GitHub Pages and tell me its limits.

### Dependabot

Instead of: tell me when it’s old
Meaning: A robot that offers updates.
Use it when: Your project uses many packages.
What you get: Old packages don’t surprise you.
Say: Turn on Dependabot, one group of updates a week.

### Code owner

Instead of: who must check this?
Meaning: The person who must approve a file.
Use it when: A mistake there would be serious.
What you get: The right person looks at it.
Say: Make me the code owner of the payments folder.
