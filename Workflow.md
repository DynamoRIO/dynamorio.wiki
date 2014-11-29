# DynamoRIO Development Workflow

We use a centralized rebase workflow.  We have a central repository with a
single branch "master" and a linear history.  Developers work in local
topical branches but commit them to the "master" branch on the central
repository.

No local changes should be made to the local "master" branch: all changes
should occur on a topical branch.  For simplicity, pulls and pushes are
done directly on the topical branch, so normally the local "master" branch is
rarely used.

## Checking out the code

Clone the repository, either via ssh if you've set up ssh keys in your
Github profile:

```
git clone git@github.com:DynamoRIO/dynamorio.git
```

Or via https:

```
git clone https://github.com/DynamoRIO/dynamorio.git
```

Now run the development setup script:

```
make/git/devsetup.sh
```

## Working on a feature

Ensure origin is up to date:

```
git fetch origin
```

Then create a new branch for the feature or project, called a "topical"
branch.  Replace "topical" here with a name of your choice:

```
git checkout --track -b topical origin/master
```

If you've run the development setup script, you can shorten this to:

```
git newbranch topical
```

Now perform your work in the topical branch, committing locally.

## Merging upstream changes

To bring upstream changes into your local topical branch:

```
git pull --rebase
```

If you've run the development setup script, you don't need the `--rebase`
argument.

## Pushing local changes upstream

Once the code in your topical branch has been reviewed, passed the test
suite, and is ready to commit upstream, you can push it by running this
command while on the topical branch:

```
git push origin HEAD:master
```

If you've run the development setup script, you can shorten this to:

```
git dcommit
```

## Deleting a topical branch

Once you've pushed your changes upstream, you can delete your topical
branch with these commands (substituting your branch's name for "topical"):

```
git checkout master
git pull --rebase
git branch -d topical
```
