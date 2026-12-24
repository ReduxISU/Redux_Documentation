---
description: Every error code the Redux API returns, what causes it, and what to do about it.
sources:
  - Redux:AdditionalControllers/ProblemProvider.cs
  - Redux:Interfaces/ComputeLimits.cs
  - Redux:Interfaces/ComputeJobs.cs
  - Redux:Interfaces/ComputePrecheck.cs
  - Redux:Interfaces/RequestBodyLimit.cs
  - Redux:Interfaces/SolveWorkerPool.cs
  - Redux:Interfaces/SolverUnavailableException.cs
  - Redux:Interfaces/ParseExceptions.cs
  - Redux:appsettings.json
---

# API errors

This page lists every error the [Redux API](api.md) returns on purpose: its HTTP status, its
`error` code, when it happens, and what to try instead.

!!! info "Verified against `Redux@408f18b` on 2026-11-07"

    Each example body below was produced by a running `ghcr.io/reduxisu/redux:408f18b` image.
    Long `expected` strings are shortened with `…`.

    The [Limits](#limits) section and `worker_failed` were updated for `Redux@d5c53c3e` on
    2026-12-23. The new examples there come from a running copy of it, except `worker_failed`, which is
    written from the code.

## The shape of an error

Every Redux error is a JSON object with an `error` field. That field is a stable code that a
program can match on. The other fields add context.

```json
{"error": "unknown_solver", "received": "nope"}
```

The newer errors, for limits and unavailable services, follow one fuller shape:

| Field | What it holds |
| --- | --- |
| `error` | The stable code. |
| `message` | One plain sentence saying what happened, fit to show a user. |
| `detail` | The technical reason. |
| `hint` | What to try next. |
| `options` | When there is one, a list of names that would work instead, such as other solvers. |

## Summary

| Code | Status | Means |
| --- | --- | --- |
| [`unknown_solver`](#unknown_solver) | 400 | No solver has that name. |
| [`unknown_visualization`](#unknown_visualization) | 400 | No visualization has that name. |
| [`unknown_reduction`](#unknown_reduction) | 400 | No reduction has that name. |
| [`unknown_interface`](#unknown_interface) | 400 | `info` was asked about a name that doesn't exist. |
| [`unknown_format`](#unknown_format) | 400 | `visualize` was given a `format` other than `list` or `frames`. |
| [`solver_mismatch`](#solver_mismatch) | 400 | The solver and the visualization are for different problems. |
| [`no_verifier`](#no_verifier) | 400 | The problem has only a placeholder verifier. |
| [`no_backward_map`](#no_backward_map) | 400 | The reduction can't map an answer back. |
| [`no_reductions_provided`](#no_reductions_provided) | 400 | `visualizeReduction` got an empty chain. |
| [`instance_parse_error`](#instance_parse_error) | 400 | The instance isn't written the way the problem expects. |
| [`certificate_parse_error`](#certificate_parse_error) | 400 | The certificate isn't written the way the problem expects. |
| [`reduction_input_parse_error`](#reduction_input_parse_error) | 400 | The instance or answer given to a reduction couldn't be read. |
| [`reduction_too_large`](#reduction_too_large) | 400 | The reduced instance would need numbers too large for the target problem. |
| [`exact_search_limit_exceeded`](#exact_search_limit_exceeded) | 400 | The instance is too large for an exact solver. |
| [`request_too_large`](#request_too_large) | 413 | The request body is over the size limit. |
| [`too_large`](#too_large) | 422 | The solve would take far too long, so it wasn't started. |
| [`time_limit`](#time_limit) | 422 | The work ran past the time limit and was stopped. |
| [`memory_limit`](#memory_limit) | 422 | The work needed more memory than its limit and was stopped. |
| [`server_busy`](#server_busy) | 429 | Too many jobs are running right now. |
| [`worker_failed`](#worker_failed) | 500 | The process doing the work stopped unexpectedly. |
| [`solver_unavailable`](#solver_unavailable) | 503 | A quantum solver couldn't reach the quantum service. |

## A name that doesn't exist

Names are matched without regard to case. To list the names that do exist, use the
[discovery routes](api.md#discovery).

### `unknown_solver` {#unknown_solver}

`solve?solver=` or `visualize?solver=` named no solver.

```json
{"error": "unknown_solver", "received": "nope"}
```

### `unknown_visualization` {#unknown_visualization}

`visualize?visualization=` named no visualization.

```json
{"error": "unknown_visualization", "received": "nope"}
```

### `unknown_reduction` {#unknown_reduction}

A `reduction=` parameter named no reduction. In `visualizeReduction`, `received` is the first
name in the chain that doesn't exist.

```json
{"error": "unknown_reduction", "received": "nope"}
```

### `unknown_interface` {#unknown_interface}

`info?interface=` named nothing: no problem, solver, verifier, visualization, or reduction.

```json
{"error": "unknown_interface", "received": "nope"}
```

## A request this route can't serve

### `unknown_format` {#unknown_format}

`visualize?format=` was something other than `list` or `frames`.

```json
{"error": "unknown_format", "received": "svg"}
```

### `solver_mismatch` {#solver_mismatch}

`visualize?solver=` named a solver for a different problem than the visualization draws. Pick a
solver from the same problem's list, or leave `solver` out.

```json
{"error": "solver_mismatch", "received": "CliqueBruteForce", "visualization": "Sat3DefaultVisualization"}
```

### `no_verifier` {#no_verifier}

The verifier named is `DummyVerifier`, the placeholder for a problem that has no real verifier
yet. Nothing can check this problem's certificates until someone writes one.

```json
{"error": "no_verifier", "received": "DummyVerifier",
 "detail": "This problem has no verifier yet. DummyVerifier is a placeholder and cannot check certificates."}
```

### `no_backward_map` {#no_backward_map}

`mapSolutionBack` was asked to use a reduction that can only map answers forward. Use
`mapSolution` for that reduction, or a reduction that has a backward map.

```json
{"error": "no_backward_map", "reduction": "KarpReduceGRAPHCOLORING"}
```

### `no_reductions_provided` {#no_reductions_provided}

`visualizeReduction` ended up with no reductions to run. In practice you see a different
answer first: an empty `reduction` is rejected as missing (see
[below](#responses-that-arent-redux-errors)), and a chain with an empty part fails as
[`unknown_reduction`](#unknown_reduction).

```json
{"error": "no_reductions_provided"}
```

## Input that can't be read

These three errors share one shape. `expected` is the format the problem accepts, copied from
its `instanceFormat` or `certificateFormat`. `received` is what you sent, and `detail` says
where reading failed.

### `instance_parse_error` {#instance_parse_error}

The instance isn't written the way the problem expects. Compare it with `expected`, or with the
problem's `defaultInstance` from `info`.

```json
{"error": "instance_parse_error", "problem": "3SAT",
 "expected": "Boolean formula in 3-CNF. Clauses joined by '&', literals within a clause joined by '|', … Example: (x1 | x2 | x3) & (!x1 | !x2 | !x3) & …",
 "received": "(x1 | x2",
 "detail": "expected '|' or ')', found end of input (at column 9)"}
```

### `certificate_parse_error` {#certificate_parse_error}

The certificate given to `verify` isn't written the way the problem expects.

```json
{"error": "certificate_parse_error", "problem": "3SAT",
 "expected": "Comma-separated variable:Boolean pairs, optionally wrapped in parentheses. … Example: (x1:True,x2:False,x3:True)",
 "received": "banana",
 "detail": "assignment 'banana' is missing a ':' or '=' separator"}
```

### `reduction_input_parse_error` {#reduction_input_parse_error}

The instance or answer given to a reduction route couldn't be read. It also names the
`reduction`. `problem` and `expected` describe whichever problem the input belongs to. For
`mapSolutionBack`, that is the **target** problem, because `solution` is the target's answer.

```json
{"error": "reduction_input_parse_error", "reduction": "Sipser's Clique Reduction",
 "problem": "Clique", "expected": "Format: {K | K is set} Example: {2,3,4,5}",
 "received": "{x1_0,!x2_1,x1_2}", "detail": "'!x2_1' is not a node of the problem"}
```

## Limits

### `exact_search_limit_exceeded` {#exact_search_limit_exceeded}

The instance is larger than an exact search is allowed to try. Use a smaller instance or another
solver. These searches have a cap:

| Problem | Cap |
| --- | --- |
| Weighted Max-SAT and Weighted Max-3SAT, exact solvers | 20 variables |
| Maximum-Value 0-1 Knapsack, brute force | 20 items |
| Weighted Maximum Clique, brute force | 20 nodes |
| Subset Sum, Knapsack, Exact Hitting Set, and Max Cut, brute force | 62 items |
| Change-Making | a target of 10,000,000 for dynamic programming, or 2,000,000 remembered amounts for memoization |
| Integer Linear Programming, brute force | a cap on the number of assignments to try |

```json
{"error": "exact_search_limit_exceeded", "variableCount": 21, "maxVariables": 20,
 "detail": "Weighted Max-SAT exact search supports at most 20 variables; received 21."}
```

Some solvers count combinations instead. Their answer has `searchSpaceSize` and `maxAssignments` in
place of `variableCount` and `maxVariables`.

### `reduction_too_large` {#reduction_too_large}

**HTTP 400.** The reduction would write numbers larger than the target problem can hold. Today only
the reduction from Exact Cover to Subset Sum answers this.

```json
{"error": "reduction_too_large", "reduction": "KarpExactCoverToSubsetSum",
 "problem": "Subset Sum",
 "detail": "Karp's encoding writes each set as a 12-digit number in base 13 (|X| = 12, |S| + 1 = 13), so the target would be 1,941,507,093,540, more than Subset Sum's largest number, 2,147,483,647.",
 "hint": "Try a smaller instance, or a different reduction path."}
```

### `request_too_large` {#request_too_large}

**HTTP 413.** The request body is over 1 MiB, so it wasn't read.

```json
{"error": "request_too_large",
 "message": "The request is too large, so it wasn't read.",
 "detail": "A request body may hold at most 1,048,576 bytes.",
 "maxBytes": 1048576, "hint": "Send a smaller instance."}
```

Whoever runs the server can change the limit with `ComputeLimits:MaxRequestBodyBytes`. Zero or less
turns it off.

### `too_large` {#too_large}

**HTTP 422.** Before a solve starts, the API works out the solver's declared `timeComplexity` for the
size of the instance. If the result is more than 100 times the steps that fit in the time limit, the
solve isn't started. The answer comes back at once.

```json
{"error": "too_large",
 "message": "The Clique Brute Force solver would need about 1.1 × 10^23 steps for this instance, but only about 3 × 10^10 fit in the 30-second time limit, so the solve was not started.",
 "detail": "The solver's declared running time, O(C(|N|, K) * K^2 * (|E| + 1)), comes to about 1.1 × 10^23 steps at |N| = 60, K = 30, |E| = 1,038. …",
 "limitSeconds": 30, "estimatedSteps": 1.1058921022130192E+23,
 "stepsInLimit": 30000000000, "refuseAboveSteps": 3000000000000,
 "timeComplexity": "C(|N|, K) * K^2 * (|E| + 1)",
 "measures": {"|N|": 60, "K": 30, "|E|": 1038},
 "solver": "CliqueBruteForce", "problem": "Clique",
 "options": ["CarraghanPardalos", "ChibaNishizeki"],
 "hint": "Try a smaller instance, or a faster solver for this problem: CarraghanPardalos, ChibaNishizeki."}
```

Only `solve` answers this. Some solvers are never refused this way: quantum solvers, solvers tagged
`Backtracking`, solvers with their own [exact-search cap](#exact_search_limit_exceeded), and solvers
for problems that don't report their size. The time limit still stops those.

Whoever runs the server can change the check with `ComputeLimits:PrecheckStepsPerSecond` and
`ComputeLimits:PrecheckMargin`. Zero or less for either turns it off.

### `time_limit` {#time_limit}

**HTTP 422.** The work ran past the time limit, 30 seconds by default, and was stopped. There is
no answer. The `hint` and `options` suggest faster solvers for the same problem when there are
any.

```json
{"error": "time_limit",
 "message": "The solve ran past the 2-second time limit, so it was stopped.",
 "detail": "The solver checked the time limit and stopped before it finished; there is no answer.",
 "limitSeconds": 2, "solver": "CliqueBruteForce", "problem": "Clique",
 "options": ["CarraghanPardalos", "ChibaNishizeki"],
 "hint": "Try a smaller instance, or a faster solver for this problem: CarraghanPardalos, ChibaNishizeki."}
```

(This example comes from a server configured with a 2-second limit.)

Two details:

- Each job runs in a process of its own. If the work doesn't stop by itself at the limit, the server
  ends that process, and `detail` says the computation was cancelled. On a server that has
  `ComputeLimits:IsolateSolves` turned off, `detail` says *"The server stopped waiting at the time
  limit"* instead. The work may then keep running for a while, and it counts toward
  [`server_busy`](#server_busy) until it finishes.
- `visualize` is different. It stops at 10 seconds, or at the time limit if that is shorter. A
  solve stopped by the time limit is still drawn from the steps it recorded, and the last frame
  says it was stopped. You get `time_limit` from `visualize` only when the drawing itself doesn't
  stop.

Whoever runs the server sets the limit with `ComputeLimits:TimeLimitSeconds`, or the environment
variable `ComputeLimits__TimeLimitSeconds`. Zero turns the limit off.
`Visualization:SolveTimeLimitSeconds` sets the limit for `visualize` on its own.

### `memory_limit` {#memory_limit}

**HTTP 422.** The job needed more memory than its limit, 512 MB by default, and was stopped. There is
no answer. Use a smaller instance, or a solver that needs less memory.

```json
{"error": "memory_limit",
 "message": "The solve used more than the 24 MB memory limit, so it was stopped.",
 "detail": "The solver asked for more memory than the limit allows and was stopped; there is no answer.",
 "limitMB": 24, "solver": "ChangeMakingMemo", "problem": "Change-Making",
 "options": ["ChangeMakingDP"],
 "hint": "Try a smaller instance, or a faster solver for this problem: ChangeMakingDP."}
```

(This example comes from a server configured with a 24 MB limit.)

Whoever runs the server sets the limit with `ComputeLimits:SolveMemoryMB`. It covers every compute
route, not only `solve`. Zero or less turns it off.

### `server_busy` {#server_busy}

**HTTP 429.** Every slot for compute jobs is in use, so this request wasn't started. The
response has a `Retry-After: 5` header. Wait that long and send the same request again.

```json
{"error": "server_busy",
 "message": "The server is busy with other jobs right now, so this one wasn't started.",
 "detail": "At most 1 compute jobs can run at once, and all of them are in use.",
 "maxConcurrentJobs": 1, "retryAfterSeconds": 5,
 "hint": "Wait about 5 seconds and try again."}
```

The cap is the server's processor count, with a minimum of 2. Whoever runs the server can change
it with `ComputeLimits:MaxConcurrentJobs`, or `ComputeLimits__MaxConcurrentJobs`. Zero or less
turns the cap off.

## Services

### `worker_failed` {#worker_failed}

**HTTP 500.** The process running the job stopped before it answered, for example because the code
crashed. The server itself keeps running. Try again. If it keeps happening with the same instance,
report it on [Redux][repo-redux].

```json
{"error": "worker_failed",
 "message": "The solve stopped unexpectedly, so there is no answer.",
 "detail": "The worker process running the solve stopped before it answered.",
 "solver": "CliqueBruteForce",
 "hint": "Try again. If it keeps happening, report the solver and the instance."}
```

### `solver_unavailable` {#solver_unavailable}

**HTTP 503.** A quantum solver couldn't get an answer from the quantum service, which is
quantumsolver. `options` lists the problem's other solvers, and `hint` names the ones that run
without the quantum service.

```json
{"error": "solver_unavailable",
 "message": "Deutsch's Algorithm couldn't get an answer from the quantum service, so Deutsch wasn't solved.",
 "solver": "DeutschQuantumSolver", "problem": "Deutsch",
 "detail": "The quantum service did not give an answer: Failed to POST to http://localhost:27100/deutsch-quantum: Connection refused (localhost:27100)",
 "hint": "DeutschClassicalSolver (Deutsch Classical) runs without the quantum service; or try again later.",
 "options": ["DeutschClassicalSolver"]}
```

Quantum *visualizations* don't return this error. When the service can't be reached they answer
HTTP 200 with an empty `qasm` circuit.

## Responses that aren't Redux errors

Some failures never reach Redux's own error handling. They don't have an `error` field.

| You get | Why |
| --- | --- |
| **400** with `"title": "One or more validation errors occurred."` | A required query parameter is missing or empty, or the body isn't a JSON string, for example an instance sent without its surrounding quotes. This is ASP.NET's standard validation response. |
| **500** with no body | An unknown name in `verify?verifier=` or `problemInstance?problem=`. These two routes don't check the name first. Check the spelling against the [discovery routes](api.md#discovery). |
