# Background

Restartable Sequences (aka RSEQ) are a low-level synchronization primitive for doing per-CPU work in user-space on Linux-based systems. The primitive introduces a way for a thread to detect whether it was interrupted (preempted, migrated to another CPU, etc) in the middle of executing some sequence of code with low overhead; combined with access to CPU-local data, this enables algorithms which scale well for many threads on many CPUs. The RSEQ API revolves around user-space indicating that some block of code (based on instruction address) should be treated specially during interruptions.

Internally used inside Google for a few years [0] as well as EfficiOS [1], the concept was [accepted by upstream Linux](https://github.com/torvalds/linux/commit/d82991a8688ad128b46db1b42d5d84396487a508) in June 2018. This document covers the difficulties of correctly handling Restartable Sequences in DynamoRIO as well as inside an arbitrary DR client.

[0] Presentation from 2013 of Google's RSEQ: https://blog.linuxplumbersconf.org/2013/ocw/system/presentations/1695/original/LPC%20-%20PerCpu%20Atomics.pdf

[1] Presentation from 2016 of EfficiOS's RSEQ: https://blog.linuxplumbersconf.org/2016/ocw/system/presentations/3873/original/presentation-rseq-lpc2016.pdf

## Why must DynamoRIO handle Restartable Sequences specially?

During execution, DynamoRIO rewrites the target application block by basic block, copying these fragments into a new memory space along with any instrumentation that clients add. Since the kernel identifies restartable sequences based on their instruction address, the direct application of the standard execution model of DR would incorrect due to this changing of actual instruction address. In addition, the preemption detection is implemented by the kernel redirecting execution to some arbitrary application address, according to configuration from the application. Similar to signal handling, DR must handle this transparently in order to retain control of the application and execute it correctly.

Since Restartable Sequences are registered using a (relatively new) syscall, we could simply blacklist the syscall and claim that the kernel does not support the feature since most libraries will be written to be backwards-compatible for slightly older kernels. Barring that, DynamoRIO will have to support Restartable Sequences explicitly.

## RSEQ API/ABI

The [documentation in the kernel](https://github.com/torvalds/linux/blob/master/kernel/rseq.c) does a good job explaining the feature. Here are some excerpts for quick reference in this document.

A summary of API structures, adapted from the source. See [source](https://github.com/torvalds/linux/blob/d82991a8688ad128b46db1b42d5d84396487a508/include/uapi/linux/rseq.h) for full documentation.

    struct rseq_cs {
       __u32 version;
       enum rseq_cs_flags flags;
       void *start_ip;
       /* Offset from start_ip. */
       intptr_t post_commit_offset;
       void *abort_ip;
    }

    struct rseq {
       __u32 cpu_id_start;
       __u32 cpu_id;
       struct rseq_cs *rseq_cs;
       /* Flags to disable aborts in specific cases */
       __u32 flags;
    }

[A description of the perceived usecase for an rseq code section](https://github.com/torvalds/linux/blob/d82991a8688ad128b46db1b42d5d84396487a508/kernel/rseq.c#L36-L48):

                      init(rseq_cs)
                      cpu = TLS->rseq::cpu_id_start
    [1]               TLS->rseq::rseq_cs = rseq_cs
    [start_ip]        ----------------------------
    [2]               if (cpu != TLS->rseq::cpu_id)
                              goto abort_ip;
    [3]               <last_instruction_in_cs>
    [post_commit_ip]  ----------------------------
 
    The address of jump target abort_ip must be outside the critical
    region, i.e.:
 
      [abort_ip] < [start_ip]  || [abort_ip] >= [post_commit_ip]

* The `last_instruction_in_cs` is a single instruction which is the “committing store”. After this instruction is executed, the restartable sequence is considered complete and will not be sent to the abort handler on interruption.

* In addition to aborting manually if the application actively detects that the CPU has changed as listed above on line [2], the kernel guarantees that a thread’s execution will be redirected to the `abort_ip` if the thread is interrupted while it is between the `start_ip` and `post_commit_ip` (subject to values in `rseq.flags`).

# Challenges for Handling RSEQ in DR

There are two main challenges in handling Restartable Sequences in DynamoRIO: identifying the sequences (so that they can be handled specially) and actually running the sequences with the correct semantics.

## Identifying Restartable Sequences

For the upstream API, to initialize the use of restartable sequences on a specific thread, that thread allocates thread-local memory to contain its `struct rseq` and calls a specialized `rseq` syscall to register the TLS memory; each thread does this initialization at most once. Upon entry to some restartable sequence a thread simply updates its `TLS->rseq::rseq_cs` to point to metadata about the sequence; there is no action the application must take to exit the sequence since the kernel can tell whether the thread left the region by comparing the thread's PC to the `start_ip` and `post_commit_ip` fields.

Unfortunately, this sort of passive API poses a problem for identifying restartable sequences in an arbitrary application: a sufficiently optimized application may store the address of that field in a register and use it indirectly in subsequent basic blocks. Tracking this correctly in general requires something along the lines of instrumenting memory stores, directly or via something like page protection.

Further, the `rseq_cs` field points to some `struct rseq_cs` which is itself not necessarily constant. One toolchain may implement restartable sequence support by reusing a single `struct rseq_cs`, whereas another might generate a static list of all rseq regions at compile time and implement rseq entry as storing an immediate from some hard-coded offset from a segment register. A JIT-compiling system may generate these sequences dynamically.

Officially there is a [user-space convention](https://github.com/compudj/librseq/issues/1) to include an `__rseq_table` section in the binary. it contains static information about the restartable sequences in that binary. It is intended to be useful for debuggers to correctly and efficiently run programs which support rseq. This will be helpful for utilizing DynamoRIO on conforming applications, but it is not useful for an "adversarial" program which is written to sidestep dynamic instrumentation, debugging, etc.

### Current Status

The version of Restartable Sequences [that DynamoRIO currently supports](https://github.com/DynamoRIO/dynamorio/blob/5d8bfafcf29133b48d3f53d45e110b6a49761496/core/unix/os.c#L10604) relies on a slightly different RSEQ API, wherein a single region which contains all restartable sequences is registered once per process invocation. This allows us to proactively identify functions and handle them specially, even though this somewhat goes against DR’s philosophy of dynamic/incremental block detection.

Future work will go into supporting the upstream API, starting with consuming the __rseq_table and trusting it to point to the locations of all restartable sequences in the application. There are other alternatives for correctly executing applications which do not conform to the appropriate user-space conventions (see Rejected Alternatives below), but none are currently being pursued due to complexity or expected performance issues. The simplest option for these pathological cases for now will be to just return ENOSYS from the rseq registration syscall when under DR.

## Running Restartable Sequences under DynamoRIO

The semantics of a restartable sequence is that it is a piece of code that is run atomically with respect to anything else running on that CPU, with the assumption that it may be aborted at any arbitrary time; otherwise it is a collection of arbitrary basic blocks that happen to be adjacent the text layout. Since DynamoRIO needs to write its modified version of each application basic block to some other piece of memory, we would need to come up with our own emulation of a restartable sequence or somehow delegate to the kernel.

Emulating restartable sequences - that is, modifying the application code to execute with the same guarantees as a restartable sequence - has been attempted in the past and abandoned as too tricky or too slow to do correctly in the execution model of DynamoRIO (see Rejected Alternatives).

Delegating to the kernel to execute the sequence correctly has worked in the past, but not without its own assumptions; see the next section.

### Running Restartable Sequences under DR Clients

Writing instrumentation which is restartable (from any arbitrary address) is a challenge in general. A solution which has worked well in practice (that is, with some assumptions) is to “run rseq twice”, that is:

1. Run the restartable sequence once with client instrumentation, but remove any app instructions which write to memory
   1. We assume that these writes are not read later in the sequence
1. After instrumenting the final committing store (but not executing the store), CALL the actual application abort_ip directly from the code cache
   1. This runs the actual application code natively rather than under DR (i.e. not run from the code cache), and runs with the application stack.
   1. We assume that the restartable sequence is implemented as a non-inlined function call, and that the abort handler simply retries the restartable sequence from the beginning.
   1. We assume that the sequence is “well-behaved”, in that it doesn’t do anything that affects DR’s control such as creating threads or changing code page permissions, and that it eventually returns back into the code cache.
1. After the CALL to the abort_ip returns, we simply allow the block to return to the caller from the code-cache via normal mechanisms.

### Current Status

This "run rseq twice" implementation is not yet available in core DynamoRIO, but we hope to support rseq in core DR in the coming months.

# Future Work

There are numerous assumptions about our current “run rseq twice” solution, the largest being that we can statically identify all restartable sequences through some means. In the version of RSEQ committed to upstream Linux, there is no guaranteed way to statically detect these regions. There is some intention to include a static list of `rseq_cs` structures for debuggers and programs like DynamoRIO to use, but there is no such requirement that the table exist from the perspective of the kernel, so DynamoRIO may not be able to depend on its existence in general. In addition, there is no guarantee that the store to `rseq_cs` is done via some recognizable pattern, making it harder or more expensive to detect in an arbitrary nonstandard program. 

We have [i#2350](https://github.com/DynamoRIO/dynamorio/issues/2350) filed to track an implementation for the upstream API.

# Rejected Alternatives

Without going into too much detail, here’s a list of ideas that have been discussed and not considered the best solution for one reason or another.

## Detect rseq regions by write-protecting each thread’s `TLS->rseq` struct

Might work, but would probably be too slow given that the struct is also updated by the kernel on every context switch. Plus, restartable sequences are supposed to be cheap and quick and we don’t want to add even more overhead. We could probably do this in debug mode to catch bugs.

## Emulate Restartable Sequences using CPU Affinity

Not investigated much: probably much too slow to set/unset affinities all the time.

## Emulate Restartable Sequences using a Per-Sequence Mutex

Long story short: we tried it, but ran into myriad edge cases which made our various implementations unstable in the face of a large number of threads and unix signals.

## Have DR Generate Restartable Sequence Fragments

Upon detection of a restartable sequence, DynamoRIO could conceivably write its generated fragments to a new location and arrange for all relevant basic blocks to be part of the same restartable sequence. If we change the model of basic block discovery to be a little more proactive this might be a viable solution, but it would require us to make DR core and extension instrumentation arbitrarily abortable; then, all clients would need to emit abortable instrumentation in those cases (or explicitly do nothing). This would be a fairly large and difficult endeavor.

# Citations

Parts of this page (such as some background and some implementation details) are based on other documents and research by Derek Bruening. xref [i#2350](https://github.com/DynamoRIO/dynamorio/issues/2350).

The discussion of challenges and proposed solutions are based on work and discussions with Derek Bruening, Hendrik Greving, and Kevin Chowski.

Other citations are included inline.