---
description: What the site does when a request takes too long, the server is busy, or the quantum service is down, plus the known gaps in the site.
sources:
  - Redux:Interfaces/ComputeLimits.cs
  - Redux:Interfaces/ComputeJobs.cs
  - Redux:Interfaces/ComputePrecheck.cs
  - Redux:Interfaces/SolverUnavailableException.cs
  - Redux_GUI:components/pageblocks/SolveRowReact.js
  - Redux_GUI:components/redux/index.js
  - Redux_GUI:components/redux/busyRetry.js
  - Redux_GUI:components/share/**
---

# Limits and known issues

This page lists what Redux stops, what it refuses, and what doesn't work yet, with the message you
see for each.

!!! info "Limits and sharing updated for `Redux@d5c53c3e` and `Redux_GUI@ffd8852` on 2026-12-23"

    The rest was checked by running `Redux@408f18b` and `Redux_GUI@a056f6c` on 2026-11-07. The live
    site at [redux.isu.edu][redux-site] is updated from the code from time to time. Where it
    behaves differently today, a box says so.

## A request takes too long

A solve, verify, or reduce stops after **30 seconds**, and a drawing after **10 seconds**. Hard
problems on large instances reach that quickly, because the work can double with every item
you add.

**What you see:** the **Solve** row shows *"The solve ran past the 30-second time limit, so it
was stopped."* and a suggestion. The suggestion usually names faster solvers for the same
problem, such as *Carraghan–Pardalos* or *Chiba–Nishizeki* for Clique. It appears after
*Try:* and itself starts with "Try", so it reads *Try: Try a smaller instance…*.

**What to do:** use a smaller instance, or pick one of the suggested solvers in **Select
Solver**.

The **Visualize** row behaves differently. A search stopped by the limit is still drawn, up to
the point where it stopped.

## An instance is too large to start

Before a solve starts, Redux estimates the work from the solver's growth rate and the size of your
instance. If the estimate is more than 100 times what fits in the time limit, the solve isn't
started.

**What you see:** a message right away, such as *"The Clique Brute Force solver would need about
1.1 × 10^23 steps for this instance, but only about 3 × 10^10 fit in the 30-second time limit, so
the solve was not started."*

**What to do:** the same as for a request that takes too long. Use a smaller instance, or pick one
of the suggested solvers.

A computation that needs more than 512 MB of memory is also stopped, and says so.

## The server is busy

Only a limited number of computations run at once. When all of those slots are full, a new request
isn't started. The website waits a few seconds and asks again by itself, up to three times.

**What you see:** if the server is still busy after that, *"The Redux server is busy with other
requests."*

**What to do:** wait a few seconds, then select the button again.

## The quantum service is down

Quantum solvers, such as *Deutsch's Algorithm*, Grover's search for SAT, and Shor's algorithm
for Prime Factorization, run on a separate quantum service. If Redux can't reach it, the solve
fails, and every other solver still works.

**What you see:** for example *"Deutsch's Algorithm couldn't get an answer from the quantum
service, so Deutsch wasn't solved."*, then a suggestion of a classical solver for the same
problem.

**What to do:** choose the suggested classical solver, or try again later. The quantum circuit
pictures still draw.

## An instance can't be read

For 3SAT, Clique, Vertex Cover, Graph Coloring, and Feedback Arc Set, the instance box itself
warns you with **Incorrect Format**. For other problems, **Solve** shows the reason the instance
couldn't be read, such as *Braces not matched*, in place of an answer.

[Write an instance](instances.md) has examples and common mistakes.

## Known gaps in the site

| Gap | Details |
| --- | --- |
| **Phones** | On narrow screens the tabs at the top disappear and the rows run off the right edge. Use a computer or a tablet. |
| **Shared links on the live site** | As of 2026-12-23, opening a shared link on redux.isu.edu restores only the problem. The current code restores the whole view, once the live site is updated. See [Share](workbench.md#share). |
| **Very large shared views** | A view too big for a normal link can't be shared yet, because the API can't save it. See [Share](workbench.md#share). |
| **Step captions** | For some problems the API describes each step of a search in a sentence, but the website doesn't show these yet. |
| **Problems with no picture** | Some problems have no visualization. The **Visualize** row says *No renderable visualization for this problem*. |

To report something that isn't on this list, open an issue on [Redux][repo-redux] or
[Redux_GUI][repo-gui], or ask on the [Discord][redux-discord].

## Related

- [API errors](../reference/errors.md) gives the technical detail behind each message, for
  programs that call the API.
