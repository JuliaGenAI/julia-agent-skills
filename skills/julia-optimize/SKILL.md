---
name: julia-optimize
description: Audit and optimize a Julia package for speed, allocations, and type stability. Use when the user asks to profile, benchmark, speed up, reduce allocations, fix type instabilities, cut compile latency / TTFX, or otherwise performance-tune a Julia package (or a hot loop / function within one). Establishes a repeatable benchmark, uses profiling / JET.jl / Cthulhu.jl / @code_warntype to find bottlenecks, applies one optimization at a time behind a correctness gate, and records each change's effect on runtime and allocations in a table.
---

# Optimize a Julia Package

Systematically improve the runtime, allocations, and type stability of a Julia package **without changing its numerical results**. The premise is usually that the package is *already* reasonably optimized — so easy wins are gone and you must reason carefully about the compiler, memory layout, and dispatch to find real gains.

## Core principles

1. **Correctness is non-negotiable and gated.** Every change must pass a correctness check (the package's test suite, a reference-comparison, or a golden benchmark output) *before* it is kept. A faster wrong answer is a regression. Revert any change that breaks equivalence, no matter how fast.
2. **One change at a time.** Measure the effect of each optimization in isolation. Bundled changes hide which one helped and which one broke something.
3. **Measure, don't guess.** Never optimize on intuition alone. Profile first, confirm the hotspot, change it, re-measure. Julia's compiler already handles many things; "obvious" optimizations frequently do nothing or regress.
4. **Only optimize what dominates runtime.** Time spent optimizing code that isn't hot is wasted at best. Amdahl's law is the filter: a 10× win on a function that is 5% of runtime buys 4.5% overall. Before touching anything, know its share of total time; if it's under ~5%, skip it and say why.
5. **Complexity has a cost.** Revert changes that add significant complexity for little measurable gain. A 2% speedup that makes the code unreadable or fragile is not worth it. State this tradeoff explicitly when it comes up.
6. **Abstraction is not the enemy — favour it.** Well-designed Julia abstractions (parametric types, small generic functions, immutable structs, multiple dispatch) usually compile to *faster* code than hand-flattened alternatives. Prefer the general, reusable formulation over a narrowly specialized one; special-case a concrete type or size only when a measurement shows the generic version actually costs something. A hand-specialized fast path is a maintenance liability and often loses to the compiler's own specialization.
7. **Stay idiomatic.** Optimized code must still read as ordinary, idiomatic Julia, and must use each imported package the way that package intends. See § Idiomatic style below.
8. **Record everything.** Maintain a running results table (change → Δ runtime, Δ allocations). This is the deliverable.

## Idiomatic style

Speed is not a licence to write unidiomatic code. Every kept change should look like something the package's own authors would have written.

**Julia idiom.**
- Multiple dispatch over `if isa(...)` / type-tag branching; small composable functions over one long specialized one.
- Generic signatures constrained by behaviour, not by concrete type: `AbstractArray{<:Real}`, `AbstractVector`, duck-typed iterables. Reach for `Vector{Float64}` in a signature only when the method genuinely cannot work otherwise.
- Parametric types (`struct S{T<:Real}`) instead of duplicated concrete structs — this is how you get type stability *and* generality at once.
- Broadcasting, `map`/`reduce`/`mapreduce`, generators, and `eachindex`/`axes`/`pairs` instead of manual index arithmetic and `1:length(x)`.
- Mutating variants named with `!`, keyword args for options, `similar`/`zero`/`one`/`eltype`/`oneunit` instead of hardcoded literals and types.
- Respect the package's existing conventions (naming, argument order, docstring style, error types) over your own preferences.
- Don't spell out what a well-maintained package already does correctly and quickly; a dependency already in the Project is free to use.

**Idiomatic use of imported packages.** Use each package's intended API and its documented fast path rather than reaching around it:
- Index `DimensionalData`/`Rasters` objects by their dimensions (`At`, `Near`, `X = a .. b`, `Ti`), and rebuild with `rebuild`/`set`/`modify` instead of unwrapping to a raw array and reconstructing by hand. Dropping to `parent()` is a deliberate, justified optimization — not a default.
- Use `GeometryOps`/`Extents`/`Proj` operations as the packages expose them; don't reimplement projection or geometry math inline.
- Use in-place/preallocating entry points a package already provides (`mul!`, `ldiv!`, `copyto!`, `read!`, lazy loading flags) instead of hand-rolling equivalents.
- If the fast path requires bypassing an abstraction, keep the bypass local, comment *why* the measurement justified it, and leave the public API generic.

When idiom and measured speed genuinely conflict, say so explicitly in the results table and let the user choose — don't quietly pick the ugly-and-fast version.

Worked before/after examples are in `references/julia-performance.md` § Idiomatic style under optimization.

## Clarify the axis first

"Slow" means different things. Before starting, establish which the user cares about — the workflow differs:

- **Throughput / runtime** of a hot computation → Phases 0–3 below, the default.
- **Allocations / memory pressure / GC** → same workflow, but the allocation profiler and `AllocCheck.jl` lead.
- **Latency / TTFX** (slow `using`, slow first call, "it takes 30 s before anything happens") → this is a *compilation* problem, not a runtime one. Micro-optimizing loops will not help. See `references/julia-scaling.md` § Latency.
- **Scaling** (needs threads / GPU / doesn't fit in memory) → see `references/julia-scaling.md`. Only after single-threaded code is type-stable and allocation-lean; parallelizing sloppy code multiplies the waste.

If the user hasn't said, ask, or infer from the symptom and state your reading.

## Workflow

### Phase 0 — Establish the baseline benchmark

Find or agree on a single, representative, reproducible entry point to benchmark. Priority order:
- A benchmark the user names explicitly (e.g. a script in `examples/` or `benchmark/`).
- An existing `benchmark/benchmarks.jl` (PkgBenchmark/BenchmarkTools suite).
- A representative example script under `examples/`.
- If none exists, ask the user or construct a minimal driver that exercises the hot path.

Then:
1. **Warm up first.** The first run pays JIT compilation cost. Always run once to compile, then measure. Use `BenchmarkTools.@btime`/`@benchmark` or `Chairmarks.@b`/`@be`, which handle warmup and report min/median.
2. **Make it realistic.** Benchmark at a problem size and with data resembling real use. A microbenchmark on a tiny array runs entirely in L1 with a perfectly-trained branch predictor and will overstate your gains — sometimes inverting which variant wins. If the real workload is 10⁷ elements or has unpredictable branches, benchmark that.
3. Record baseline **wall time** and **allocations** (count and bytes). Use `@time` for a whole-script number and `@btime`/`@b` for individual hot functions. `TimerOutputs.jl` is useful to attribute time across named sections of a long driver.
4. Snapshot the **numerical output** of the benchmark (key summary statistics, or full arrays) so you can verify equivalence after every change. Write it to a file — you will compare against it dozens of times.
5. Confirm the correctness gate: run `julia --project=. -e 'using Pkg; Pkg.test()'` (or the project's specific test command) and confirm it's green *before* you start. If tests are red at baseline, stop and tell the user.

Put the baseline row at the top of the results table.

### Phase 1 — Diagnose (find the real bottlenecks)

Use tools in roughly this order. See `references/julia-performance.md` for detailed usage of each.

1. **Profile to find where time actually goes.** `using Profile; @profile run(); Profile.print()`, or a flamegraph via `ProfileView.jl` / `PProf.jl` / VS Code's `@profview`. Read **self time** of the top frames. In a flamegraph, red boxes = dynamic dispatch, yellow = GC — both are actionable signals, not just noise.
2. **Allocation profiling.** `Profile.Allocs.@profile sample_rate=1 run()` + `PProf.Allocs.pprof()`, or a `--track-allocation=user` run. Allocations in a hot loop are the usual #1 target.
3. **Type stability.** `@code_warntype f(args...)` on hot functions — red/yellow `Any`/`Union` types signal instability. `JET.@report_opt f(args...)` for an automated report of runtime dispatch and inference failures across a whole call tree. `Cthulhu.@descend f(args...)` to find *where* an instability originates.
4. **Static analysis.** `JET.report_package(MyPkg)` audits the whole package for potential errors and inference problems.
5. **Then step back and ask the algorithmic questions.** What is the complexity? Is work being repeated across calls that could be hoisted or cached? Is there a better data structure? Does a mature package already solve this faster? These beat every micro-optimization below and are the easiest thing to skip past in a rush to profile.

Build a ranked list of candidate optimizations from the diagnosis, ordered by (share of runtime × expected gain) ÷ complexity.

### Phase 2 — Optimize (iterate, one change at a time)

For **each** candidate optimization:
1. Make the single change.
2. Run the correctness gate (tests / reference comparison). **If it fails, revert immediately** and note why in the table.
3. Re-benchmark (warmed up). Record Δ runtime and Δ allocations vs the *previous* kept state.
4. Judge complexity-vs-gain, **and idiom**. If the gain is marginal and the change adds real complexity, narrows a generic method to a concrete type, or works around a package's intended API, revert and note it.
5. Keep or revert; move to the next candidate.

Work the ladder **in order**. Each tier is cheaper, safer, and higher-yield than the one below it; skipping to tier 5 before tier 1 is the classic mistake. Idioms for all of these are in `references/julia-performance.md`.

**Tier 1 — Algorithm and redundant work.** Fewer passes over the data, a cheaper formula, hoisting loop-invariant computation, caching, a better data structure, avoiding a sort or an unnecessary copy. Biggest wins live here.

**Tier 2 — Type stability.** Concrete struct fields (parameterize: `S{T<:Real}`, never `x::Real`); function barriers so hot inner work specializes; no non-`const` globals; consistent accumulator and return types (`s = 0.0`, not `s = 0`); no `Vector{Any}` / abstract containers in hot paths; watch for **closure captured-variable boxing**, a common and invisible instability.

**Tier 3 — Allocations.** Preallocate and mutate (`.=`, `@.`, `mul!`, `copyto!`, `fill!`); reuse scratch buffers across iterations; `@views` instead of slice copies; broadcast fusion to kill temporaries; immutable structs over `mutable struct`; tuples / `StaticArrays` for small compile-time-known sizes; lazy generators instead of materialized intermediates; `Accessors.jl`/`@set` to "mutate" immutables.

**Tier 4 — Memory layout and data-oriented design.** Column-major access order (first index innermost); `StructArrays.jl` for struct-of-arrays; copying irregularly-accessed data into a contiguous buffer before repeated use; shrinking field types and reordering struct fields to cut padding. See `references/julia-scaling.md` § Data-oriented design.

**Tier 5 — Compiler and numeric micro-optimizations.** `@inbounds` on verified-safe bounds; `@simd` (verify with `@code_llvm` that vector instructions actually appeared — often the compiler already did it); `ifelse` instead of a branch in a hot inner loop; `abs2(z)` over `abs(z)^2`; `div`/`fld`/`cld` over `/` + `trunc`; `Val{N}` for compile-time-known dimensions; `@lazy_str` in error/warning paths so message construction isn't paid on the happy path. `@fastmath` belongs here but **changes numerical results** — gate it carefully and expect to revert it.

**Tier 6 — Parallelism and accelerators.** Threads, GPU, or XLA compilation. Only once tiers 1–5 are done. See `references/julia-scaling.md`.

Optionally, lock in wins with enforcement so they don't silently regress: `AllocCheck.@check_allocs`, or `DispatchDoctor.@stable`. See `references/julia-performance.md` § Locking in gains.

### Phase 3 — Report

Present the final results table and a short narrative: total speedup, total allocation reduction, which changes mattered most, and which candidates were tried and reverted (and why). Confirm the full test suite passes on the final state, and state what the remaining dominant cost is — the user's next question is always "what's left?".

## Results table format

Keep this table updated throughout and present it as the deliverable:

| Change | Runtime | Allocations | Kept? | Notes |
|--------|---------|-------------|-------|-------|
| **Baseline** | 1.24 s | 4.2 M allocs / 380 MiB | — | reference |
| Hoist invariant `norm(A)` out of inner loop | 1.05 s (−15%) | same | ✅ | tier 1 |
| Concrete `T` on `State.x` field | 1.01 s (−4%) | 3.9 M / 350 MiB | ✅ | killed dynamic dispatch in `step!` |
| Preallocate `foo` buffer, mutate in loop | 0.98 s (−21%) | 1.1 M / 95 MiB (−74%) | ✅ | |
| StaticArrays for 3-vector state | 0.71 s (−28%) | 0.2 M / 12 MiB | ✅ | |
| `@fastmath` in `bar` | 0.69 s (−3%) | same | ❌ | broke test tol 1e-12 → 1e-6; reverted |
| Manual loop unroll in `baz` | 0.68 s (−1%) | same | ❌ | marginal gain, hurt readability; reverted |

Use real percentages relative to the previous kept state. Always show reverted rows too — knowing what *didn't* work is valuable.

## Guardrails

- **Never** claim a speedup you didn't measure with a warmed-up benchmark. Never estimate a percentage.
- **Never** keep a change that fails the correctness gate, even if the user seems eager for speed. Surface it and let them decide.
- If the package uses reference-data tests (e.g. matching a MATLAB/NumPy/reference implementation to a tight tolerance), that tolerance IS the gate. Treat `@fastmath`, reassociation, and reordering of floating-point ops as suspect.
- Watch for benchmarks the compiler defeats: unused results get dead-code-eliminated, and constant-folded inputs make code look free. Interpolate with `$`, and confirm the result is actually consumed.
- Prefer changes that are idiomatic and maintainable. The best optimization is often deleting redundant work, not adding tricks.
- **Never** de-generalize as a first move: replacing an abstract signature with a concrete one, unrolling dispatch into `if`-chains, or adding a type-specific fast path needs a measurement showing the generic form was the bottleneck. Type *stability* is the goal, not type *narrowness* — a fully generic parametric method is usually already stable.
- **Never** reach around an imported package's API (raw `parent()` arrays, reconstructing objects field-by-field, reimplementing a documented operation) without a benchmark proving the idiomatic path is the hotspot, and a comment recording that.
- Don't silently widen scope. Rewriting an algorithm, adding a dependency, or introducing threading is a design change — propose it and get agreement rather than landing it inside an "optimization" pass.
- If you exhaust obvious candidates and gains dry up, say so honestly rather than inventing marginal changes. "Already well-optimized; the remaining hotspot is X which is fundamental" is a valid, useful conclusion.

For detailed diagnostic-tool usage, idioms, and gotchas, read `references/julia-performance.md`. For latency/TTFX, threading, GPU, and data-oriented design, read `references/julia-scaling.md`.
