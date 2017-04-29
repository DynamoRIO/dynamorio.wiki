This branch was developed during a Google Summer of Code project in 2014 to
address [i#1114](https://github.com/DynamoRIO/dynamorio/issues/1114). For a 
detailed description of the implementation, see our paper in 
[CGO 2015](http://dl.acm.org/citation.cfm?id=2738610). 

### Branch Content

The special handling of DGC appears in the 3 files with the largest change 
sets:

* [core/jitopt.c](https://github.com/DynamoRIO/dynamorio/blob/experimental-optimize-jit/core/jitopt.c) (experimental counterpart of [core/jit_opt.c](https://github.com/DynamoRIO/dynamorio/blob/master/core/jit_opt.c) on master)
  - manages double-mapped pages (needs to be tested on a recent kernel)
  - maintains bookkeeping of DGC fragments in a bucket/hashtable
  - selectively flushes fragments as requested by JIT writers
* [core/arch/x86/mangle.c](https://github.com/DynamoRIO/dynamorio/blob/experimental-optimize-jit/core/arch/x86/mangle.c)
  - instruments JIT writer instrs to selectively flush fragments as necessary
* [core/vmareas.c](https://github.com/DynamoRIO/dynamorio/blob/experimental-optimize-jit/core/vmareas.c):
  - integrates JIT code regions into the vmarea accounting structures
  - synchronizes double-mappings with any changes to corresponding vmarea

In core/jitopt.c, the bucket/hashtable was an experimental approach that we
found too difficult to maintain, particularly because the remove operation is
too complicated. The goal of this structure was to allow instrumentation in
the code cache to easily lookup overlapping fragments at any specific address.
We found this unnecessary, because it is sufficient to detect page-level 
overlap from the cache, and then check for exact fragment overlap after exiting 
to DR. So our plan is to keep the page hashtable, but replace the fragment 
hashtable with a red/black tree (which has already been committed to master in
[core/jit_opt.c](https://github.com/DynamoRIO/dynamorio/blob/master/core/jit_opt.c)).
References to the files `asmtable.[ch]` can be ignored, since all of that 
functionality is already replaced by the red/black tree on master. 

If the user configures the OS to use huge pages (or any size larger than 4k), 
the page-overlap approach will not perform well. In this case it will hopefully 
be possible to maintain the 4k units in the JIT optimization's accounting 
structures, even though physical pages are larger. This may become tricky where 
vmareas interface with the OS, and also in the double-mappings.

### Commit Workflow

The workflow for this branch is to progressively implement features as
individual commits on the 
[project-optimize-jit](https://github.com/DynamoRIO/dynamorio/tree/project-optimize-jit) 
branch. Code in the experimental file core/jitopt.c will be selectively migrated 
into its master-branch counterpart core/jit_opt.c, and the experimental file
core/jitopt.c will eventually be deleted.

### Code Quality

Please keep in mind that the student who wrote all of the code in this branch 
had less than 2 years of experience with the C language, and DynamoRIO is the
only C project he had ever worked on (all of his experience was in Java--not
even C++). While the code is functionally correct, it may exhibit some unusual
structure, and certain annotative elements like const may be used incorrectly.
There are also a few fragments of commented code, along with extensive "release
logging", most of which should probably not be committed to master in any form.
If the logging is useful, it should be converted to use the standard DR logging
mechanism, with a more formal provision for logging in release mode if necessary
(since the Octane benchmarks take multiple days to run in a debug build of DR).