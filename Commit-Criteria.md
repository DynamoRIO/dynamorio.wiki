# Requirements prior to checking in code changes

<!-- No auto-Table of Contents support! -->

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

    The test suite is **NOT THE SAME AS RUNNING "make test"**.  The pre-commit test suite builds multiple builds and enables more tests than "make test".  Running tests in just one build is not sufficient.

    See TestSuite for information on setting up and running the test suite via the `suite/runsuite.cmake` script.

    The automated buildbot test suites will catch errors on other plaforms, so be sure to look at any emails about build or test breakages  after your commit and consider reverting if a build is broken.

# Commit Messages

When you are ready to commit, be sure to include the Issue number in the
commit log message, and to resolve the Issue with a message indicating the
commit revision number.  If you use the exact string "Fixes #NNNNN"
(where NNNNN is replaced by an Issue number) with nothing else on that
line, the git push will
auto-update the Issue to say "Fixed".
You can also auto-close a Dr. Memory issue with "Fixes DynamoRIO/drmemory#NNN".
You can see other options in
the [GitHub documentation](https://help.github.com/articles/closing-issues-via-commit-messages/).

Use a summary with the issue number on the first line of the commit message to make it easy for those viewing commit messages to know what each commit is about.  For example:

```
i#1434: fix crash in get_base_named_obj_dir_name() for earliest injection.

The PEB fields used there are not yet initialized, so we construct the
string using what we've observed on different Windows versions.

Fixes [issue 1434](https://github.com/DynamoRIO/dynamorio/issues#issue/1434)
```

For multi-commit solutions to an Issue, using a "part N" type of label can make it easier to see that each one is incremental:

```
i#837 AVX2 ISA update, part 4: add VSIB support

Adds support for the new addressing mode, the Vector SIB or VSIB.  This
references multiple addresses based on indices in an xmm or ymm register.
```
