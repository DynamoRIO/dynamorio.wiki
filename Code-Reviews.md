# Code Reviews

A code review is required for any change to the central repository.  This
is regardless of how seemingly trivial the change is!  ***All changes must
be reviewed!***

Our primary review workflow uses Rietveld and is described first.  However, we are currently experimenting with GitHub pull requests, which now support rebase workflows.  This is described further below.

## The Review Process for Rietveld

We use web-based reviews using the [Rietveld code review
site](http://codereview.appspot.com).  We upload review requests using the python
script `make/upload.py`, which was obtained from
http://codereview.appspot.com/static/upload.py.  We use a front-end script
`make/git/git_review.sh`, accessed via the alias `git review`.  Be sure
that you have run the development setup script `make/git/devsetup.sh` and
that python is on your path.

We are currently experimenting with an alternative review workflow using GitHub pull requests, which now support rebase workflows.  See below for more information.

We support one commit per branch, so use a separate branch to review each
piece of a large feature that is intended to be a separate push to the
central repository.

### Authentication

We use oauth2 to authenticate to the code review site.  By default, each review upload and finalization will auto-launch a web browser where you will need to authenticate.  To automate the process, visit https://codereview.appspot.com/get-access-token and store the text token displayed there into a file located at `$HOME/.codereview_dr_token`.  The `git review` script looks for that file and will pass the token to `upload.py`.  If you receive a 401 error, the token has expired and must be updated.

For repositories that reside on headless linux servers, the text-mode browser [elinks](http://www.elinks.cz) can obtain the token from within the terminal. The first token request using elinks will require a manual login, and after that the following command can be used to print the token to stdout:

    elinks -dump 1 https://codereview.appspot.com/get-access-token | tail -1 | awk '{print $1}'

### Requesting a Review

Make sure you have built and tested your changes using the [pre-commit test
suite](Test-Suite) before requesting a review.  Re-run
the test suite after merging or making any changes during the review
process, prior to the final push.

Request a review by running:

```
git review
```

The review script will ask you for the email address of the reviewer.  You
can pass it directly via `-r`:

```
git review -r john.doe@emails.r.us
```

The `git review` command creates a new page on the Rietveld site.  It
should print some output similar to this:

```
% git review -r john.doe@emails.r.us
Using oauth2 token from /home/john.doe/.codereview_dr_token
Creating a new code review request.
Uploading the review...
Upload server: codereview.appspot.com (change with -s/--server)
Issue created. URL: http://codereview.appspot.com/187770044
Uploading base file for make/git/git_review.sh
Uploading base file for make/git/devsetup.sh
[review 39db994] Add new code review front end: "git review"
 2 files changed, 160 insertions(+), 1 deletion(-)
 create mode 100755 make/git/git_review.sh
```

The line that says `Issue created.  URL:` gives the URL of the review page
(in this case, http://codereview.appspot.com/187770044).  The `git review`
command automatically sends email to the reviewer and to the dynamorio-devs
googlegroups mailing list.

The initial `git review` command edits your commit message to include a
comment that points at the review page:

```
Review-URL: https://codereview.appspot.com/187770044
```

That provides a record of the review and associates it permanently with
this set of code changes.

### Additional Patchsets

Upon receiving the email requesting a review, the reviewer will visit the
page and add comments, including comments on individual lines.  Once the
reviewer "publishes" the comments, you will receive an email.  You should
view the comments, address them in your code, and reply to each comment on
the review site (typically by saying "Done" if you agree with the request
and have made the change in your code).

Reply to comments individually at the point in the code view where they appear.
Do not simply reply at the top level, as such comments are not visible in
the conversation thread tied to their patchset, making it difficult to review
across multiple patchsets.

After making and committing changes in response to review comments, you can
upload a new patchset for the review by simply running `git review` again.
The script will query you for a summary of the new patchset.  This can be
passed directly via the `-s` flag:

```
git review -s "Addressed reviewer concerns"
```

This will add a new patchset to the same review page and again send email
to the reviewer and mailing list.

Try to avoid rebasing your branch in between patchsets.  This makes it confusing for the reviewer, as the difference between the patchsets now shows unrelated changes, complicating the review process.

### LGTM

The process continues until you receive a "LGTM" ("Looks Good To Me")
comment from the reviewer.  At this point, merge your code with any
upstream changes, make any additional requested changes, re-run the test
suite one last time, and then commit the changes with:

```
git dcommit
```

The `git dcommit` command will edit the review page with your final
patchset and a link to the commit in the central repository, as well as
remove the bookkeeping about which review the current branch is associated
with.  Thus, the next time you run `git review`, a brand-new review page
will be created.

## Alternative: Github Pull Requests

An alternative review process is to use GitHub pull requests, which now directly support rebase 
workflows and are integrated into our [continuous integration system](Test-Suite).  We have not yet created command-line tools for pull requests: they must be initiated from the GitHub web interfaces.

We are still experimenting with the best workflow for pull requests.  Treating each set of modifications (each patchset, in Rietveld terms) as a separate commit in the pull request for easier side-by-side viewing by the reviewer seems the best way to go, with a squash-and-fast-forward-merge to end up with a single commit to master.

To create a pull request, fork the repository into your private GitHub account, create a branch in your private repository, push your changes to that branch, and submit a pull request using the web interface from your branch back onto the upstream repository.

When performing the squash-and-merge, be sure to edit the final commit message (after pressing the squash-and-merge button, Github presents the final message in an edit box) to create a clean description of the commit without the messy incremental steps from the multiple commits fixing small issues during the review process. It can be a good idea to have each additional commit include the proposed final message so that the reviewer can review that as well: but again, be sure to edit the final squash-and-merge message to remove all but the final version of the message.  Especially be sure to remove *all* incremental commit message titles as well from the final squash-and-merge message, as the original commit title is automatically preserved by the GitHub UI.

Leave in place the pointer to the pull request, which Github automatically adds to the end of the commit message title, in parentheses, for its suggested final squash-and-merge title.

To update your forked private repository with the latest from the upstream main repository from the command line, first add the upstream as a remote:

```
% git remote add upstream https://github.com/DynamoRIO/dynamorio.git
```

And now to update:

```
% git fetch upstream
% git checkout master
% git rebase upstream/master
% git push
```

Be sure to only commit to separate branches, and not to master, in the clone of your private repository.

## Review Sizes

See [Commit Criteria](Commit-Criteria) for discussion of breaking large diffs into incremental pieces, and for size guidelines for new committers.  See also [additional discussion below](Code-Reviews#review-etiquette).

## Review Etiquette

With an open-source project like this where each contributor has a day job
with other priorities, code reviews should be expected to take a day or two, and longer if the change is lengthy.  However, if the
reviewer expects to not have time to complete the review within 2 days he
or she should notify the author up front to give a chance to switch to a
different reviewer.

If too many bugs or major issues were identified by a reviewer, a second
review by that same reviewer is required before committing.  We do not
require iterating to a fixed point (i.e., zero review comments) due to
diminishing returns in each iteration, but we do require iterating until the reviewer marks the diff as "LGTM" (or "Looks Good To Me") with perhaps a few minor comments or suggestions left.

Reviews should be kept to a moderate size for more focused responses and more isolated commits.  Large projects should be split into separate logical pieces for review.  Review diffs larger than about 1500 lines should be avoided.

For larger or complex changes, multiple code reviews should be obtained from
separate reviewers.  Suggestions from the previous review should be
addressed before requesting the next review.  Work-in-progress reviews are
recommended, both to keep other developers apprised of ongoing development
and to catch contentious issues or design errors early in development.
When reviewing a work-in-progress change, it is acceptable to have pieces
missing or not fully implemented: the goal is to evaluate the design and
the initial work.