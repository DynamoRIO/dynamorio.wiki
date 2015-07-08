# Instructions on setting up and running the regression test suite

<!-- No auto-Table of Contents support! -->

# Regression Test Suite

The black box test suite for DynamoRIO resides in the suite/ directory.
The tests are applications that we execute under control of DynamoRIO to
ensure we're covering corner cases.

## Test Organization

The tests in suite/tests/ are divided into different directories according
to type of test:

 - client-interface/ = tests of the API
 - api/ = tests using the IR to test decoding and encoding, and a test of the start/stop interface
 - common/ = cross-platform basic test applications
 - linux/ = Linux-specific tests
 - pthreads/ = more Linux tests, using pthread
 - win32/ = Windows-specific tests
 - runall/ = Windows-specific tests using AppInit or follow-children injection

There are also tests that are less directly focused on the API of this
open-source project, but that are still useful as they contain some crazy
behavior that is good to test:

 - security-common/ = tests of security policies
 - security-linux/ = Linux-specific tests of security policies
 - security-win32/ = Windows-specific tests of security policies

## Building and Running Tests

CMake is used to build the tests.  They are not built by default.  To
enable them, turn on the BUILD_TESTS CMake variable.  For example:
```
  cmake -DBUILD_TESTS=ON ../dynamorio
```

CTest is used to run the tests with various runtime options.  Each test is
named to indicate the runtime options and the executable.  The options are
first, separate by commas, with a pipe delimiting the end of the options.
The executable has a dot instead of a slash.  Here are some examples:

```
  code_api|security-common.decode-bad-stack
  code_api,disable_traces|client.events
```

Note that CTest versions prior to 2.8 truncate the test names to 30
characters, so the second example above may show up as:

```
  code_api,disable_traces|client
```

From a build directory that was built with BUILD_TESTS you can run the set
of tests for that build with the `test` Makefile target.  You need to build
first with a plain `make` command as the `test` target does not check for
that.

```
  make -j6
  make test
```

You can also invoke `ctest` directly, which gives greater control over
which subsets of the tests are run.  Use `ctest -N` to see the list of
tests and which number is assigned to each.  Then you can use `ctest -I
x,y` to run all tests from number x to number y, and the -V parameter to
display the command line and the output of the test.  For example:

```
  ctest -V -I 49,49
```

You can also specify tests using inclusion and exclusion regular
expressions.  For example:

```
  ctest -R 'strace|signal'
```

will run all tests with the string "strace" or the string "signal" in their
names, while

```
  ctest -E security-common
```

will run all tests except those with security-common in their names.

If you are using CTest version 2.8 or later, you can run tests in
parallel by passing -jN to `ctest` on the command line:

```
  ctest -j5
```

As an alternative to using -V to display the test command line and output
during executing, CTest stores that information (even when not run with -V)
in the `Testing/Temporary/LastTest.log` file in the build directory.

## Test Output

Each test produces output to stderr and/or stdout that
is diffed against an expected output.  There are two ways we calculate the
expected output.  The first is from a literal file with an .expect
extension: e.g., suite/tests/common/segfault.expect.  The second is from a
.template file that is evaluated with respect to the current build and
runtime option parameters to produce an .expect file for literal diffing:
e.g., suite/tests/common/decode.template.  The C preprocessor is used to
convert the .template file to a literal string for matching.  Runtime
options are converted to compiler definitions and added to those set for
the build when running the preprocessor.

## Pre-Commit Test Suite

The suite/runsuite.cmake script is used to execute a series of builds and
test runs.  Running `make test` in a single build directory is not
sufficient to test all of the configurations that we support.
The test suite requires a development environment that is capable of
compiling for both 64-bit and 32-bit (see HowToBuild for instructions on
setting up Ubuntu appropriately).

We have two different suites: the short suite, which is required to be run
prior to committing code changes (see CommitCriteria), and the long suite,
which is meant to be run as a nightly test suite on different platforms
(see [Nightly Suite](Test-Suite#nightly-suite)).
The suite/tests/CMakeLists.txt file controls which runs are executed for
each build, while suite/runsuite.cmake lists the builds.  The long suite
can be executed by using the suite/runsuite_long.cmake wrapper script.

On Windows, runsuite.cmake assumes that the environment variables are
set up for building, just like when configuring a single build
directory.  The script will change from 32-bit to 64-bit and vice
versa when necessary; to do so, it assumes the typical Visual Studio
layout of `amd64` subdirectories.  The script currently only supports
the Unix Makefiles target and requires a version of `make.exe` and of
`cp.exe`.  We normally run it within a Cygwin shell.  Since this suite
is meant only for developer use we do not plan to support other
generators or tools unless a new developer requests them.

The runsuite.cmake script is meant to be executed from an empty directory.
It creates a subdirectory for each build in the suite.  Use `ctest -S` to
execute the script.  Here is an example:

```
  mkdir ../build_suite
  cd ../build_suite
  ctest -S ../dynamorio/suite/runsuite.cmake
```

We recommend using Ninja, in which case pass the use_ninja parameter:

```
  mkdir ../build_suite
  cd ../build_suite
  ctest -S ../dynamorio/suite/runsuite.cmake,use_ninja
```

You can pass -V to ctest to see the results as the test suite runs.  Note
that it is normal to have ctest output strings such as "No tests were
found!!!" as we have builds for which we run no tests (particularly in the
short suite).  It is also expected to have an error at the end of the
suite (if run with -V):

```
CMake Error: Some required settings in the configuration file were missing:
CTEST_SOURCE_DIRECTORY = E:/derek/opensource/withwiki/trunk/suite/..
CTEST_BINARY_DIRECTORY = (Null)
CTEST_COMMAND = c:/PROGRA~2/CMAKE2~1.6/bin/ctest.exe
```

This warning is an artifact of how CTest assumes we've set things up and
can be ignored.

At the end of the suite a file called results.txt will be created and
displayed.  It shows configure failures, build failures, and test failures.
It also looks for DynamoRIO crashes, asserts, and curiosities and displays
those.

For details on configure, build, or test failures, look in the Testing/Temporary/Last* log files inside the appropriate build subdirectory of the top-level suite directory.  For example:

```
  cd ~/dr/build_suite
  less build_debug-internal-32/Testing/Temporary/LastTest_20150708-1437.log 
```

Note that the build directories are quite large.  For a short suite on
Linux they occupy about 600MB altogether.

## Pre-Commit Test Suite Over Ssh

The runsuite_ssh.cmake script can be used to launch the pre-commit test
suite on a remote machine over ssh.  Remote Windows machines are supported
when using cygwin sshd on the remote machine.  Both rsync and ssh must be
installed on the local and remote machines, and RSA-key passwordless
authentication is recommended.

```
  cd /my/checkout && cmake -DHOST=dr-ubuntu -P suite/runsuite_ssh.cmake
```

For a remote Windows machine, cygpath must be on the path, and the
REMOTE_WINDOWS variable must be set to properly convert paths:

```
  cmake -DHOST=mylaptop -DUSER=derek -DREMOTE_WINDOWS=ON -P /my/checkout/suite/runsuite_ssh.cmake
```

The comments at the top of runsuite_ssh.cmake describe additional options.

## Known Test Failures

Unfortunately our test suite is not as clean as it could be.  We have a
number of known test failures on Windows and temporarily-disabled tests on
both platforms.  The causes include:

 - Non-deterministic test output
 - Tests that don't build (e.g., for ARCH=x64: see [issue 16](https://github.com/DynamoRIO/dynamorio/issues#issue/16))
 - Incorrect or incomplete test output templates
 - Bugs in the core that we have not had the time to fix

Here are the expected results for the short suite on 64-bit Linux that
supports running 32-bit applications (the output prior to the RESULTS line
can be ignored):

```
> ctest -S /work/opensource/withwiki/trunk/suite/runsuite.cmake

No tests were found!!!
No tests were found!!!
No tests were found!!!
No tests were found!!!
No tests were found!!!
No tests were found!!!
### ============================================

RESULTS

debug-external-32: build successful; no tests for this build
debug-external-64: build successful; no tests for this build
debug-internal-32: all 83 tests passed
debug-internal-64: all 82 tests passed
release-external-32: build successful; no tests for this build
release-external-64: build successful; no tests for this build
vmsafe-debug-internal-32: build successful; no tests for this build
vps-debug-internal-32: build successful; no tests for this build
```

And on 64-bit Windows XP:

```
> ctest -S ../withwiki/trunk/suite/runsuite.cmake
No tests were found!!!
No tests were found!!!
No tests were found!!!
No tests were found!!!
No tests were found!!!
No tests were found!!!
### ============================================

RESULTS

debug-external-32: build successful; no tests for this build
debug-external-64: build successful; no tests for this build
debug-internal-32: 90 tests passed, **** 2 tests failed: ****
        code_api|win32.reload 
        code_api|security-win32.hooker 
debug-internal-64: 67 tests passed, **** 3 tests failed: ****
        code_api|security-win32.apc-shellcode 
        code_api|security-common.TestAllocWE 
        code_api|security-common.TestMemProtChg 
release-external-32: build successful; no tests for this build
release-external-64: build successful; no tests for this build
vmsafe-debug-internal-32: build successful; no tests for this build
vps-debug-internal-32: build successful; no tests for this build
```


Test failures that are filed as Issues:

 - Issue 120: port runall test infrastructure to cmake.  This is needed to properly run all tests that use notepad or calc on Windows (these tests are currently disabled so they do not show up as failures):
    - client-interface/cbr2
    - client-interface/cbr
    - client-interface/custom_traces
    - client-interface/decode-bb
    - client-interface/nudge_test
    - client-interface/pc-check
    - all runall/ tests

 - Issue 16: tests not building or updated properly for X64.  Such tests include (these tests are currently disabled so they do not show up as failures):
    - security-linux/stacktest
    - security-common/selfmod-big
    - security-common/selfmod2
    - security-common/vbjmp-rac-test
    - win32/except
    - win32/getthreadcontext
    - win32/hooker-secur32
    - win32/hookerfirst
    - win32/nativeexec
    - win32/rsbtest
    - win32/setcxtsyscall
    - win32/setthreadcontext
    - win32/tls
    - security-win32/aslr-ind
    - security-win32/codemod-threads
    - security-win32/except-thread
    - security-win32/except-execution
    - security-win32/gbop-test
    - security-win32/hooker
    - security-win32/hooker-ntdll
    - security-win32/indexisting
    - security-win32/patterns
    - security-win32/ret-SEH
    - runall/initapc
 - Issue 16: tests not running updated properly on X64.  Such tests include:
    - win32/fpe

 - Issue 22: ASSERT in detach_test
 - Issue 105: linux CRASH suite/tests/common/decode 32-bit test_modrm16
 - Issue 110: threadexit test failure due to concurrent output: switch to direct system call output
 - Issue 124: ASSERT (TOT security-win32.codemod-threads) utils.c:1413 false (unknown hash function?)
 - Issue 125: re-enable tests: linux.vfork, linux.vfork-fib, win32.debugger, security-common.selfmod-big
 - Issue 126: remove non-determinism from client.events test
 - Issue 267: CURIOSITY win32.reload-race test: fragment_add_ibl_target unknown reason

Any effort put into cleaning up the test failures and moving toward zero
expected failures is greatly appreciated.

# Adding New Tests

In order to add any tests to the regression suite, first choose the sub
directory in which you are going to add your tests (see
[Test Organization](Test-Suite#test-organization)).  Pick a test from that
directory based on which you are going to model yours and study it well,
especially the .template file associated with that test case, because that
determines what the expected output will be for this particular test in
different runs of the regression suite where the options will be different.

Make sure that your test case has the statement `INIT();` in it; this is
necessary to catch unhandled exceptions on Windows. Lack of adding this
line can cause the regression suite to break. Also, use print() rather than
printf() because the former flushes the output (a problem on cygwin).
Include `tools.h` in your test.

Once the basic test has been set up and tested, following the process for
checking in code at CommitCriteria to add your test.

# Nightly Suite

The long test suite is run on several different platforms to serve as a
nightly or weekly regression test suite.  The results are submitted to a
CDash server.  Currently the CDash results are accessible only by DynamoRIO
developers.

To set up the nightly suite on a new machine, follow the instructions in
the suite/nightly.cmake file.