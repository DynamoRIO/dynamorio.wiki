# Instructions for releasing a new version of DynamoRIO

# Versioning

We use a 3-field version number, major.minor.patchlevel.  The major is incremented on an interface change that breaks backward compatibility, or on a significant interface addition.  The minor is incremented on an interface addition (i.e., new features) that does not break compatibility, although for minor compatibility breaks in extension libraries we may increment only the minor version.  The patchlevel is 0 for an official release or the subversion revision number for a developer build.  If we put out a bugfix release, the patchlevel will be a small integer smaller than any revision number.

After releasing an official release, we leave the major.minor unchanged.  Even if we add new features during development before the next release, we leave the major.minor the same.  However, if we break backward compatibility during development, we expect to increment the major number on the next release and we immediately change the minor number to 90.  A subsequent break before the next release would increment that to 91, and so forth.  This allows users to perform dependence checking on the existing major.minor and not have interfaces change.

Users must perform dependence checks only versus either an official release or the very latest development version.  This allows us to release a bugfix version X.Y.1 and not have users who depend on that bugfix be confused by a development version X.Y.NNNN that does not have the fix yet has a higher version number.

When incrementing the major and minor versions, changes may need to be made to the version checks in make/DynamoRIOConfigVersion.cmake.in, the OLDEST_COMPATIBLE_VERSION variable in the top-level CMakeLists.txt, and the soversion loop in core/CMakeLists.txt.

# Building Candidate Packages

Be sure to use doxygen >= 1.8.1 for high-quality documentation.  On Windows, use a non-Cygwin build (I use ftp://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.1.1.windows.bin.zip, with doxygen.exe placed in /usr/local/bin: see [issue 815](https://code.google.com/p/dynamorio/issues/detail?id=815)).

Build using package.cmake:

```
ctest -V -S ../withwiki/trunk/make/package.cmake,build=1\;version=4.0.0
ctest -V -S e:/derek/dr/withwiki/trunk/make/package.cmake,build=1\;version=4.0.0
```

Be sure to build the Windows package with Visual Studio 2008 so that the tools run on Windows 2000 (see [issue 1029](https://github.com/DynamoRIO/dynamorio/issues#issue/1029)).  If 2008 is not the latest installed on your machine, use:

```
compilerVS2008_32
ctest -V -S e:/derek/dr/withwiki/trunk/make/package.cmake,build=1\;version=4.0.0\;generator=Visual\ Studio\ 9\ 2008
```

# Sanity Checks

Perform at least the "README test" on all platforms: paste the commands from the README into your shell and make sure they behave as expected.

Since samples aren't in suite I often test them (with release and debug), along with our built-in tools:
```
for i in samples/bin64/**.so; do echo -e "\n===============\n$i"; bin64/drrun -c $i -- ls; bin64/drrun -debug -c $i -- ls; done 2>&1 | tee /tmp/OUT ; ls -lt samples/bin64/**.log
for i in samples/bin32/**.so; do echo -e "\n===============\n$i"; bin32/drrun -c $i -- /work/dr/test/hello; bin32/drrun -debug -c $i -- /work/dr/test/hello; done 2>&1 | tee /tmp/OUT ; ls -lt samples/bin32/**.log
grep -i error /tmp/OUT
bin32/drrun -t drcov -- /work/dr/test/hello
bin64/drrun -t drcov -- /work/dr/test/hello64
head drcov*.log
tools/bin32/drcov2lcov --dir . --output drcov.out
rm drcov*.log
bin32/drrun -t drltrace -- /work/dr/test/hello
bin64/drrun -t drltrace -- /work/dr/test/hello64
```

For testing 32-bit on a 64-bit kernel I usually have a 32-bit hello, world app sitting around.

For Windows:

```
for i in samples/bin64/**.dll; do echo -e "\n===============\n$i"; bin64/drrun -c $i -- d:/derek/dr/test/hello64.exe; bin64/drrun -debug -c $i -- d:/derek/dr/test/hello64.exe; done 2>&1 | tee /tmp/OUT; ls -lt samples/bin64/**.log
for i in samples/bin32/**.dll; do echo -e "\n===============\n$i"; bin32/drrun -c $i -- d:/derek/dr/test/hello.exe; bin32/drrun -debug -c $i -- d:/derek/dr/test/hello.exe; done 2>&1 | tee /tmp/OUT ; ls -lt samples/bin32/**.log
bin64/drconfig.exe -ops "-stderr_mask 15" -client samples/bin64/bbcount.dll "" 0 -reg calc.exe
bin64/drinject.exe -- calc
bin64/drconfig.exe -unreg calc.exe
bin32/drconfig.exe -ops "-stderr_mask 15" -client samples/bin32/bbcount.dll "" 0 -reg calc.exe
bin32/drinject.exe -- calc
bin32/drconfig.exe -unreg calc.exe
bin32/drrun.exe -t drcov -- d:/derek/dr/test/hello.exe
bin64/drrun.exe -t drcov -- d:/derek/dr/test/hello64.exe
head drcov*.log
tools/bin32/drcov2lcov.exe --dir . --output drcov.out
rm drcov*.log
bin32/drrun.exe -t drltrace -- d:/derek/dr/test/hello.exe
bin64/drrun.exe -t drltrace -- d:/derek/dr/test/hello64.exe
```

On Windows, test the statistics GUI with a moderately large app, like calc,
running with the stats client.

```
bin64/drrun.exe -stderr_mask 15 -c samples/bin64/stats.dll -- calc &
bin64/DRstats.exe
bin32/drrun.exe -stderr_mask 15 -c samples/bin32/stats.dll -- calc &
bin32/DRstats.exe
```

On Windows, test AppInit injection as administrator:

```
bin32/drconfig.exe -reg calc.exe -syswide_on -c samples/bin32/bbsize.dll
cmd /c start calc
bin32/drconfig.exe -debug -reg calc.exe -syswide_on -c samples/bin32/bbsize.dll
cmd /c start calc
bin32/drconfig.exe -unreg calc.exe
bin32/drconfig.exe -syswide_off
bin64/drconfig.exe -reg calc.exe -syswide_on -c samples/bin64/bbsize.dll
<start calc from start menu>
bin64/drconfig.exe -debug -reg calc.exe -syswide_on -c samples/bin64/bbsize.dll
<start calc from start menu>
bin64/drconfig.exe -unreg calc.exe
bin64/drconfig.exe -syswide_off
```

Also it's good to sanity-check on all platforms: 2K (I ignore NT these days), XP32, 2003, XP64, Vista32, Vista64, Win732, Win764, for Windows.  For Linux, check at least one Ubuntu and one Fedora platform, ideally both 32-bit kernel and 64-bit kernel.

Verify there are no weird libc symbol imports on Linux: I often build w/ an old gcc and compare imports.  I used to have access to some old linux distros with old glibc for sanity checks.

# Upload Packages

I use googlecode_upload.py rather than manually through a browser.

Examples:
```
googlecode_upload.py -s "API for building Windows tools" -p dynamorio -u <your-username> -l Featured,Type-Archive,OpSys-Windows DynamoRIO-Windows-2.2.0-1.zip
googlecode_upload.py -s "API for building Linux tools" -p dynamorio -u <your-username> -l Featured,Type-Archive,OpSys-Linux DynamoRIO-Linux-2.2.0-2.tar.gz
```

Then I mark the prior releases as no longer "Featured".

Update the subversion tag:

```
svn copy -r 2209 https://dynamorio.googlecode.com/svn/trunk https://dynamorio.googlecode.com/svn/tags/release_4_1_0 -m "release of API version 4.1.0"
```

# Update Documentation

Update the online docs, though only I have access to dynamorio.org
currently.
