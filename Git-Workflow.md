When working on a new feature or addition to the codebase:

## 1. Create new feature branch

Make sure you're on the master branch and update it with any recent changes. Then create a new branch from master.

```
git checkout master
git pull origin master
git checkout -b name-of-branch
```

## 2. Keep up to date

Occasionally update your code to keep track of any recent changes other team mates have made to master. Doing this often will make it easier to deal with merge conflicts, since you'll only be taking care of occasional ones instead of all of them at once.

```
git pull origin master
// fix merge conflicts, create a new commit for them if there are any
```

## 3. Create a PR

When you've finished your feature,  make it up to date with master, then create your PR in github.

```
git pull origin master
// fix merge conflicts, create a new commit for them if there are any
git push origin name-of-branch
```

After doing the above you should be able to create a PR in Github. Visiting the main page for our project should make it available.

When making small changes (e.g. readme fixes), we should probably update master directly ourselves. No need make a PR for small fixes.
