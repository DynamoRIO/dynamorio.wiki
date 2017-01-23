# Requirements prior to checking in code changes

<!-- No auto-Table of Contents support! -->

# No Merge Commits

Our [Workflow](Workflow) uses rebase, not merge.  We do not want any merge commits: we want a nice clean line of history.

# Staging Large Commits

We do not want enormous diffs that are impractical to review because an
entire polished feature was developed in isolation.  We're not using
branches, so for a large feature the procedure is to review and commit
incremental pieces but have everything off by default, either via runtime
option or ifdef or both, until stable.  Unfinished parts that are committed
should be clearly labeled as such.

# New Committers

For new committers, code review and commit sizes should be small: less than 100 lines for the first few commits.  We may reject reviews that are larger.

# Pre-Commit Requirements

Any code change to DynamoRIO must satisfy the following criteria before
being committed to the repository:

  - At least one DynamoRIO project member must have reviewed the changes and given a Looks Good to Me ("LGTM") comment.  See CodeReviews.

  - The pre-commit test suite must pass on at least one flavor of 64-bit Windows *and* one flavor of 64-bit Linux that supports running 32-bit applications.  The suite must be run with the **final** version of your code: i.e., **after** addressing review comments, updating, and merging.  If you make any further changes you must re-run the suite.

    Our [continuous integration system](Test-Suite) can be used to run one or more of these test suites: so if you do not have local access to a Windows development environment, use pull requests to run the test suite on AppVeyor for each commit.

    The test suite is **NOT THE SAME AS RUNNING "make test"**.  The pre-commit test suite builds multiple builds and enables more tests than "make test".  Running tests in just one build is not sufficient.

    See TestSuite for information on setting up and running the test suite via the `suite/runsuite.cmake` script.

    The automated buildbot test suites will catch errors on other plaforms, so be sure to look at any emails about build or test breakages  after your commit and consider reverting if a build is broken.

# Commit Messages

Commit messages should include an initial title line separated from the body of the message by a blank line.  The title line should be a concise summary and should start with the issue number followed by a colon which is followed by the description of the issue fix.  If the issue is fixed by more than one commit, the title should instead start with the issue number followed by a space and a short issue description, then a colon, and then a description of this particular fix.  In either case, the body of the message should elaborate on the contents of the commit using complete sentences.

An example of a single commit fixing an issue:

```
i#1434: fix crash in get_base_named_obj_dir_name() for earliest injection

The PEB fields used there are not yet initialized, so we construct the
string using what we've observed on different Windows versions.

Fixes #1434
```

And an example of a commit contributing to a larger issue:

```
i#1729 offline traces: fix thread entry order issue
    
Fixes a raw2trace problem where the first bb for a thread switch can be
incorrectly attributed to the prior thread.
```

For multi-commit solutions to an Issue, adding a "part N" type of label can make it easier to see that each one is incremental:

```
i#837 AVX2 ISA update, part 4: add VSIB support

Adds support for the new addressing mode, the Vector SIB or VSIB.  This
references multiple addresses based on indices in an xmm or ymm register.
```

For a commit that fixes an Issue, be sure to resolve the Issue with a message indicating the
commit revision number.  If you use the exact string "Fixes #NNNNN"
(where NNNNN is replaced by an Issue number) with nothing else on that
line in the commit message, the git push will
auto-update the Issue to say "Fixed", avoiding any need to manually close the issue.
You can also auto-close a Dr. Memory issue with "Fixes DynamoRIO/drmemory#NNN".
You can see other options in
the [GitHub documentation](https://help.github.com/articles/closing-issues-via-commit-messages/).
