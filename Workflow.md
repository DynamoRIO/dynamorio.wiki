# DynamoRIO Development Workflow

We use a centralized rebase workflow.  We have a central repository with a
single branch "master" and a linear history.  Developers work in local
topical branches but commit them to the "master" branch on the central
repository.

No local changes should be made to the local "master" branch: all changes
should occur on a topical branch.  For simplicity, pulls and pushes are
done directly on the topical branch, so normally the local "master" branch is
rarely used.

Code reviews use either the online Rietveld system or GitHub pull requests.
Details are given below.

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
argument, and you can also use the `git pullall` alias.

## Requesting a code review

If you've run the development setup script,
you can request a code review via Rietveld for the changes on the current branch by executing:

```
git review
```

The review script will ask you for the email address of the reviewer.  You
can pass it directly via `-r`:

```
git review -r john.doe@emails.r.us
```

After making and committing changes in response to review comments, you can
upload a new patchset for the review by simply running `git review` again.
The script will query you for a summary of the new patchset.  This can be
passed directly via the `-s` flag:

```
git review -s "Addressed reviewer concerns"
```

See the [Code Review page](Code-Reviews) for more information on the review
process, including authentication issues with oauth2.

An alternative review process is to use GitHub pull requests, which now directly support rebase 
workflows and are integrated into our [continuous integration system](Test-Suite).  We have not yet created command-line tools for pull requests: they must be initiated from the GitHub web interfaces.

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

If you're using `git review`, you should also use `git dcommit` in order to
update the review page with the commit hash and to remove the marker in the
current branch that points at that particular review page.

## Deleting a topical branch

Once you've pushed your changes upstream, you can delete your topical
branch with these commands (substituting your branch's name for "topical"):

```
git checkout master
git pull --rebase
git branch -d topical
```

## Splitting up a feature branch

If you want to split off the first commit or two from a feature branch and
you issue a command like this:

```
git checkout -b tocheckin 35d4e9c87de22ec9b3a8a110cae2d83821c88ee0
```

The `tocheckin` branch will not be a tracking branch, and thus the `git
dcommit` will not work.  You'll need to issue this command:

```
git branch --set-upstream-to=origin/master tocheckin
```

If you've run the development setup script, you can run both commands at
once with:

```
git split tocheckin 35d4e9c87de22ec9b3a8a110cae2d83821c88ee0
```

## Useful aliases

Some potentially useful aliases that are not in the development setup
script include the common tasks of looking at the log of changes versus the
remote master:

```
git config alias.dlog "log --stat origin/master.."
```

And looking at the full diff versus the remote master:

```
git config alias.ddiff "diff origin/master.."
```

## No merge commits!

To re-iterate, we use a rebase workflow with a nice clean linear history.  No merge commits!