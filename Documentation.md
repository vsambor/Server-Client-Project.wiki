## Git

EACH TEAM MEMBER MUST CLONE THE PROJECT.

### Branching
*Before creating a new branch, make sure you are up to date with the master branch:*

```
$ git pull origin master
```

Don’t ever work on the master branch. Let’s refresh your memories on how to make branches:

```
$ git checkout branchName
```
or if you want to check it out directly, then use:

```
$ git checkout -b branchName
```

> Tip: Each branch should be made based on each feature, not page. <br>
> ex: `1-Project-Structure`, where 1 is the Issue number and the rest of the text is a simple max 3 words description, each separated by a dash.

* When you make a branch, it is only created locally. 

* You will continue to push your work on this local branch until you decided that the issue is solved.

* Now you have to rebase your branch on `master` branch and solve the conflicts (if needed); by doing this you will be sure that you have the last version of master.

* Next step is to `squash` all non important commits (means to combine multiple commits into one)

* Now you need to make your local branch to exist on your remote so your team members can see it.
To do this, use the following command.

```
$ git push --set-upstream origin your-branch-name
```

* The last thing you have to do is the `pull request` (or merge request) which you do it on github

### Recommended git interfaces software
* Source Tree
* GitKraken
* The default gitk & gitgui



