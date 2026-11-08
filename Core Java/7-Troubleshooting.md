# Java Production Troubleshooting — Windows Practical Reference

**Baseline:** Java 21 / JDK 21 terminology and tools. Examples use a Windows workstation or a Windows client/server environment.

This guide consolidates the complete production-troubleshooting path into prerequisite order. Repeated concepts are merged; Linux-only commands are intentionally excluded. All commands and examples below are Windows-specific.

### Original 30 topics → consolidated location

| Original topic(s) | Consolidated section(s) |
|---|---|
| 1 | 2–3 |
| 2 | 3–5 |
| 3–7 | 6–7 |
| 4 | 7 |
| 5 | 8–9 |
| 6 | 11 |
| 7 | 13 |
| 8 | 14 |
| 9 | 20 |
| 10 | 23 |
| 11 | 7–8 |
| 12 | 8, 11–12 |
| 13 | 4, 12 |
| 14–15 | 9–10 |
| 16 | 10 |
| 17 | 15 |
| 18 | 16 |
| 19 | 22 |
| 20 | 17 |
| 21 | 18 |
| 22 | 19 |
| 23 | 14 |
| 24 | 26.1 |
| 25 | 26.2 |
| 26 | 21 |
| 27 | 25 |
| 28 | 24 |
| 29 | 29 |
| 30 | 26 |

---

## 0. What this guide covers

Use this guide when a Java application is:

- slow
- using high CPU
- using too much memory
- doing excessive GC
- throwing `OutOfMemoryError`
- creating too many threads
- blocked/frozen
- suffering lock contention/deadlock
- exhausting JDBC/HikariCP connections
- slow because of DB or external APIs
- difficult to diagnose on a client/production server

Core diagnostic model:

```text
Symptom
  ↓
Measure
  ↓
Narrow the scope
  ↓
Collect evidence
  ↓
Find the responsible component
  ↓
Find the deeper cause
  ↓
Fix
  ↓
Verify
  ↓
Document RCA
```

---

# 1. Prerequisites and Windows toolset

## 1.1 Required basics

Know these before using the guide:

- Java process and PID
- Java heap and GC basics
- threads and `synchronized`
- JDBC connection pool basics
- HTTP/API basics
- basic Windows Task Manager and PowerShell

## 1.2 Install/use a JDK, not just a runtime

The diagnostic commands come with the JDK.

Check Java:

```cmd
java -version
javac -version
where java
where jcmd
```

If `jcmd`/`jstat` is missing, check that your JDK `bin` directory is on `PATH` or run the tool from the JDK `bin` directory.

Useful discovery command:

```cmd
jcmd -h
```

Useful command to see what a JVM supports:

```cmd
jcmd <PID> help
```

`jcmd` sends diagnostic commands to a running JVM inside the specific process with `<PID>` and, for the normal local workflow, should be run on the same machine with suitable permissions/identity. Oracle recommends `jcmd` over older equivalent commands for several diagnostics. [Oracle `jcmd` documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)

You may still encounter `jstack` and `jmap` in older runbooks. For current Java 21 troubleshooting, prefer the equivalent `jcmd` commands where available.

## 1.3 Main Windows tools

| Tool | Main use |
|---|---|
| Task Manager | Quick process CPU/memory/thread view |
| PowerShell | Process, service, log and file inspection |
| `jcmd` | JVM diagnostics |
| `jstat` | JVM/GC counters and trends |
| VisualVM | Live visual JVM monitoring |
| JFR + JDK Mission Control | Time-based performance diagnostics |
| Eclipse MAT | Heap-dump/object-retention analysis |
| Process Explorer | Detailed Windows process/thread inspection |
| PerfMon (`perfmon`) | Windows performance counters |

---

# 1.5. 5-minute production triage card

When the only report is **“Java is slow”**, do this first:

```text
1. Identify PID and affected operation
2. Check server + Java CPU/memory
3. Check heap/GC trend
4. Capture 2–3 thread dumps if slow/stuck
5. Check executor/Hikari/external dependency metrics
6. Use JFR for intermittent issues
7. Use heap dump only when memory evidence justifies it
```

Do not restart before collecting useful evidence unless operational recovery requires it.

# 2. Production troubleshooting method

## 2.1 Symptom ≠ root cause

Example:

```text
Symptom: API takes 8 seconds

Possible causes:
CPU / GC / lock / DB / connection pool / HTTP / I/O
```

Never jump from symptom directly to a fix.

## 2.2 Evidence chain

Use:

```text
Symptom
→ Measurement
→ Evidence
→ Root cause
```

Example:

```text
API slow
→ Hikari active=max, pending=200
→ request threads wait for connections
→ SQL takes 4 seconds
→ missing DB index
```

The pool exhaustion is the immediate symptom; the SQL/index issue may be deeper root cause.

## 2.3 Always compare with a healthy baseline

One value is weak evidence:

```text
CPU = 80%
```

A trend is stronger:

```text
Normal CPU = 30%
Now       = 80%
```

Use before/after and incident-time correlation.

## 2.4 Ask "what changed?"

Check:

- application deployment
- configuration
- database changes
- traffic/load
- JVM options/version
- external services
- OS/infrastructure/network changes

A timestamp correlation is useful evidence, but correlation alone does not prove causation.

## 2.5 Preserve evidence before restarting

Restarting can clear:

- blocked/deadlocked state
- connection-pool pressure
- thread buildup
- heap pressure
- bad cache state

If operationally safe, collect evidence first.

---

# 3. First production check: identify the JVM and its environment

## 3.1 Find Java processes

```cmd
jps -l
```

Example:

```text
15432 com.company.OrderApplication
```

PID = `15432`.

Alternative Windows check:

```cmd
tasklist | findstr /I java
```

## 3.2 Check the process from PowerShell

```powershell
Get-Process -Id 15432
```

Useful fields:

```powershell
Get-Process -Id 15432 | Select-Object Id,ProcessName,CPU,WorkingSet64,Threads
```

`CPU` from `Get-Process` is cumulative CPU time for the process, not an instantaneous CPU percentage. Use Task Manager/Process Explorer/PerfMon for live CPU percentage.

## 3.3 Find the Windows service using the PID

If the application runs as a Windows service:

```powershell
Get-CimInstance Win32_Service |
Where-Object {$_.ProcessId -eq 15432} |
Select-Object Name,DisplayName,State,StartMode,PathName,ProcessId
```

This is useful on client servers where you need to connect the JVM process to the deployed service.

## 3.4 Inspect JVM startup/configuration

```cmd
jcmd 15432 VM.command_line
```

It means, what you explicitly passed when starting the JVM.

It gives,
  - VM arguments
    - `-Xms` (initial heap), 
    - `-Xmx` (max heap), 
    - `-Xss1m` (stack size per thread), 
    - `-XX:MetaspaceSize` (initial Metaspace size),
    - `-XX:MaxMetaspaceSize` (Max memory used for class metadata),
    - `-XX:+UseG1GC` or `-XX:+UseParallelGC` (GC type),
    - `-Xlog:gc*` (GC logging),
    - `-XX:+HeapDumpOnOutOfMemoryError` (heap dump on OOME),
    - `-XX:HeapDumpPath` (heap dump path),
    - `-DKey=Value` (system properties),
    - `ea` (enable assertions),

**Note :** 
  - Heap shared between Threads, but stack is one per thread.
  - If Thread's stack becomes full, it will throw `StackOverflowError`
  - If heap becomes full, it will throw `OutOfMemoryError`.

### Types of GC

#### 1. Serial GC: `-XX:+UseSerialGC`
  - Good for small application and minimal heap allocation.
  - **Single thread GC**.

#### 2. Parallel GC: `-XX:+UseParallelGC`

  - Use **multiple threads for GC**.
  - High application throughput, but may have longer pause times.

#### 3. G1 GC: `-XX:+UseG1GC`
  - Default in Java 21.
  - It divides the **heap into regions** and performs concurrent GC and collect regions with the most garbage first.

#### 4. ZGC: `-XX:+UseZGC`
  - **Low pause time GC**.
  - Good for **large heaps**.
  - It runs concurrently with application.

#### 5. Shenandoah GC: `-XX:+UseShenandoahGC`
  - **Low pause time GC**.
  - Good for **large heaps**.
  - It runs concurrently with application.

Other commands to check JVM configuration:

```cmd
jcmd 15432 VM.flags
```

```text
VM.flags
│
├── Heap
│   ├── InitialHeapSize = 512 MB
│   └── MaxHeapSize     = 2 GB
│
├── GC
│   └── G1GC
│
├── G1
│   ├── RegionSize      = 1 MB
│   ├── ConcGCThreads   = 3
│   └── Refinement      = 10
│
├── JIT
│   └── CompilerThreads = 4 (Use to compile hot methods to machine code)
│
└── Code Cache
    └── Reserved        = 240 MB (Contains JIT compiled machine code)
```

```
jcmd 15432 VM.info
```

```
jcmd 15432 VM.version
```

Gives JVM version.

```
jcmd 15432 VM.uptime
```

Gives uptime of the JVM process.

## 3.5 Windows server quick check

Use Task Manager for:

- CPU
- memory
- disk
- network
- process/thread count

PowerShell examples:

```powershell
Get-Process -Id 15432
```

It gives,
  - Handles (Number of open resources/objects)
  - NPM (Non-Paged Memory)
  - PM (Paged Memory)
  - WS (Working Set - Physical memory used by the process)
  - CPU (Total CPU time used by the process)
  - Id (Process Id)
  - SI (Session Id)
  - ProcessName

```powershell
Get-Volume -DriveLetter C
```

Before writing a large heap dump, make sure sufficient disk space exists.

---

# 4. JVM memory model: the first distinction

A Java process is more than Java heap:

```text
Java process
├── Java Heap
├── Metaspace
├── Thread stacks
├── Code cache
├── GC/JVM internal memory
├── Direct/off-heap memory
└── Other native memory
```

Therefore:

```text
Task Manager process memory
≠
Java heap usage
```

Also:

```text
-Xmx
```

sets the maximum Java heap size; it is not the total process-memory limit.

## 4.1 Reserved vs committed

Think:

```text
Reserved  → address space set aside (Xmx)
Committed → memory made available for actual use (Xms)
```

Do not treat `-Xmx` or a reserved value as equivalent to physical memory currently being used.

---

# 5. Live JVM monitoring: CPU, memory, GC, threads

## 5.1 Heap information

```cmd
jcmd 15432 GC.heap_info
```

This gives
  - Current committed size (`-Xms`),
  - Current heap usage
  - Region sizes (if G1 is used).
  - Number of young and surviving regions (if G1 is used).
  - Metaspace reserved, committed, and used.
  - Classspace reserved, committed, and used.


## 5.2 GC trend

```cmd
jstat -gcutil 15432 1000
```

`1000` = approximately every 1 second.

Important fields:

```text
E     Eden/Young-generation usage
O     Old-generation usage
M     Metaspace usage
YGC   Young GC count
YGCT  Young GC time
FGC   Full GC count
FGCT  Full GC time
GCT   Total GC time
```

Do not diagnose from one snapshot.

## 5.3 Thread snapshot

Preferred command:

```cmd
jcmd 15432 Thread.print -l
```

Save it:

```cmd
jcmd 15432 Thread.print -l > C:\Temp\threads.txt
```

`jcmd Thread.print` prints thread stack traces; `-l` adds lock information. Oracle documents `Thread.print` as medium impact. [Oracle diagnostics](https://docs.oracle.com/en/java/javase/21/troubleshoot/diagnostic-tools.html)

`jstack -l <PID>` also exists, but for Java 21 troubleshooting use `jcmd <PID> Thread.print -l` as the primary command.

## 5.4 Class histogram

```cmd
jcmd 15432 GC.class_histogram > C:\Temp\histogram.txt
```

It shows heap usage by class; classes using the most memory appear near the top. Oracle marks this command as high impact depending on heap size/content. [Oracle `jcmd`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)

## 5.5 Command-impact rule

Use diagnostic commands deliberately on production systems. The impact values below are the typical HotSpot/JDK 21 classifications; always run `jcmd <PID> help <command>` on the actual JVM for its exact command/options.


| Operation | Typical impact |
|---|---|
| `VM.command_line` | Low |
| `VM.flags` | Low |
| `Thread.print` | Medium |
| `GC.heap_info` | Medium |
| `JFR.start` | Low |
| `VM.native_memory` | Medium |
| `GC.class_histogram` | High |
| `GC.heap_dump` | High |
| `GC.run` | Medium |

Always check command help for the exact JVM/version:

```cmd
jcmd 15432 help <command>
```

---

# 6. Thread states and thread-dump analysis

Java thread states in Java 21:

| State | Meaning |
|---|---|
| `NEW` | Not started |
| `RUNNABLE` | Executing/runnable in JVM; may still be waiting on OS resources |
| `BLOCKED` | Waiting for a monitor lock |
| `WAITING` | Waiting indefinitely for another action/thread |
| `TIMED_WAITING` | Waiting with a timeout |
| `TERMINATED` | Finished |

These are JVM states, not exact OS thread states. [Oracle `Thread.State`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.State.html)

## 6.1 `BLOCKED`

Usually means:

```text
Thread wants synchronized monitor
        ↓
Another thread owns it
        ↓
BLOCKED
```

## 6.2 `WAITING`

Common causes:

```text
Object.wait()
Thread.join()
LockSupport.park()
```

## 6.3 `TIMED_WAITING`

Common causes:

```text
Thread.sleep()
Object.wait(timeout)
Thread.join(timeout)
LockSupport.parkNanos()
```

## 6.4 Critical trap: `sleep()` does not release a monitor

```java
synchronized (LOCK) {
    Thread.sleep(30_000);
}
```

The thread still owns `LOCK` while sleeping.

## 6.5 Multiple dumps are stronger evidence

For a stuck/intermittent issue:

```cmd
jcmd 15432 Thread.print -l > C:\Temp\d1.txt
timeout /t 5
jcmd 15432 Thread.print -l > C:\Temp\d2.txt
timeout /t 5
jcmd 15432 Thread.print -l > C:\Temp\d3.txt
```

Compare:

- same thread
- same state
- same stack
- same lock
- same owner

---

# 7. High CPU diagnosis

## 7.1 Production flow

```text
Java CPU high
  ↓
Confirm Java process
  ↓
Find hot OS thread
  ↓
Map it to JVM thread (In JVM 21, OS Thread id = nid in thread dump)
  ↓
Thread dump
  ↓
Inspect stack (Contains line number where CPU is spent)
  ↓
JFR if needed
  ↓
Ask why that code is executing so much
```

## 7.2 Windows tools

Task Manager is good for process-level CPU.

For thread-level CPU, **Process Explorer** is useful:

```text
Process Explorer
→ java.exe
→ Properties
→ Threads
→ inspect TID and CPU activity
```

Then search the dump for:

```text
nid=0x...
```

## 7.3 Why `RUNNABLE` is not enough

A `RUNNABLE` thread may be:

- executing CPU work
- runnable but not currently scheduled

Therefore combine thread state with OS CPU/JFR evidence.

## 7.4 Common causes

```text
Infinite/unbounded loop
Heavy algorithm
Serialization/deserialization
Regex work
Compression/encryption
Excessive logging
High allocation → GC CPU
Too many runnable threads
Traffic spike
Retry storm
```

## 7.5 Strong evidence

Three dumps show the same stack:

```text
Dump 1 → OrderService.calculate()
Dump 2 → OrderService.calculate()
Dump 3 → OrderService.calculate()
```

JFR confirms that method is a CPU hotspot.

That is much stronger than simply seeing high CPU.

---

# 8. Memory and GC diagnosis

## 8.1 High allocation vs memory leak

### High allocation, no leak

```text
Create objects
  ↓
Objects become unreachable
  ↓
GC
  ↓
Memory drops
```

### Retention/leak pattern

```text
Create objects
  ↓
Reference remains
  ↓
GC cannot collect
  ↓
Post-GC heap keeps increasing
```

A leak is about **unwanted retention**, not simply high memory usage.

## 8.2 The key evidence

Watch:

```cmd
jstat -gcutil <PID> 1000
```

Suspicious pattern:

```text
Before GC  = high
After GC   = still high
Next cycle = higher
```

This suggests increasing live data/retention and justifies deeper investigation.

## 8.3 `OutOfMemoryError`

Important examples:

```text
java.lang.OutOfMemoryError: Java heap space
java.lang.OutOfMemoryError: Metaspace
java.lang.OutOfMemoryError: Direct buffer memory
java.lang.OutOfMemoryError: unable to create native thread
```

Interpret the actual message. They are different problems.

## 8.4 Do not treat `OOME` as automatic proof of a leak

Possible causes:

- memory leak
- huge legitimate live set
- undersized heap
- unbounded cache
- huge batch/request
- excessive concurrency
- off-heap/native pressure

---

# 9. GC deep dive and GC logs

## 9.1 Basic G1 model

On common server configurations, G1 is the default collector in Java 21. It is mostly concurrent and aims for a balance between throughput and pause-time goals. [Oracle G1](https://docs.oracle.com/en/java/javase/21/gctuning/garbage-first-g1-garbage-collector1.html)

Keep the practical model simple:

```text
Young collection
→ mainly young regions

Mixed collection
→ young + selected old regions

Full GC
→ more comprehensive stop-the-world recovery/compaction path
```

## 9.2 Frequent GC is not automatically bad

Measure:

```text
frequency
pause duration
total GC time
heap recovery
application latency
CPU consumed by GC
```

Example:

```text
100 collections × 2 ms = 200 ms
```

can be less harmful than:

```text
20 collections × 200 ms = 4 sec
```

## 9.3 GC logging

Start the JVM with:

```cmd
java -Xlog:gc*,safepoint:file=C:\Temp\gc.log:time,uptime,level,tags:filecount=5,filesize=20M MyApplication
```

Use log rotation in long-running environments.

Modern JDKs use Unified Logging for GC/JVM logs. [Oracle `java` options](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)

## 9.4 Read a GC event

A line such as:

```text
... 80M->20M(128M) ... 5.2ms
```

means conceptually:

```text
Before  = 80 MB
After   = 20 MB
Heap    = 128 MB
Pause   = 5.2 ms
```

Exact format varies by JVM/collector/version.

## 9.5 Search logs on Windows

```cmd
findstr /I "Full" C:\Temp\gc.log
findstr /I "Pause" C:\Temp\gc.log
findstr /I "safepoint" C:\Temp\gc.log
findstr /I "OutOfMemoryError" C:\Temp\gc.log
```

PowerShell:

```powershell
Select-String -Path C:\Temp\gc.log -Pattern "Full","Pause","safepoint","OutOfMemoryError"
```

---

# 10. Safepoints and JVM pauses

A **safepoint** is a state where the JVM can safely perform a VM operation. It is not itself synonymous with GC.

```text
VM needs operation
  ↓
Threads reach safepoint
  ↓
Threads stop if required
  ↓
VM operation
  ↓
Threads resume
```

Not every safepoint is GC.

## 10.1 Important diagnostic distinction

Example:

```text
Time to reach safepoint = 800 ms
Actual stopped/operation time = 20 ms
```

Do not report:

> "GC took 800 ms."

The 800 ms may include time for threads to reach a safepoint.

## 10.2 Practical investigation

Log both:

```cmd
-Xlog:gc*,safepoint:file=C:\Temp\jvm.log:time,uptime,level,tags
```

Then correlate timestamps with application latency.

If GC time is small but JVM/application pause is large, investigate safepoint/VM-operation behavior.

---

# 11. Heap dumps and Eclipse MAT

## 11.1 When to take a heap dump

Use it when evidence points to a memory/object-retention problem:

```text
heap keeps growing
post-GC heap stays high
OOME: Java heap space
unexpected object growth
```

## 11.2 Create a heap dump

```cmd
mkdir C:\Temp\heap
jcmd <PID> GC.heap_dump C:\Temp\heap\memory.hprof
```

`GC.heap_dump` is high impact and, by default, requests a full GC unless `-all` is specified. [Oracle `jcmd`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)

### Optional compression

The current `jcmd` implementation also supports `-gz`:

```cmd
jcmd <PID> GC.heap_dump -gz=1 C:\Temp\heap\memory.hprof.gz
```

Check:

```cmd
jcmd <PID> help GC.heap_dump
```

before using options on a specific JDK.

## 11.3 Heap histogram first

For a lighter first-level question:

```cmd
jcmd <PID> GC.class_histogram > C:\Temp\histogram.txt
```

Ask:

> Which classes consume the most heap?

## 11.4 MAT: the important views

Open the `.hprof` file in **Eclipse Memory Analyzer (MAT)**.

Use:

```text
Leak Suspects
Dominator Tree
Path to GC Roots
```

### Shallow size

Memory used by the object itself.

### Retained size / retained heap

Memory that becomes collectible if the object/reference is removed, subject to the heap's reference graph.

For leak investigation, retained memory is usually more useful than shallow size alone.

## 11.5 The critical chain

```text
Large object
  ↓
Who retains it?
  ↓
Why is it reachable?
  ↓
GC root
  ↓
Application code
```

Example:

```text
static CACHE
  ↓
ArrayList
  ↓
byte[]
```

The `byte[]` is not automatically the leak. The important question is why the cache continues to retain it.

## 11.6 Common retention patterns

- unbounded caches
- static collections
- listener/callback registration never removed
- `ThreadLocal` values retained by long-lived pool threads
- application history lists/maps that never shrink
- classloader/class metadata retention

`static` itself is not a leak; unnecessary retention is the problem.

## 11.7 Automatic heap dump on OOME

Start the JVM with:

```cmd
java -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=C:\Temp\heap -Xmx512m MyApplication
```

This can preserve evidence for a later MAT investigation. [Oracle memory-leak troubleshooting](https://docs.oracle.com/en/java/javase/21/troubleshoot/troubleshooting-memory-leaks.html)

Treat heap dumps as sensitive diagnostic files; they can contain application data.

---

# 12. Native memory, Metaspace, direct memory and thread stacks

## 12.1 The classic incident

```text
Task Manager:
Java = 8 GB

JVM heap:
2 GB
```

Do not assume a 6 GB heap leak.

Investigate:

```text
Metaspace
Thread stacks
Direct/off-heap buffers
JVM native memory
Third-party/native allocations
```

## 12.2 Native Memory Tracking (NMT)

Start JVM with:

```cmd
java -XX:NativeMemoryTracking=summary MyApplication
```

Then:

```cmd
jcmd <PID> VM.native_memory summary
```

Baseline/diff:

```cmd
jcmd <PID> VM.native_memory baseline
```

Later:

```cmd
jcmd <PID> VM.native_memory summary.diff
```

NMT is off by default and must be enabled when the JVM starts. It tracks HotSpot/JVM internal native memory; it does not provide a complete accounting of arbitrary third-party native allocations. Oracle also documents measurable overhead for NMT, so enable it deliberately. [Oracle NMT](https://docs.oracle.com/en/java/javase/21/vm/native-memory-tracking.html)

## 12.3 Metaspace

Useful commands:

```cmd
jcmd <PID> VM.metaspace
```

```cmd
jcmd <PID> VM.classloader_stats
```

Suspicious pattern:

```text
Class count keeps growing
+
Metaspace keeps growing
```

Possible direction:

```text
Repeated class loading
→ classloader retention
→ classes cannot unload
→ Metaspace growth
```

## 12.4 Thread stacks

Many threads consume native memory.

Useful JVM option:

```cmd
-Xss1m
```

A rough mental model is:

```text
Thread count × per-thread stack reservation/usage
```

Do not change `-Xss` blindly; too small a stack can cause stack overflow, while unnecessary stack size increases memory pressure.

## 12.5 Direct/off-heap memory

Example:

```java
ByteBuffer.allocateDirect(100 * 1024 * 1024);
```

The buffer contents are not normal Java heap contents. This is why process memory can exceed heap usage substantially.

Investigate the relevant library/JDK metrics and allocation behavior rather than assuming the heap is responsible.

---

# 13. VisualVM: live JVM view

VisualVM can display local/remote Java processes and monitor CPU, GC activity, heap/metaspace, loaded classes and threads. [VisualVM features](https://visualvm.github.io/features.html)

## 13.1 Use VisualVM for

```text
Live CPU trend
Live heap trend
GC activity
Thread count/activity
Loaded classes
Basic JVM configuration
```

## 13.2 What it does not replace

```text
VisualVM
→ live overview

Thread dump
→ exact thread snapshot

Heap dump + MAT
→ object retention

JFR + JMC
→ behavior over time
```

## 13.3 Simple production use

```text
Problem reported
  ↓
Attach VisualVM
  ↓
CPU / heap / GC / threads
  ↓
Identify suspicious area
  ↓
Use jcmd/JFR/heap dump as needed
```

For remote monitoring, use controlled JMX-based access and follow the client's security/network policy.

---

# 14. JFR + JDK Mission Control

## 14.1 Why JFR

Use JFR when the problem is:

- intermittent
- time-dependent
- difficult to reproduce
- gone by the time you investigate

Think:

```text
Thread dump → what is happening now?

JFR → what happened during this period?
```

JFR is integrated into the JVM; JDK Mission Control (JMC) is used to inspect recordings. Oracle documents JMC/JFR as production diagnostic/profiling tooling with low overhead. [Oracle JMC](https://docs.oracle.com/en/java/java-components/jdk-mission-control/)

## 14.2 Start a short recording

```cmd
jcmd <PID> JFR.start name=Incident settings=profile duration=120s filename=C:\Temp\incident.jfr
```

Check:

```cmd
jcmd <PID> JFR.check
```

Stop manually:

```cmd
jcmd <PID> JFR.stop name=Incident filename=C:\Temp\incident.jfr
```

Or dump a running recording:

```cmd
jcmd <PID> JFR.dump name=Incident filename=C:\Temp\incident.jfr
```

## 14.3 `default` vs `profile`

Java 21 provides predefined configurations:

```text
default.jfc
→ lower overhead; suitable for continuous recording

profile.jfc
→ more events; more overhead; suitable for short investigations
```

Oracle documents `default` as typically under 1% overhead and `profile` as the higher-data configuration for profiling. [Oracle JFR configurations](https://docs.oracle.com/en/java/javase/21/jfapi/flight-recorder-configurations.html)

## 14.4 What to inspect first

For a performance incident:

```text
CPU / hot methods
Threads
Locks
GC
Allocation
I/O
Timeline
```

Always start around the exact incident time.

## 14.5 JFR for suspected leaks

JFR can collect GC-root path information at recording end, but this is specifically intended for suspected memory leaks because collecting the path can be time-consuming and may briefly pause the application. For example:

```cmd
jcmd <PID> JFR.start name=LeakCheck settings=profile duration=120s path-to-gc-root=true filename=C:\Temp\leak-check.jfr
```

Use this selectively; a normal heap dump + MAT analysis remains the main path for detailed object-retention investigation.

## 14.6 Command-line analysis


```cmd
jfr summary C:\Temp\incident.jfr
```

```cmd
jfr print --events jdk.CPULoad C:\Temp\incident.jfr
```

```cmd
jfr metadata C:\Temp\incident.jfr
```

The `jfr` tool also supports `view`, `configure`, `scrub`, `assemble`, and `disassemble`. [Oracle `jfr`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jfr.html)

## 14.7 JFR + other tools

```text
JFR → find suspicious time/behavior
Thread dump → inspect exact thread state
Heap dump → inspect retained objects
```

JFR can also be started against an already running JVM using `jcmd`.

---

# 15. Thread pools and Executor problems

## 15.1 Basic model

```text
Tasks
 ↓
Queue
 ↓
Executor
 ↓
Worker threads
```

Example:

```java
ExecutorService pool = Executors.newFixedThreadPool(10);
```

## 15.2 Saturation pattern

```text
Pool size = 20
Active    = 20
Queue     = 500
```

Possible result:

```text
Queue grows
→ latency grows
→ timeouts/rejections
```

## 15.3 Root causes

- tasks take too long
- blocking DB/HTTP work
- pool too small
- queue too large/unbounded
- too many threads
- retry storm
- lock contention

## 15.4 Bigger pool is not automatically better

```text
Pool ↑
 ↓
More concurrent work
 ↓
DB/API load ↑
 ↓
Dependency slows
```

Tune a pool together with the dependency it calls.

## 15.5 Production metrics

Monitor:

```text
active
pool size
queue size
completed tasks
rejected tasks
task duration
```

Thread dumps show worker state, but executor queue size should normally come from application/executor metrics.

## 15.6 Separate workloads when appropriate

CPU-heavy and blocking workloads may require different executors so one cannot starve the other.

---

# 16. HikariCP/JDBC connection-pool exhaustion

## 16.1 Basic model

```text
Application
  ↓
HikariCP
  ↓
DB connections
  ↓
Database
```

Useful Hikari settings include:

```properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.connection-timeout=3000
```

`maximumPoolSize` limits total connections in the pool; when the pool is exhausted, callers wait up to `connectionTimeout` for a connection. HikariCP documents the default `maximumPoolSize` as 10 and default `connectionTimeout` as 30 seconds in current documentation. Always verify the version used by the application. [HikariCP configuration](https://github.com/brettwooldridge/HikariCP#frequently-used)

`maximumPoolSize` includes both idle and in-use connections. HikariCP's documented defaults/configuration can change by version, so use the deployed version as the source of truth.

## 16.2 Strong saturation signal

```text
Active  = max
Idle    = 0
Pending > 0
```

This proves pool pressure, not necessarily a leak.

## 16.3 Find why connections are busy

Possible causes:

```text
Slow SQL
Long transaction
External API called while transaction is open
Lock waits
Connection leak
Pool genuinely undersized
```

## 16.4 Hikari leak detection

For investigation:

```properties
spring.datasource.hikari.leak-detection-threshold=5000
```

This reports a **possible** connection leak when a connection remains out of the pool longer than the threshold. It does not prove a leak; legitimate long-running work can trigger it. [HikariCP configuration](https://github.com/brettwooldridge/HikariCP#frequently-used)

## 16.5 Spring Boot metrics

Spring Boot exposes datasource metrics and Hikari-specific metrics through Actuator/Micrometer when configured. [Spring Boot metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)

Example:

```cmd
curl.exe http://localhost:8080/actuator/metrics/hikaricp.connections.active
```

Exact metric availability depends on application/version/configuration.

## 16.6 Multi-instance trap

If there are 10 instances:

```text
pool size = 20

Potential total connections ≈ 10 × 20 = 200
```

Compare total application concurrency with DB capacity.

---

# 17. Diagnosing slow DB/JDBC from Java

Break request time into:

```text
Total request
├── Connection acquisition
├── SQL execution
├── Result fetch
├── Java mapping/processing
└── Commit/transaction work
```

## 17.1 Measure the layers

Conceptual JDBC timing:

```java
long start = System.nanoTime();

try (Connection c = dataSource.getConnection()) {
    long acquired = System.nanoTime();

    try (PreparedStatement ps = c.prepareStatement(sql)) {
        long beforeQuery = System.nanoTime();
        try (ResultSet rs = ps.executeQuery()) {
            long executed = System.nanoTime();

            while (rs.next()) {
                // map/process
            }

            long finished = System.nanoTime();

            // log the three durations
        }
    }
}
```

Interpretation:

```text
Connection wait high → pool issue
Query execution high → SQL/DB issue
Fetch/process high → rows/network/mapping issue
```

## 17.2 Query timeout vs connection timeout

```text
Hikari connectionTimeout
→ waits for a pool connection

Statement.setQueryTimeout(...)
→ controls statement execution timeout
```

Example:

```java
ps.setQueryTimeout(5);
```

JDBC specifies query timeout behavior, but exact cancellation behavior depends on the driver/database. [Oracle JDBC/Java `Statement`](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Statement.html)

## 17.3 Common DB-side causes seen from Java

- slow SQL
- missing index
- bad execution plan
- N+1 queries
- excessive rows/columns
- long transaction
- lock contention in DB
- connection pool exhaustion

## 17.4 Java-side evidence is not the whole DB diagnosis

Use Java metrics/thread dumps to locate the delay, then confirm with DB-side evidence such as:

```text
execution plan
query timing
DB waits
DB CPU/load
locks
```

---

# 18. Slow external API / network calls

## 18.1 Basic model

```text
Java request
  ↓
HTTP client
  ↓
External service
  ↓
Response
```

A slow external call can make Java threads wait while CPU remains low.

## 18.2 Measure separately

```text
Total API = 5.2 sec
External call = 5.0 sec
Java processing = 0.2 sec
```

The external service is the main suspect.

## 18.3 Always use timeouts

With Java `HttpClient`:

```java
HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(3))
        .build();
```

And request timeout:

```java
HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create(url))
        .timeout(Duration.ofSeconds(5))
        .build();
```

## 18.4 Retry storm

Bad pattern:

```text
External call fails
→ immediate retry
→ retry
→ retry
```

Under load:

```text
Traffic ↑
→ retries ↑
→ outbound calls ↑
→ threads ↑
→ system overload
```

Use limited retries, backoff, and appropriate circuit-breaker/bulkhead patterns.

## 18.5 Metrics

Monitor:

```text
request count
success/failure
P95/P99 latency
timeouts
connection failures
4xx/5xx
retry count
```

Average latency alone can hide a bad tail:

```text
Average = 100 ms
P99     = 5 sec
```

---

# 19. Production logging and observability

Use three views:

```text
Logs    → what happened?
Metrics → how much/how often?
Traces  → where did the request spend time?
```

## 19.1 Good log context

Include as appropriate:

```text
timestamp
log level
service/operation
request/correlation ID
business ID
execution time
exception + stack trace
```

Example:

```java
log.error("Failed to fetch order, orderId={}", orderId, e);
```

Avoid:

```java
log.error(e.getMessage());
```

because the stack trace/context is lost.

## 19.2 Correlation ID

For:

```text
Client
 ↓
Order Service
 ↓
Payment Service
 ↓
Inventory Service
```

carry a common request/correlation ID.

Then one request can be reconstructed across services.

## 19.3 Do not log secrets

Never casually log:

```text
passwords
access tokens
session secrets
payment-card data
sensitive personal data
```

## 19.4 Windows log commands

Live view:

```powershell
Get-Content C:\Apps\OrderService\logs\application.log -Wait
```

Search:

```powershell
Select-String -Path C:\Apps\OrderService\logs\application.log -Pattern "ERROR","Exception","timeout"
```

Or:

```cmd
findstr /I /N "ERROR Exception timeout" C:\Apps\OrderService\logs\application.log
```

## 19.5 Log rotation

Never allow one production log to grow forever.

```text
Unlimited logs
→ disk fills
→ application/infrastructure problems
```

---

# 20. Complete workflow for a slow application

Use this order:

```text
1. Confirm which API/operation is slow
2. Measure latency
3. Identify affected servers/instances/time window
4. Check server CPU/memory/disk/network
5. Check Java CPU
6. Check heap/GC
7. Check thread state
8. Check executor/connection pools
9. Check DB
10. Check external APIs/I/O
11. Use JFR for intermittent behavior
12. Use heap dump for retention problems
13. Find root cause
14. Fix
15. Verify
```

## 20.1 Example

```text
API = 5 sec
CPU = 20%
Heap = 45%
GC = normal
```

Thread/metrics show:

```text
Hikari active = max
Pending = 180
```

DB shows:

```text
Query = 4 sec
```

Final chain:

```text
Slow SQL
→ connections held longer
→ Hikari exhausted
→ request threads wait
→ API slow
```

---

# 21. Application freeze / CPU low

Typical symptom:

```text
Requests timeout
CPU = low
Memory = normal
```

First suspect waiting.

Take multiple dumps:

```cmd
jcmd <PID> Thread.print -l > C:\Temp\d1.txt
timeout /t 5
jcmd <PID> Thread.print -l > C:\Temp\d2.txt
timeout /t 5
jcmd <PID> Thread.print -l > C:\Temp\d3.txt
```

Look for:

```text
BLOCKED → monitor/lock
WAITING → another thread/action
Timed waiting → timeout-based wait
DB/pool wait → database resource
HTTP/network wait → external dependency
```

Always inspect the **owner/provider** of the resource, not only the waiting thread.

---

# 22. Lock contention and deadlocks

## 22.1 Contention

```text
A owns lock
B waits
C waits
A eventually releases
→ progress continues
```

## 22.2 Deadlock

```text
A owns LOCK1 and waits for LOCK2
B owns LOCK2 and waits for LOCK1
→ circular wait
→ no progress
```

Both can show `BLOCKED`.

## 22.3 Diagnose

```cmd
jcmd <PID> Thread.print -l > C:\Temp\locks.txt
```

Find:

```text
waiting thread
lock/monitor
lock owner
owner's stack
```

The JVM can report a Java-level deadlock in thread-dump output when it detects one.

## 22.4 Prevention

- acquire multiple locks in consistent order
- keep critical sections small
- avoid DB/HTTP/file I/O inside shared locks when possible
- use timed `tryLock()` when suitable
- isolate long work from synchronization

---

# 23. Client/production Windows workflow

When you receive access to a client's Windows server:

## 23.1 Identify

```cmd
jps -l
```

```powershell
Get-CimInstance Win32_Process -Filter "ProcessId=15432" |
Select-Object ProcessId,CommandLine
```

## 23.2 Baseline

```cmd
jcmd 15432 VM.command_line
jcmd 15432 VM.flags
jcmd 15432 VM.info
jcmd 15432 GC.heap_info
```

Then Task Manager/PowerShell for process resources.

## 23.3 Capture only what the symptom justifies

```text
CPU issue        → thread dump/JFR
Memory issue     → heap/GC/histogram/heap dump
Freeze           → multiple thread dumps
Native memory    → NMT if already enabled/available
Intermittent     → JFR
```

## 23.4 Protect evidence

Store under a controlled directory, for example:

```text
C:\Temp\JavaIncident\
```

Useful files:

```text
threads-01.txt
threads-02.txt
histogram.txt
memory.hprof
incident.jfr
gc.log
application.log
```

Heap dumps/JFR/logs may contain sensitive data. Transfer and retain them according to the client's security policy.

## 23.5 If `jcmd` cannot attach

Check:

```text
Correct PID
Same machine
Correct JDK/tool version
Sufficient OS permissions/user identity
JVM still running
```

Then:

```cmd
jcmd <PID> help
```

---

# 24. Production optimization and verification

Never optimize without a baseline.

## 24.1 Before

Record:

```text
P95/P99 latency
error rate
CPU
heap
GC
thread count
pool metrics
throughput
DB/external latency
```

## 24.2 Make one targeted change

Bad:

```text
Increase heap
Increase threads
Change GC
Increase DB pool
Rewrite SQL
```

all at once.

Better:

```text
Hypothesis
→ one targeted change
→ measure
→ verify
```

## 24.3 Optimization examples

### CPU

```text
Bad algorithm
→ optimize algorithm
```

### Memory

```text
Unbounded cache
→ bounded/expiring cache
```

### DB

```text
Slow SQL
→ optimize query/index/data access
```

### Thread pool

```text
Workers blocked by slow dependency
→ fix dependency/task duration before simply increasing pool
```

## 24.4 Watch for the next bottleneck

```text
DB fixed
→ request throughput increases
→ CPU becomes the new bottleneck
```

Removing one bottleneck often exposes another.

## 24.5 Verify at three levels

```text
Application → latency, throughput, errors
JVM         → CPU, memory, GC, threads
Dependencies→ DB, HTTP, pools
```

---

# 25. Root Cause Analysis (RCA)

Minimal useful RCA structure:

```text
1. Incident
2. Impact
3. Timeline
4. Evidence
5. Root cause
6. Fix
7. Verification
8. Prevention
```

## 25.1 Example

```text
Incident:
Order API latency increased to 5 sec.

Impact:
Requests timed out.

Evidence:
Java CPU and heap were normal.
Hikari active connections reached maximum.
Pending requests increased.
DB query latency increased from 100 ms to 4 sec.

Root cause:
New SQL query lacked a required index.

Fix:
Added index and verified query plan/performance.

Verification:
P99 latency fell from 4.2 sec to 450 ms.

Prevention:
Monitor query latency and connection-pool saturation;
performance-test critical queries before release.
```

## 25.2 Facts vs interpretation

Prefer:

```text
Hikari active = max
Pending = 180
DB query = 4 sec
```

over:

```text
Database was bad.
```

Evidence should support the conclusion.

## 25.3 5 Whys

Use only as far as needed:

```text
API slow
→ requests wait for DB connections
→ connections held too long
→ SQL takes 4 sec
→ large table scan
→ missing index
```

Do not force exactly five questions.

---

# 26. Final incident playbooks

## 26.1 CPU = 100%

```text
1. Confirm Java process is responsible
2. Use Process Explorer/Windows tools to find hot thread
3. Map TID → JVM `nid` if needed
4. Take 2–3 thread dumps
5. Inspect repeated RUNNABLE stack
6. Check GC/JFR
7. Ask why the hot code is executing so much
8. Fix
9. Verify CPU + latency + throughput
```

### Common root causes

```text
loop/algorithm
allocation/GC
retry storm
traffic spike
too much concurrency
serialization/compression/encryption
```

---

## 26.2 Memory keeps increasing → OOME

```text
1. jcmd GC.heap_info
2. jstat -gcutil
3. Check post-GC trend
4. GC.class_histogram
5. Heap dump
6. MAT Dominator Tree
7. Path to GC Roots
8. Identify retaining code
9. Fix retention
10. Verify post-GC stability
```

### Don't

```text
Do not assume high heap = leak
Do not blindly increase -Xmx
Do not assume byte[]/HashMap itself is the root cause
```

---

## 26.3 Application frozen, CPU low

```text
1. Check server/JVM resources
2. Take multiple thread dumps
3. Find BLOCKED/WAITING threads
4. Identify common lock/resource
5. Find owner/provider
6. Inspect owner stack
7. Check DB/pool/network waits
8. Identify root cause
9. Fix
10. Verify latency/thread states
```

---

## 26.4 Hikari pool exhausted

```text
1. Active = max?
2. Idle = 0?
3. Pending > 0?
4. Measure connection acquisition time
5. Inspect thread dump
6. Measure SQL/transaction duration
7. Check connection leaks
8. Check DB capacity
9. Check instance count × pool size
10. Fix deeper cause
```

---

# 27. Tool-selection cheat sheet

| Symptom | First evidence | Deep tool |
|---|---|---|
| High CPU | Process/thread CPU | Thread dump + JFR |
| Slow but CPU low | Thread states/pools/dependencies | Thread dump + metrics/JFR |
| Heap high | `GC.heap_info`, `jstat` | Heap dump + MAT |
| OOME heap | GC trend/histogram | Heap dump + MAT |
| Metaspace OOME | class/classloader growth | `VM.metaspace`, classloader diagnostics |
| Process memory > heap | NMT/process metrics | NMT + direct/thread/native investigation |
| Frequent GC | `jstat`, GC log | JFR + GC logs |
| Long JVM pause | GC + safepoint logs | JFR/safepoint logs |
| Deadlock | thread dump | `Thread.print -l` |
| Lock contention | blocked threads | thread dump + JFR |
| Executor saturation | active/queue/rejected metrics | thread dump + executor metrics |
| Hikari exhaustion | active/max/pending | thread dump + DB metrics |
| Slow SQL | JDBC timing | DB execution plan/metrics |
| Slow external API | outbound latency | traces/JFR/network/service metrics |
| Intermittent issue | metrics/log timeline | JFR |

---

# 28. Production command quick reference — Windows

Replace `15432` with the actual PID.

## JVM discovery

```cmd
jps -l
```

```cmd
jcmd -l
```

## JVM information

```cmd
jcmd 15432 VM.command_line
jcmd 15432 VM.flags
jcmd 15432 VM.info
jcmd 15432 VM.version
jcmd 15432 VM.uptime
```

## Threads

```cmd
jcmd 15432 Thread.print -l
```

```cmd
jcmd 15432 Thread.print -l > C:\Temp\threads.txt
```

## Heap/GC

```cmd
jcmd 15432 GC.heap_info
```

```cmd
jstat -gcutil 15432 1000
```

```cmd
jcmd 15432 GC.class_histogram > C:\Temp\histogram.txt
```

## Heap dump

```cmd
jcmd 15432 GC.heap_dump C:\Temp\memory.hprof
```

## GC request — diagnostics/testing only

```cmd
jcmd 15432 GC.run
```

Do not use repeated forced GC as a production "fix".

## NMT

```cmd
jcmd 15432 VM.native_memory summary
```

```cmd
jcmd 15432 VM.native_memory baseline
```

```cmd
jcmd 15432 VM.native_memory summary.diff
```

## Metaspace/classloaders

```cmd
jcmd 15432 VM.metaspace
```

```cmd
jcmd 15432 VM.classloader_stats
```

## JFR

```cmd
jcmd 15432 JFR.start name=Incident settings=profile duration=120s filename=C:\Temp\incident.jfr
```

```cmd
jcmd 15432 JFR.check
```

```cmd
jcmd 15432 JFR.dump name=Incident filename=C:\Temp\incident.jfr
```

```cmd
jcmd 15432 JFR.stop name=Incident filename=C:\Temp\incident.jfr
```

## JFR file analysis

```cmd
jfr summary C:\Temp\incident.jfr
```

```cmd
jfr metadata C:\Temp\incident.jfr
```

```cmd
jfr print C:\Temp\incident.jfr
```

## Windows process/system

```powershell
Get-Process -Id 15432
```

```cmd
tasklist /FI "PID eq 15432"
```

```cmd
tasklist | findstr /I java
```

```powershell
Get-CimInstance Win32_Process -Filter "ProcessId=15432" |
Select-Object ProcessId,CommandLine
```

```powershell
Get-CimInstance Win32_Service |
Where-Object {$_.ProcessId -eq 15432} |
Select-Object Name,DisplayName,State,PathName,ProcessId
```

## Logs

```powershell
Get-Content C:\Apps\OrderService\logs\application.log -Wait
```

```powershell
Select-String -Path C:\Apps\OrderService\logs\application.log -Pattern "ERROR","Exception","timeout"
```

## Files/directories

```cmd
mkdir C:\Temp\JavaIncident
```

```powershell
Get-Volume -DriveLetter C
```

---

# 29. Common interview traps

## CPU

- `CPU = 100%` does **not** mean infinite loop.
- High CPU can come from GC, serialization, compression, crypto, logging, retries, or too many runnable threads.
- A `RUNNABLE` thread is not proof of high CPU.

## Memory

- Heap 90% does **not** prove a leak.
- OOME does **not** automatically mean a leak.
- `-Xmx` is not total Java process memory.
- Large `byte[]`/`HashMap` counts do not prove root cause.
- `static` does not automatically mean leak.

## Threads/locks

- `BLOCKED` does not mean deadlock.
- Deadlock requires a circular wait.
- The blocked thread is often the victim; inspect the lock owner too.
- `Thread.sleep()` does not release a monitor.

## GC

- Frequent GC is not automatically bad.
- Full GC does not automatically mean leak.
- GC is not the explanation for every JVM pause.
- Check pause duration, frequency, recovery, and application impact.

## Pools

- Bigger executor pool is not automatically faster.
- Bigger DB pool can overload the database.
- Hikari active=max does not prove a connection leak.
- Multi-instance pool sizing must consider all instances.

## Tools

- VisualVM is not a replacement for all diagnostics.
- Thread dump = snapshot.
- Heap dump = object/reference snapshot.
- JFR = time-based recording.
- Histogram = "what classes are large?", not "why are they retained?"

## Production

- Restarting may clear the symptom without finding root cause.
- Correlation does not prove causation.
- More logs do not automatically mean better observability.
- A safe diagnostic action can still have operational/security impact.

---

# 30. The experienced-developer mental model

When someone says:

> **"The Java application is slow."**

Think:

```text
Where is the time going?

CPU?
Memory/GC?
Threads/locks?
Executor?
DB/pool?
External API?
I/O?
```

Then:

```text
What evidence proves it?
```

Then:

```text
Which component is responsible?
```

Then:

```text
Why is that component behaving this way?
```

Then:

```text
Fix → measure → verify → document
```

The goal is not to know every JVM command by memory.

The goal is to know **which evidence to collect, why you need it, and how to connect it to the root cause**.

---

# 31. Recommended learning order

Follow this order when learning the material from scratch:

```text
01. Production troubleshooting mindset
02. Windows/JVM process discovery
03. JVM memory/process model
04. Live JVM monitoring
05. Thread states and thread dumps
06. High CPU diagnosis
07. Heap/GC fundamentals
08. GC logs
09. Safepoints/JVM pauses
10. Heap dumps + MAT
11. Native memory/NMT/Metaspace/direct memory
12. VisualVM
13. JFR + JMC
14. Thread pools/executors
15. HikariCP/JDBC pools
16. Slow JDBC/DB diagnosis
17. External API/network diagnosis
18. Logging/metrics/tracing
19. Slow-application end-to-end diagnosis
20. Freeze/lock contention/deadlock
21. Client/production Windows workflow
22. Optimization and verification
23. RCA
24. Final incident case studies
```

Each advanced topic depends on the diagnostic concepts above it.

---

# 32. Four core incident patterns to memorize

## CPU

```text
CPU high
→ hot thread
→ stack
→ JFR
→ why that code is busy
```

## Memory

```text
Heap high
→ GC trend
→ post-GC baseline
→ histogram
→ heap dump
→ MAT
→ retaining reference
```

## Freeze

```text
CPU low + requests stuck
→ thread dump
→ BLOCKED/WAITING
→ resource owner/provider
→ root cause
```

## Dependency

```text
API slow
→ measure each dependency
→ DB/pool/HTTP latency
→ identify dominant delay
→ verify external evidence
```

---

# 33. Official/reference documentation

Use these as authoritative references for command semantics and JVM behavior:

- Oracle — [`jcmd`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)
- Oracle — [Diagnostic Tools](https://docs.oracle.com/en/java/javase/21/troubleshoot/diagnostic-tools.html)
- Oracle — [`jstat`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jstat.html)
- Oracle — [`jfr`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jfr.html)
- Oracle — [JDK Mission Control](https://docs.oracle.com/en/java/java-components/jdk-mission-control/)
- Oracle — [JFR configurations](https://docs.oracle.com/en/java/javase/21/jfapi/flight-recorder-configurations.html)
- Oracle — [G1 Garbage Collector](https://docs.oracle.com/en/java/javase/21/gctuning/garbage-first-g1-garbage-collector1.html)
- Oracle — [Native Memory Tracking](https://docs.oracle.com/en/java/javase/21/vm/native-memory-tracking.html)
- Oracle — [Troubleshoot Memory Leaks](https://docs.oracle.com/en/java/javase/21/troubleshoot/troubleshooting-memory-leaks.html)
- Oracle — [`Thread.State`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.State.html)
- Oracle — [`Statement.setQueryTimeout`](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Statement.html)
- VisualVM — [Features](https://visualvm.github.io/features.html)
- Eclipse — [Memory Analyzer (MAT)](https://eclipse.dev/mat/)
- HikariCP — [Configuration](https://github.com/brettwooldridge/HikariCP#frequently-used)
- Spring Boot — [Actuator Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)

---

## Final rule

```text
Don't guess the bottleneck.
Measure it.
Don't stop at the symptom.
Trace it.
Don't change many things at once.
Verify one targeted fix.
```
