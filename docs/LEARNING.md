# Learning notes: realtime-scheduler

A preemptive fixed-priority scheduling simulator in C++, written in November 2020 for the Embedded Real-Time Systems course of the Centrale Nantes Master in Control and Robotics (the [report](report_erwin_lejeune_sched.pdf) is in this folder).
You enter tasks, pick Rate Monotonic or Deadline Monotonic, and it builds the schedule over one hyperperiod, counts deadline misses and plots a Gantt chart.
After reading this you can explain RM, DM, the Liu & Layland test and why this simulator really is preemptive.

## A real run

Built with CMake and run with the same task set as [gantt-trampoline](https://github.com/guilyx/gantt-trampoline): `t1 (C=2, T=6, D=6)`, `t2 (C=2, T=8, D=8)`, `t3 (C=1, T=8, D=2)`, offsets 0.
Inputs were piped on stdin, so the answers are not echoed (line breaks were added after the prompts).

![rt_sched terminal output for rate monotonic: t3 misses 3 deadlines, first one at t=2](learning/rm-terminal.png)

`src/gantt.py` on the schedule files the program wrote:

| `rm`: `t3` has the lowest priority and misses every deadline | `dm`: `t3` first, no misses; `t2` is preempted at t=18 |
| :---: | :---: |
| ![Rate monotonic Gantt chart](learning/rm-gantt.png) | ![Deadline monotonic Gantt chart](learning/dm-gantt.png) |

## Concept map

```mermaid
flowchart LR
  T["Task<br/>O, C, T, D"] --> TS["TaskSet<br/>hyperperiod = lcm(T)"]
  TS --> N{"U = Σ C/T ≤ 1 ?<br/>necessary"}
  N --> RM["RateMonotonic<br/>priority by T<br/>U ≤ n(2^(1/n) − 1)"]
  N --> DM["DeadlineMonotonic<br/>priority by D<br/>Σ C/D ≤ n(2^(1/n) − 1)"]
  RM --> TT["compute_time_table<br/>fill free ticks, highest priority first"]
  DM --> TT
  TT --> ST["Statistics<br/>misses, response, wait"]
  TT --> G["data/name → gantt.py"]
```

- **Task model**: [`include/Task.h`](../include/Task.h), [`src/Task.cpp`](../src/Task.cpp). Utilisation `C/T` and density `C/D` are computed in the constructor.
- **Hyperperiod** (lcm of the periods): `compute_hyper_period`, [`src/TaskSet.cpp` L42-53](../src/TaskSet.cpp#L42-L53), and `findlcm` in [`include/Helpers.h`](../include/Helpers.h).
- **Necessary test** `U ≤ 1`: [`src/TaskSet.cpp` L96-105](../src/TaskSet.cpp#L96-L105).
- **Priority assignment and sufficient tests**: [`src/RateMonotonic.cpp`](../src/RateMonotonic.cpp), [`src/DeadlineMonotonic.cpp`](../src/DeadlineMonotonic.cpp), sorters in `Helpers.h`.
- **Building the schedule**: `compute_time_table`, [`src/TaskSet.cpp` L169-236](../src/TaskSet.cpp#L169-L236).
- **The menu state machine**: [`src/main.cpp`](../src/main.cpp).
- **Plotting**: [`src/gantt.py`](../src/gantt.py), called through `system()` from `plot_gantt_from_python`.

## Flashcards

<details>
<summary><b>Q:</b> What are O, C, T and D, and which ones does each policy look at?</summary>

**A:** Offset (first release), computation time (WCET), period, relative deadline.
RM sorts by `T`, DM by `D` (`rateMonotonicSorter`, `deadlineMonotonicSorter` in `Helpers.h`). Neither looks at `C`: priorities are fixed before anything runs.
</details>

<details>
<summary><b>Q:</b> Why simulate exactly one hyperperiod?</summary>

**A:** With synchronous releases (all offsets 0), the release pattern repeats every `lcm(Tᵢ)`. If no deadline is missed in the first hyperperiod, none ever will be.
With offsets you need a longer window (a classic bound is `max(Oᵢ) + 2·H`). This simulator always uses one `H`.
</details>

<details>
<summary><b>Q:</b> Is <code>compute_time_table</code> preemptive? It never "interrupts" anything.</summary>

**A:** Yes, in effect. Tasks are placed from highest to lowest priority, and each unit of a job takes the next free tick after its release (the `while (m_time_table[elem+j] != "")` loop, [L191](../src/TaskSet.cpp#L191)).
A lower-priority job therefore fills the gaps around higher-priority work and gets split. That is exactly what preemption produces.
See `t2` in the DM chart: it runs at 17, gives way to `t1` at 18-19, finishes at 20.
</details>

<details>
<summary><b>Q:</b> The run above passes the RM test (U ≈ 0.708 ≤ 0.780) but <code>t3</code> misses 3 deadlines. Contradiction?</summary>

**A:** No. Liu & Layland assumes `D = T`, and `t3` has `D = 2 < T = 8`.
RM gives `t3` the lowest priority, so it waits behind `t1` and `t2`: response time 5, deadline 2.
`compute_sufficient_condition` cannot know this because it only sees `n` and `U` ([`src/RateMonotonic.cpp`](../src/RateMonotonic.cpp)).
</details>

<details>
<summary><b>Q:</b> What does the DM "sufficient condition" in this code test, and why does the run ask "Do you still want to try"?</summary>

**A:** It reuses the Liu & Layland bound on density: `Σ Cᵢ/Dᵢ ≤ n(2^(1/n) − 1)`.
Here density is `2/6 + 2/8 + 1/2 ≈ 1.08`, so the test fails, but the schedule has no misses.
That is what "sufficient, not necessary" means. Response-time analysis would have answered exactly (exercise 3). The prompt also says "with RMS" where it means DMS.
</details>

<details>
<summary><b>Q:</b> Why does the terminal say <code>t3</code>'s average response is 4.00 when the jobs take 5, 3 and 5?</summary>

**A:** `std::accumulate(..., 0)` sums as `int`, and dividing by `size()` (an unsigned integer) is integer division: 13 / 3 = 4 ([L228-232](../src/TaskSet.cpp#L228-L232)).
Pass `0.0` as the initial value. The 2.00 for `t2` under RM is really 8/3 ≈ 2.67.
</details>

<details>
<summary><b>Q:</b> Spot the bug in the absolute deadline of job <code>p</code>.</summary>

**A:** `(p+1)*D + O` ([L177](../src/TaskSet.cpp#L177)). It should be `p*T + D + O`.
Misses are still counted correctly, because they compare the relative response time with `D`. Only "Time of first missed deadline" uses the wrong formula, and only when `D ≠ T`.
</details>

<details>
<summary><b>Q:</b> <code>std::map&lt;const char*, Task&gt;</code>: what does the map compare, and what breaks?</summary>

**A:** Pointer addresses, not the text. Two equal names in different buffers are different keys, and the order is memory order.
So `remove_task` with a freshly typed name will not find the task. Even before that, `main` reads it into `char* rm_tname;`, an uninitialised pointer ([`src/main.cpp` L70](../src/main.cpp#L70)), which is undefined behaviour.
Use `std::map<std::string, Task>`.
</details>

<details>
<summary><b>Q:</b> <code>m_time_table[elem+j] != ""</code> compares <code>const char*</code>. Why does it work at all?</summary>

**A:** It compares addresses. The table is filled with the literal `""` in the same file, and compilers usually merge identical literals, so the pointers match.
The standard does not promise this. Store task indices (`-1` for idle) or `std::string` instead.
</details>

<details>
<summary><b>Q:</b> The header declares <code>Task(name, offset, period, computation, deadline)</code>. Is the input order in <code>main</code> wrong?</summary>

**A:** No. The definition in `Task.cpp` is `(name, offset, computation, period, deadline)`, and `main` passes `wcet, period` in that order ([`src/main.cpp` L43](../src/main.cpp#L43)).
Only the parameter names in the header are swapped. C++ ignores names in declarations, so it compiles and runs, but the next reader is misled.
</details>

<details>
<summary><b>Q:</b> EDF is in the menu. What would it change for this task set?</summary>

**A:** It prints "Scheduler not supported yet" ([L147-149](../src/TaskSet.cpp#L147-L149)).
EDF picks the ready job with the earliest absolute deadline at every tick, so priorities change at run time and the fill-by-priority trick no longer works. You need a tick-by-tick loop.
EDF is optimal on one CPU. With `D < T`, check it with processor-demand analysis rather than `U ≤ 1`.
</details>

<details>
<summary><b>Q:</b> Interview: compute the response time of <code>t2</code> under DM by hand.</summary>

**A:** DM order: `t3` (D=2), `t1` (D=6), `t2` (D=8). `R = C₂ + ⌈R/T₃⌉C₃ + ⌈R/T₁⌉C₁`.
R = 2 → 2 + 1 + 2 = 5 → 2 + ⌈5/8⌉·1 + ⌈5/6⌉·2 = 5. Fixed point 5 ≤ 8, schedulable.
The DM chart agrees: the first `t2` job ends at t=5.
</details>

<details>
<summary><b>Q:</b> Interview: priority inversion. What is it and how do RTOSes fix it?</summary>

**A:** A high-priority task waits for a lock held by a low-priority task, and a medium-priority task runs in between and delays both (Mars Pathfinder, 1997).
Fixes: priority inheritance (the holder temporarily gets the waiter's priority) or a priority ceiling (it gets the resource's ceiling as soon as it locks).
This simulator has no shared resources, so it cannot show it. Exercise 5 adds them.
</details>

## Try it yourself

1. **Exact averages.** Make the statistics use floating-point division.
   <details><summary>Hint</summary><code>std::accumulate(v.begin(), v.end(), 0.0) / v.size()</code>.</details>
2. **Read tasks from a file** so a scenario can be replayed (`data/` is git-ignored and empty, so the README's `data/hello` never existed).
   <details><summary>Hint</summary>One task per line, <code>name O C T D</code>. Keep the interactive menu as a fallback.</details>
3. **Response-time analysis.** Replace the sufficient tests with RTA and print each task's worst-case response time.
   <details><summary>Hint</summary>Iterate <code>R = C + Σ ceil(R/Tj)·Cj</code> over higher-priority tasks until R stops changing or exceeds D.</details>
4. **EDF.** Implement it as a tick-by-tick loop and compare the misses with DM on a set where `U ≤ 1` but DM fails.
   <details><summary>Hint</summary>Keep a list of active jobs with their absolute deadlines. Each tick, run the one with the smallest deadline.</details>
5. **Shared resources.** Add critical sections and show priority inversion, then the priority ceiling fix.
   <details><summary>Hint</summary>A job blocked on a held resource stays ready but can't run. Ceiling = highest priority of any user of the resource.</details>

## Go deeper

- C. L. Liu and J. W. Layland, *Scheduling Algorithms for Multiprogramming in a Hard-Real-Time Environment*, JACM 20(1), 1973.
- J. Y.-T. Leung and J. Whitehead, *On the Complexity of Fixed-Priority Scheduling of Periodic, Real-Time Tasks*, Performance Evaluation 2(4), 1982.
- N. Audsley, A. Burns, M. Richardson, K. Tindell, A. Wellings, *Applying New Scheduling Theory to Static Priority Pre-emptive Scheduling*, Software Engineering Journal 8(5), 1993.
- L. Sha, R. Rajkumar, J. Lehoczky, *Priority Inheritance Protocols: An Approach to Real-Time Synchronization*, IEEE Trans. Computers 39(9), 1990.
- G. Buttazzo, *Hard Real-Time Computing Systems*, Springer, chapters 4 (fixed and dynamic priorities) and 7 (resource access protocols).
