# Java Production Troubleshooting — Windows

## Scope

Practical guide for diagnosing Java applications in a real production/client environment.

Topics covered:

1. Production troubleshooting mindset
2. JVM process, CPU, memory, threads, and GC
3. Thread dumps
4. High CPU diagnosis

---

# 1. Production Troubleshooting Mindset

## Core idea

Do not start by guessing the bug.

Start with:

```text
Symptom
  ↓
Measure
  ↓
Collect evidence
  ↓
Find suspicious component
  ↓
Prove root cause
  ↓
Fix
  ↓
Verify
```

## Example

User says:

```text
Application is slow
```

Do not assume memory leak, CPU problem, or bad code.

Find out:

```text
Which API?
Which server?
When did it start?
CPU high?
Memory high?
GC abnormal?
Threads blocked?
DB/external API slow?
What changed recently?
```

## Symptom vs evidence vs root cause

**Symptom**

```text
/orders API takes 8 seconds
```

**Evidence**

```text
CPU = 25%
Heap = normal
Threads waiting for DB connection
```

**Root cause**

```text
DB connection pool exhausted
```

## Production rules

- Check what is abnormal before changing code.
- Compare with a known healthy state.
- Prefer trends over one snapshot.
- Collect evidence before restarting when practical.
- Change one important thing at a time.

### Important point

A final symptom can be caused by an earlier problem:

```text
Memory leak
  ↓
More GC
  ↓
CPU increases
  ↓
Requests slow down
```

---

# 2. JVM Process, CPU, Memory, Threads & GC

When a Java application is slow, first find which resource is abnormal.

```text
Slow application
   ↓
CPU?
Memory?
GC?
Threads?
DB / Network?
```

---

## 2.1 Find the Java process

### Command Prompt / PowerShell

```cmd
jps -l
```

Example:

```text
15432 ProductionDemo
```

`15432` is the JVM PID.

You can also use:

```powershell
Get-Process java
```

---

## 2.2 Check how the JVM was started

```cmd
jcmd 15432 VM.command_line
```

Useful for seeing the Java command and startup options.

---

## 2.3 Check OS-level CPU and memory

On Windows:

```text
Task Manager
  → Details
  → java.exe / javaw.exe
```

Check:

- CPU
- Memory

Important:

```text
OS process memory ≠ Java heap
```

A Java process also uses:

```text
Heap
Metaspace
Thread stacks
Code cache
Native/direct memory
JVM/native libraries
```

---

## 2.4 Check heap

```cmd
jcmd 15432 GC.heap_info
```

Basic idea:

```text
total = committed/available heap information
used  = currently used heap
```

High heap usage alone does **not** prove a memory leak.

---

## 2.5 Watch GC and heap behavior

```cmd
jstat -gcutil 15432 1000
```

`1000` = sample every 1 second.

Useful columns:

```text
E     Eden usage
O     Old generation usage
YGC   Young GC count
YGCT  Young GC time
FGC   Full GC count
FGCT  Full GC time
```

Look for:

- Very frequent GC
- Long GC time
- Old generation staying high
- Heap staying nearly full

---

## 2.6 Force GC — learning/testing only

```cmd
jcmd 15432 GC.run
```

Then check:

```cmd
jcmd 15432 GC.heap_info
```

Example:

```text
Before GC → 14 GB used
After GC  → 5 GB used
```

Many objects were collectible.

But:

```text
Before GC → 14 GB used
After GC  → 13.5 GB used
```

If this remains high and keeps growing, investigate object retention.

This still does **not** prove a leak by itself.

---

## 2.7 Check threads

```cmd
jcmd 15432 Thread.print -l
```

Look for states:

```text
RUNNABLE
BLOCKED
WAITING
TIMED_WAITING
```

A slow application can have low CPU because threads are waiting on:

- DB
- Network
- Locks
- Thread pools
- Connection pools

So:

```text
Low CPU ≠ healthy application
```

---

## 2.8 Simple decision tree

```text
Application is slow
        │
        ├── CPU high?
        │      ↓
        │   Find hot thread
        │
        ├── Memory high?
        │      ↓
        │   Check heap + GC
        │
        ├── GC abnormal?
        │      ↓
        │   Check allocation/retention
        │
        ├── Threads high/blocked?
        │      ↓
        │   Take thread dump
        │
        └── JVM looks normal?
               ↓
        Check DB / network / external services
```

---

# 3. Thread Dumps

## What is a thread dump?

A thread dump is a snapshot of what JVM threads are doing at that moment.

Use it for:

- Slow/hung application
- Blocked threads
- Deadlocks
- High CPU
- Thread pool problems

---

## 3.1 Take a thread dump

```cmd
jcmd 15432 Thread.print -l
```

Save it:

```cmd
jcmd 15432 Thread.print -l > thread-dump.txt
```

Alternative:

```cmd
jstack -l 15432 > thread-dump.txt
```

Use `jcmd` as the main tool to know first.

---

## 3.2 How to read a thread

Typical output:

```text
"blocked-1"

java.lang.Thread.State: BLOCKED (on object monitor)

    at ProductionDemo.lambda$main$2(ProductionDemo.java:32)
    - waiting to lock <0x...>
```

Read it as:

```text
Thread name
   ↓
State
   ↓
What it is waiting for
   ↓
Stack trace
   ↓
Source-code location
```

The stack trace is usually the most useful part.

---

## 3.3 Thread states

### RUNNABLE

The thread can run / is executing.

Important:

```text
RUNNABLE does not always mean it is currently using CPU.
```

### BLOCKED

The thread is trying to enter a synchronized section but another thread owns the monitor.

```text
Thread A owns LOCK
Thread B wants LOCK
       ↓
Thread B = BLOCKED
```

### WAITING

Waiting indefinitely for another event/thread.

Examples:

```java
Object.wait();
Thread.join();
LockSupport.park();
```

### TIMED_WAITING

Waiting with a timeout.

Examples:

```java
Thread.sleep(5000);
Object.wait(5000);
Thread.join(5000);
```

---

## 3.4 Important lock trap

```java
synchronized (LOCK) {
    Thread.sleep(300_000);
}
```

`Thread.sleep()` does **not** release the synchronized lock.

So:

```text
lock-holder
   ↓
holds LOCK + sleeps
   ↓
other threads become BLOCKED
```

---

## 3.5 Multiple thread dumps

One dump is often not enough.

Take several snapshots a few seconds apart:

```cmd
jcmd 15432 Thread.print -l > dump1.txt
```

Wait a few seconds, then:

```cmd
jcmd 15432 Thread.print -l > dump2.txt
```

Again:

```cmd
jcmd 15432 Thread.print -l > dump3.txt
```

If the same thread repeatedly shows the same stack, that is strong evidence that it is spending significant time there.

---

## 3.6 Detect a lock problem

Example:

```text
lock-holder
  → owns monitor <0x123456>

blocked-1
  → waiting for <0x123456>

blocked-2
  → waiting for <0x123456>
```

This gives a clear relationship:

```text
lock-holder
      ↓
owns LOCK
      ↑
blocked-1 / blocked-2
```

---

## 3.7 Deadlock

Typical pattern:

```text
Thread 1 owns Lock A
Thread 2 owns Lock B

Thread 1 waits for Lock B
Thread 2 waits for Lock A
```

Neither can continue.

`jcmd Thread.print -l` can report Java-level deadlock information when the JVM detects it.

---

## 3.8 Thread dump vs heap dump

```text
Thread dump → What are threads doing?
Heap dump   → What objects are using heap memory?
```

Thread dump is mainly for:

```text
CPU / hangs / blocking / deadlocks
```

Heap dump is mainly for:

```text
Memory / leaks / OutOfMemoryError / object retention
```

---

# 4. High CPU Diagnosis

The goal is to go from:

```text
CPU = 100%
```

to:

```text
Exact OS thread
   ↓
Exact Java thread
   ↓
Exact stack trace
   ↓
Actual cause
```

---

## 4.1 Demo program

Create `HighCpuDemo.java`:

```java
public class HighCpuDemo {

    public static void main(String[] args) throws Exception {

        Thread cpuThread = new Thread(() -> {
            while (true) {
                long result = 0;

                for (int i = 0; i < 1_000_000; i++) {
                    result += (long) i * i;
                }
            }
        }, "cpu-heavy-thread");

        Thread normalThread = new Thread(() -> {
            while (true) {
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }
            }
        }, "normal-thread");

        cpuThread.start();
        normalThread.start();

        Thread.currentThread().join();
    }
}
```

Compile:

```cmd
javac HighCpuDemo.java
```

Run:

```cmd
java HighCpuDemo
```

Find PID:

```cmd
jps -l
```

---

## 4.2 Find the hot thread on Windows

Use:

```text
Task Manager
  → Details
  → java.exe
```

This confirms that Java is consuming CPU.

For exact thread-level investigation on Windows, use a thread-aware process tool such as **Process Explorer**, or use JVM-level profiling tools such as **JFR/VisualVM**.

The classic `top -H` method is Linux-specific and is not a Windows command.

---

## 4.3 JVM-level investigation

Take a thread dump:

```cmd
jcmd <PID> Thread.print -l > thread-dump.txt
```

Find:

```text
"cpu-heavy-thread"
```

Example:

```text
"cpu-heavy-thread"

java.lang.Thread.State: RUNNABLE

    at HighCpuDemo.lambda$main$0(HighCpuDemo.java:8)
    at java.lang.Thread.run(...)
```

Now the chain is:

```text
High CPU
   ↓
CPU-heavy Java thread
   ↓
RUNNABLE
   ↓
HighCpuDemo.java:8
   ↓
Continuous calculation loop
```

---

## 4.4 High CPU does not always mean an infinite loop

Possible causes:

- Infinite/unbounded loop
- Heavy calculation
- Serialization/deserialization
- Compression
- Encryption
- Regex processing
- Excessive logging
- Huge object allocation causing heavy GC
- Too many runnable threads

Always inspect the thread stack and JVM behavior.

---

## 4.5 High CPU caused by GC

Possible chain:

```text
Huge object allocation
      ↓
Frequent GC
      ↓
GC consumes CPU
      ↓
Application becomes slow
```

So:

```text
High CPU ≠ always business-code CPU
```

Check GC when CPU is high.

---

## 4.6 Multiple CPU thread dumps

Take several dumps:

```cmd
jcmd <PID> Thread.print -l > dump1.txt
```

Then repeat after a few seconds:

```cmd
jcmd <PID> Thread.print -l > dump2.txt
jcmd <PID> Thread.print -l > dump3.txt
```

If the same thread remains on the same application stack, it is strong evidence that the thread is spending significant CPU there.

If stacks change frequently, deeper profiling may be needed.

---

# 5. Real Production Workflow

## Case A — CPU high

```text
Java CPU high
   ↓
Confirm java.exe is responsible
   ↓
Identify hot thread
   ↓
Take thread dumps
   ↓
Check RUNNABLE threads
   ↓
Read stack traces
   ↓
Check whether it is application code or GC/JVM work
```

---

## Case B — Memory high

```text
Java memory high
   ↓
Check OS memory
   ↓
Check JVM heap
   ↓
Check GC behavior
   ↓
Compare before/after GC
   ↓
If retention looks abnormal → heap dump
```

---

## Case C — Low CPU but application is slow

```text
CPU low
   ↓
Check thread states
   ↓
Look for BLOCKED / WAITING
   ↓
Check DB / network / connection pools / locks
```

---

# 6. Commands to Know

```cmd
jps -l
```
Find Java processes.

```cmd
jcmd <PID> VM.command_line
```
Check JVM startup information.

```cmd
jcmd <PID> GC.heap_info
```
Check heap information.

```cmd
jstat -gcutil <PID> 1000
```
Watch GC behavior.

```cmd
jcmd <PID> Thread.print -l
```
Print thread dump with lock information.

```cmd
jcmd <PID> Thread.print -l > dump.txt
```
Save thread dump to a file.

```cmd
jcmd <PID> GC.run
```
Request GC; mainly useful for controlled testing/diagnosis.

```cmd
jstack -l <PID>
```
Alternative thread-dump command.

---

# 7. Interview Traps

### High CPU = infinite loop?

No. GC and heavy computation can also cause it.

### High heap = memory leak?

No. Check post-GC usage and object retention.

### Low CPU = JVM is healthy?

No. Threads may be blocked or waiting on DB/network/locks.

### RUNNABLE = definitely using CPU?

No.

### `sleep()` releases a synchronized lock?

No.

### One thread dump proves the root cause?

Not always. Multiple dumps and profiling can provide stronger evidence.

### OS process memory = Java heap?

No.

---

# 8. Core Mental Model

Memorize this:

```text
Production issue
      ↓
What is the symptom?
      ↓
What resource is abnormal?
      ↓
Which process/thread/component is responsible?
      ↓
What evidence proves it?
      ↓
What changed?
      ↓
Fix
      ↓
Verify
```

For high CPU:

```text
High CPU
   ↓
Find Java process
   ↓
Find hot thread
   ↓
Thread dump
   ↓
Stack trace
   ↓
Root cause
```

For memory:

```text
High memory
   ↓
Heap + GC
   ↓
Retention
   ↓
Heap dump
   ↓
Find retaining objects
```
