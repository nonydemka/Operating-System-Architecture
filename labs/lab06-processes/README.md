# Lab 6 -- Live processes and memory pressure

Pair: <Surname> / <Partner>  Driver first half: <Surname>
Machine: host laptop, guests `osarch-win11` (Task Manager, Process Explorer) + `osarch-ubuntu` (htop, stress-ng)
Date: 13.12.2026

## Part 1 -- One process, three tools

**Process chosen: `sshd`, the OpenSSH server.** The guide recommends a program that runs
on both guests. VBoxService needs Guest Additions, which the Windows guest does not have,
and installing Python only for this would add a process nobody uses. `sshd` already runs
on both: on Ubuntu as `ssh.service`, on Windows as the `sshd` service I installed for
Lab 11. It is also the process every command in this lab came through, so I know what
its children are. On both sides I looked at the **listener** -- the long-running parent,
not the per-session copies.

| | Task Manager (Windows) | Process Explorer (Windows) | htop / ps (Ubuntu) |
|---|---|---|---|
| PID | 5508 | 5508 | 1070 |
| Parent (name and PID) | -- (not shown) | `services.exe` (808): one level up in the tree; Properties -> Image "Parent" | 1, `systemd` (PPID column) |
| "Memory" as shown by default | Memory (active private working set) 836 K | Private Bytes 2,424 K and Working Set 8,776 K | RES 3656 K, MEM% 0.2 |
| Private memory | Memory (private working set) 836 K; Commit size 2,424 K | WS Private 308 K; Private Bytes 2,424 K | no column; `RssAnon` 196 kB in `/proc/1070/status` |
| Working set / RES | Working set (memory) 9,344 K | Working Set 8,776 K | RES 3656 K (of it `RssFile` 3460 kB) |
| Virtual size | not offered | Virtual Size column (about 2.15 TB for ordinary 64-bit processes; removed from the screenshot to fit 1024 px) | VIRT 12024 K |
| Handles / file descriptors | 129 | 129, listed one by one in the lower pane | 5 (`ls /proc/1070/fd`) |
| Threads | 2 | 2 | 1 (NLWP) |

Windows numbers from the command line at the same moment
([evidence/process-sshd-windows.txt](evidence/process-sshd-windows.txt)): parent PID 808 =
`services.exe`, WorkingSet 9568256, WorkingSetPrivate 856064, PrivateBytes 2482176,
VirtualBytes 2203389382656, 130 handles, 2 threads. Linux:
[evidence/process-sshd-linux.txt](evidence/process-sshd-linux.txt).

### Where the tools disagree, and why

**The default "Memory" is the smallest number on the screen.** Task Manager shows 836 K
for `sshd.exe`, while its own Working set column says 9,344 K -- eleven times more. The
default column counts only pages that belong to `sshd` alone. The other ~8.5 MB are pages of
DLLs (`ntdll`, `kernel32`, the crypto libraries) shared with every other process that loaded
them; they are in its working set, but closing `sshd` would not free them.

**htop's RES is mostly not sshd's memory either.** RES 3656 K looks like "sshd uses 3.6 MB",
but `/proc/1070/status` splits it: `RssFile` 3460 kB (the program and shared libraries,
mapped from disk) and `RssAnon` 196 kB (memory only this process wrote). It is the same
effect as on Windows, with different names: htop's RES ~ Task Manager's Working set, and the
"really mine" part has no column in htop at all.

**Commit size is not the working set.** Commit size (2,424 K) ~ PrivateBytes (2,482,176 bytes):
private memory Windows has *promised* to back with RAM or page file, whether or not it is in
RAM now. Private working set (836 K) is the part of it that is in RAM right now. htop has no
column for commit; the closest Linux idea is `Committed_AS` in `/proc/meminfo`, system-wide only.

**Virtual size is not memory in use.** Windows reports 2,203,389,382,656 bytes -- about
2 TB -- for a process with a 9 MB working set. That is reserved address space (64-bit
processes reserve large ranges, e.g. for Control Flow Guard), not memory. Linux VIRT is
12 MB for the same kind of program. Task Manager does not even offer the column.

**Handles 129 vs file descriptors 5.** A Windows handle is a reference to *any* kernel
object -- files, but also events, registry keys, threads, the service control connection.
A Linux fd is only something you can read or write: here `/dev/null` and four sockets
(the listening ports and the journal). The two counts are not comparable.

**The numbers move.** At 00:57 `sshd.exe` had 3 threads and 132 handles, at 01:01 (the
screenshot) 2 and 129, at 01:02 2 and 130. The private working set moved most: Task Manager showed
836 K at 01:01; Process Explorer's WS Private -- the same quantity under another name -- showed
308 K at 01:14 and 548 K a few seconds later, after I opened the Properties window. Windows
trims an idle service's working set and the pages come back when something touches it,
while Private Bytes stayed at 2,424 K the whole time. That is why the three tools have to be read
at the same moment.

## Part 2 -- Memory pressure (Ubuntu guest)

Snapshot `before-lab6` first (VM powered off -- see below), then the guide's three steps,
each 60 s with `stress-ng --vm 2`, while a recorder logged `free -h` every 5 s and
`vmstat -t 2`. The guest has 2 GiB RAM and a 2 GiB swap file.
Full run: [evidence/stress-ng-run.txt](evidence/stress-ng-run.txt).

| Moment | Mem used | Available | Swap used | What it looked like |
|---|---|---|---|---|
| Before ([screenshot](evidence/stress-0-before.png)) | 246 Mi | 1.7 Gi | 57 Mi | idle |
| 70 % ([screenshot](evidence/stress-1-70pct.png)) | 1.5-1.6 Gi | 268-421 Mi | 57 Mi | no swapping, run queue 5 |
| 90 % ([screenshot](evidence/stress-2-90pct.png)) | 1.8-1.9 Gi | 33-116 Mi | 95 Mi | first swap-in, `wa` up to 29 % |
| 120 % ([1](evidence/stress-3-120pct.png), [2](evidence/stress-4-120pct-swapping.png)) | 1.9 Gi | 1-37 Mi | up to 715 Mi | swap out up to 357,032 KiB/s, `wa` up to 27 % |
| After ([screenshot](evidence/stress-5-after.png)) | 267 Mi | 1.6 Gi | 62 Mi | back to idle within seconds |

**What happened:** 70 % fit in RAM. At 90 % the free memory was gone and the kernel
started taking memory from the page cache and moving pages to swap. At 120 % it was
swapping hard -- hundreds of MB per second -- and the CPU spent up to a quarter of its time
waiting for the disk. **Nothing was killed**: `journalctl -k` has 0 OOM lines for the run.
`stress-ng`'s percentage is of the *available* memory, shared by the two workers, and the
2 GiB swap file was big enough to absorb the overflow.

**So I also took it past swap.** Before the guide, I had run a small Python script that
writes 50 MiB every 0.3 s and never frees it
([evidence/memory-pressure.txt](evidence/memory-pressure.txt)). It reached 3700 MiB --
RAM full, swap full (`Free swap = 4kB`) -- and the kernel's OOM killer killed it:

```
python3 invoked oom-killer: gfp_mask=0x140dca(GFP_HIGHUSER_MOVABLE|__GFP_COMP|__GFP_ZERO), order=0, oom_score_adj=0
Out of memory: Killed process 5697 (python3) total-vm:3858292kB, anon-rss:1771136kB, file-rss:2176kB, shmem-rss:0kB, UID:1000 pgtables:7556kB oom_score_adj:0
```

([evidence/kernel-log-extract.txt](evidence/kernel-log-extract.txt)). It picked `python3`
because it had by far the most anonymous memory; `sshd` has `oom_score_adj -1000` and is
never chosen, so the SSH session I was watching from survived. During the run an `ssh`
round trip went from ~0.5 s to 2.2 s.

### Same class of event on Windows

```powershell
Get-WinEvent -FilterHashtable @{LogName="System"; ProviderName="Microsoft-Windows-Resource-Exhaustion-Detector"; Id=2004}
```

```
TimeCreated : 12/12/2026 11:43:11 PM
Id          : 2004
Message     : Windows successfully diagnosed a low virtual memory condition. The following
              programs consumed the most virtual memory: pwsh.exe (5916) consumed 10301886464
              bytes, MsMpEng.exe (4484) consumed 298860544 bytes, and powershell.exe (9928)
              consumed 153075712 bytes.
```

([evidence/windows-event-2004.txt](evidence/windows-event-2004.txt)). The event came from a
test I started and then cancelled: a script that reserved commit charge in 256 MB steps
without touching the pages. It had already reached 10.3 GB -- on a guest with 4 GiB of RAM,
because Windows grew the page file -- when Windows logged the event. **The difference from
Linux:** Windows did not kill anything. It wrote a warning naming the three biggest
consumers and let new allocations fail. Linux, with no room left, chose a process and
killed it.

## What did not work the first time

**The live snapshot hung the VM.** `VBoxManage snapshot ... take before-lab6 --live` stopped
at "Saving state": the `.sav` file stayed at 0 bytes for 25 minutes, the guest stopped
answering SSH, and `controlvm poweroff` hung too. VirtualBox on this laptop runs on top of
Hyper-V, and saving a running VM's memory did not finish. I had to end the VM's processes
(like pulling the plug), and then took the snapshot with the VM powered off, which took
seconds. Snapshots of a running VM are off the table on this host.

**The first stress-ng run had the right numbers but the wrong screenshots.** I started it
with `ssh host 'nohup ./run.sh &'`, and the ssh command did not return until the run was
over, so my screenshots were taken after the test. Run 2 fixed that (`ssh -f`, `setsid`),
but the window was narrow and `free -h` wrapped. Run 3, with a compact view that redraws in
one go, is the one in the screenshots; all three runs gave the same picture.

**htop ignored my column settings.** I wrote a `fields=` line into `htoprc` to add PPID and
the thread count; htop 3.3 kept the default columns. Since 3.x the columns are read from the
`screen:Main=PID PPID USER ...` line, by name. With that line PPID and NLWP appeared.

**Task Manager without a mouse.** The Windows guest has no Guest Additions, so I could only
send keys. My first ticks in "Select columns" did not stick: three never registered, and
Space followed by Enter on a checkbox toggled two of them back off. Sending each key as one press-and-release, then
checking a screenshot after every tick, worked.

**Process Explorer did not fit the screen.** After adding WS Private, Handles and Threads the
new columns were off the right edge of the 1024 x 768 guest screen, and without a mouse I
could not drag them narrower. I removed Description, Company Name, CPU and Virtual Size
(the virtual size is in the command-line file) until the guide's columns fitted. Pressing Esc
to close a pop-up also closed Process Explorer itself once.

**stress-ng at 120 % did not reach the OOM killer.** I expected 120 % to run out of memory,
but swap took it. The kill in this report comes from the Python script, which keeps every
page it allocates.

## Evidence

- [x] [evidence/task-manager.png](evidence/task-manager.png) -- `sshd.exe`, Details tab, the guide's columns
- [x] [evidence/process-explorer.png](evidence/process-explorer.png) -- `sshd.exe` in the tree, guide's columns, Handles pane; [evidence/process-explorer-image.png](evidence/process-explorer-image.png) -- Properties, Image tab: parent, command line, CFG enabled
- [x] [evidence/htop.png](evidence/htop.png) -- the `sshd` tree with PPID, VIRT, RES, SHR, NLWP
- [x] [evidence/process-sshd-windows.txt](evidence/process-sshd-windows.txt), [evidence/process-sshd-linux.txt](evidence/process-sshd-linux.txt) -- exact numbers
- [x] [evidence/stress-ng-run.txt](evidence/stress-ng-run.txt) and `stress-0` ... `stress-5` screenshots -- before, 70 / 90 / 120 %, after
- [x] [evidence/memory-pressure.txt](evidence/memory-pressure.txt) -- `free -h` before, during, after the OOM kill
- [x] [evidence/kernel-log-extract.txt](evidence/kernel-log-extract.txt)
- [x] [evidence/windows-event-2004.txt](evidence/windows-event-2004.txt)
