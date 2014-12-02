# Code review policies

<!-- No auto-Table of Contents support! -->

# Code Reviews

A code review is required for any change to the trunk of the svn repository
or a branch that is not private to a single developer.  This is regardless
of how seemingly trivial the change is!  ***All changes must be reviewed!***

Reviews are performed prior to committing the proposed changes.

Today we exclusively use web-based reviews using Rietveld
at codereview.appspot.com.

## Review Sizes

See CommitCriteria for discussion of breaking large diffs into incremental pieces, and for size guidelines for new committers.  See also [additional discussion below](CodeReviews#Review_Etiquette).

## Preferred Review Mechanism using Rietveld

The preferred review mechanism is Rietveld.  Make sure you have added any new files locally to version control prior to generating a diff using one of the methods below, as both of them use your version control system to create the diff for review.

Also make sure you have built and tested your change using the [pre-commit test suite](TestSuite#Pre-Commit_Test_Suite).

### Code reviews using upload.py directly

First, obtain  [upload.py](http://codereview.appspot.com/static/upload.py).  We now have a copy of this in the make/ subdirectory of the source repository.

Then execute upload.py to create an issue.  Initially you will want to manually finalize the issue by examining and editing the code review page created by upload.py.   Once the issue description and patchset contents are how you want them to appear, publish the review ("Publish+Mail Comments") in order to send email asking for a review.

Be sure to CC the dynamorio-devs googlegroups mailing list on every review.  If you are not already a member of that group you may want to request membership.

You can fully automate publishing of reviews through arguments to upload.py.  Here is a sample bash function for automating code reviews (replace the path and the "*at*" appropriately):

```
# sample usage: drreview john.doe@gmail.com "i#314159: drsyms on PDP-11"
# arg 1: reviewer email
# arg 2: title of review (usually prefixed by issue tracker #)
# arg 3 (optional): passed straight to "git diff" for a custom diff
# arg 4 (optional): additional args to upload.py (e.g., "-i nnnnn" to update an existing review #nnnnn)
function drreview {
    echo "Reviewer: $1" > /tmp/diffnotes
    echo $2 >> /tmp/diffnotes
    git log ${3:-origin/master..} | sed '/^commit/d;/^Author/d;/^Date/d;s/^    //;' >> /tmp/diffnotes
    /my/dr/checkout/make/upload.py -y -r $1 $4 -t "$2" -F /tmp/diffnotes --send_mail --cc=dynamorio-devs_at_googlegroups.com ${3:-origin/master..}
}
```

On Rietveld, iterate until you receive a "LGTM" ("Looks Good To Me") comment.  You can re-run upload.py with the -i nnn argment to add a new patchset to an existing review (for the above function, pass that as the 4th argument).

### Code reviews using `git cl`

If you are using `git-svn`, you can use the `git cl` tool, which provides several benefits:

 1. It keeps track of the code review issue number, making it easier to add a new patch to an existing review.
 1. It automatically adds a link to the code review in the final subversion commit message.

First, obtain `git-cl`:

```
cd <somedir>
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
```

Now add `<somedir>/depot_tools` to your path so that `git-cl` is on the path.

Next, perform a one-time configuration inside your git checkout (replacing "*at*" with "@") by running `git cl config`.  Just press enter for all but the CC list and the ViewVC URL, as follows:

```
% git cl config
Rietveld server (host[:port]) [https://codereview.appspot.com]:
CC list:dynamorio-devs_at_googlegroups.com
Private flag (rietveld only):
Tree status URL:
ViewVC URL:http://code.google.com/p/dynamorio/source/detail?r=
Bug Prefix:
```

Now you can create a new code review by running `git cl upload` in the git branch where your code change is locally committed.  The `git-cl` tool supports only one changelist for review per branch, so use a separate branch for each code change you'd like reviewed.

The `git cl upload` command will prompt you for the code review description.  In addition to adding a summary of the code changes, use the "BUG=" and "R=" fields to specify the issue tracker number and the reviewer.  For example:

```
Remove redirection for FlsAlloc when it's not present natively.

BUG=1385
R=reviewer@email.address
```

Now navigate to the review page and publish it ("Publish+Mail Comments") in order to send email asking for a review.  You can alternatively run `git cl upload --send-mail` to publish the review automatically.

To add a new patchset to the review, simply commit it locally and run `git cl upload` again.  Publish the new patchset with a comment like "PTAL" ("Please Take A Look") to notify the reviewer that a new patchset is available for review.

Once you've iterated until a "LGTM" is received from the reviewer, commit using `git cl dcommit` (instead of `git svn dcommit`) in order to attach the review URL and to clear the changelist state from the git branch.

## Deprecated Review Mechanism using make/codereview.cmake

An older review workflow that we used to use involved an edited-diff scheme where diffs are committed to the svn repository to the /reviews/ top-level directory and reviewer comments are committed as edits on top of the base diff.  While this had advantages over the web-based system, we no longer use this workflow.

### Requesting a Review

The make/codereview.cmake script should be used to request a code review.
It creates the diff and sends it to both Rietveld and to the /reviews/
directory.  We originally had the svn commit auto-open a DR Issue to cover
the review, but now we use the Rietveld issue and emails for that purpose.

The top-level reviews/ directory is organized as follows:

```
  /reviews/`<`author`>`/`<`year`>`/i`<`issue#`>`-brief-description.diff
```

The year is present to avoid having thousands of files in one directory.

Normally every diff should be addressing an Issue.  If not you should
probably file the Issue to describe what you're fixing.  Very small changes
may not require Issues.

Here's an example of a name:

```
  /reviews/derek.bruening/2009/i4-make-review.diff
```

Be sure to a summary of your changes along with any detailed design notes
that the reviewer will need that are not present in the corresponding
Issue.  Place your notes for the reviewer in any text file (the default is
"diff.notes"; the NOTES CMake variable can specify any other file)
delimited by "toreview:" and ":endreview" (or the end of the file).  These
notes will be placed at the top of the diff file and will also populate the
Description for the review in Rietveld.

Use the LABEL CMake variable to specify the name of the change, the
REVIEWER variable to specify the target reviewer (using his or her Google
Code username), and the AUTHOR variable to specify your username.  Here's an
example:

```
  cmake -DAUTHOR=derek.bruening -DREVIEWER=qin.zhao -DLABEL=i64-cmake-review -P make/codereview.cmake
```

You'll need to either check out /reviews/ at ../reviews from your trunk/
checkout with the proposed changes, or point at your /reviews/ checkout
with the REVIEWS CMake variable.

The make/codereview.cmake script is not able to query for passwords.  If
you have not run upload.py before, or have asked not to cache cookies, you
will need to run it manually.  The command line will be displayed by
make/codereview.cmake.  If you do not have svn authentication cached, the
svn command at the end of make/codereview.cmake will hang.

By default, codereview.cmake does a dry run and does not commit nor send to
Rietveld.  This allows you to examine the diff file and view any coding
style violations that the script found prior to sending out the official
review request.  Set the COMMIT CMake variable to ON to commit the review,
which will commit the diff file to svn, post the diff and description to
Rietveld, and send email to the reviewer (cc-ing the devs list as well).
Set the REVERT CMake variable to abort and remove the added diff file.  See
further comments at the top of the codereview.cmake script itself.

If a diff would be easier to read with -b (ignore whitespace), prepare a
normal diff as well as a separate, clearly marked -b diff that you commit
manually (e.g., /reviews/derek.bruening/2009/i4-make-review.-b.diff) and
reference in your diff.notes file.

### Using Git-Svn

The codereview.cmake script supports use of git-svn via the DIFFARGS
variable for specifying which args to pass to git to create the diff.  Here
are some examples:

```
  cmake -DAUTHOR=derek.bruening -DREVIEWER=qin.zhao -DLABEL=git-review -DCOMMIT=ON -DNOTES=/work/notes/mynotes -DREVIEWS=/work/opensource/reviews -DDIFFARGS=master.. -P make/codereview.cmake
```

For multi-word arguments, be sure to separate with \; and do not quote with
spaces:

```
  cmake -DAUTHOR=derek.bruening -DREVIEWER=qin.zhao -DLABEL=cpuid-updates -DCOMMIT=OFF -DNOTES=/work/notes/decoding -DREVIEWS=/work/opensource/reviews -DDIFFARGS=8373a5e95043d4096bf32047d6886ac6fd0678cb\;5a9b096e296a5e3066d7429c313e6094749c6595 -P make/codereview.cmake
```

### Performing a Review

When you have a review assigned to you, you should update your /reviews/
checkout and open up the appropriate .diff file.  Alternatively, use
Rietveld.  Or you can use a combination of the two, so long as you and the
reviewer agree, though it's best to have all the review comments in one
place.

To use the /reviews/ method, add comments directly to the .diff file,
prefixing each line with your name or username.  E.g.:

```
  + void foo()
  qin: you forgot (void)
  qin: and in fact this function is never used outside this module:
  qin: why not make it static?
```

Put overall comments at the top of the file, again prefixed by your name.

If you are unfamiliar with the code being changed you will probably need to
look at the full source file and related files.  Emacs diff-mode can make
it easy to open up the files being modified from the diff itself; or, use
Rietveld.  You can also perform a local patch of the diff and then use
emacs ediff-buffers for a more visually pleasing view of the diff.

Our convention is to indicate in the first comment in the .diff (and in the
commit log for the .diff comments) whether the change is ok to be committed
after implementing the suggested changes, or whether another round of
reviews should occur.  Usually a comment like "Looks good" is used.

### Responding to Review Comments

Edit the .diff file directly to answer questions and clarify issues, using
your name as a prefix.  E.g.:

```
  +     ASSERT(found);
  derek: shouldn't this just be a CURIOSITY?
  qin: no, if this happens then our assumptions are all wrong
```

For general or high-level discussions, comments in the Issue covering the
review can be used rather than prefixed lines at the top of the .diff
file.

### Subsequent Review Iterations

A second round of a review can be sent out by repeating the
make/codereview.cmake invocation, which will edit the same diff file and
will upload a new changeset to Rietveld.  The first round's diff will be
overwritten but can be easily retrieved from the svn repository.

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

For significant changes we can use branches for development, and can commit
in incremental pieces, but most development is expected to occur on trunk/.


## Why Not Post-Commit Reviews?

Update: the information below is not as relevant now that we use the online Rietveld tool.

Google Code directly supports a post-commit review policy (see
http://code.google.com/p/support/wiki/CodeReviews):

  - The source code browsing tool supports adding comments to any line of code, or to any line of a side-by-side diff.

  - Commit logs can use a special syntax to automatically create a new Issue of type Type-Review and assign it to a reviewer.

    Such an Issue can also be created manually via the link on the Source
    tab, with an attachment (such as a diff) manually added.

So the expected usage is to develop on a branch, commit, and have
post-commit reviews prior to merging into trunk.

However, I don't like some aspects of this system:

  - Where are the per-line and overall review comments stored: how can I search them?  Seems like they're hidden and only accessible via the source browser.

  - I want to use emacs to view diffs and edit my review comments!  The side-by-side diff tool is pretty, but I want my emacs completion and searching.

  - Using a branch may be overkill for small changes, and I'd rather not have commits made to trunk just to set up for a review.

Our scheme described above has the following advantages:

  - Because diffs and review comments are committed to the svn repository, we have the comments locally and can grep them or do whatever, as opposed to only being able to see them when online and using the source browser.

  - We can use the editor of our choice to view the code and write the comments.

  - We can still use branches for development, and can commit in incremental pieces.  This approach separates reviews from branching and makes both more flexible.
