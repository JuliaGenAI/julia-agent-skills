# Julia Performance Reference

Detailed usage of the diagnostic tools and optimization idioms referenced by the `julia-optimize` skill. Read the relevant section when you need mechanics. For latency/TTFX, threading, GPU, and data-oriented design, see `julia-scaling.md`.

## Benchmarking correctly

### Warmup is mandatory
The first call to any Julia function compiles it. That compilation time is not what you want to measure.

```julia
using BenchmarkTools
run_bench()                 # warm up (compile)
@btime run_bench()          # measured: min time, the most stable single number
@benchmark run_bench()      # full distribution: min/median/mean/max + allocs + GC%
@btime f(A, b) setup=(A = rand(1000,1000); b = rand(1000))   # fresh inputs per sample
```

`Chairmarks.jl` is a much faster drop-in alternative — worth it when you are re-benchmarking dozens of times:

```julia
using Chairmarks
@b run_bench()              # minimum time
@be run_bench()             # full statistics
@b (A=rand(1000,1000), b=rand(1000)) my_matmul(_.A, _.b) seconds=1
```

- `@btime`/`@b` report the **minimum** time (least noise from OS/GC) plus allocations.
- Use `@benchmark`/`@be` when you want the distribution and GC fraction.
- **Interpolate globals** with `$` to avoid measuring global-lookup overhead: `@btime f($x, $y)`. Forgetting `$` is the #1 benchmarking mistake — it makes everything look allocation-heavy and slow.
- For a whole script, `@time` twice (first = compile, second = real) is a quick coarse measure. Prefer `@btime` on the hot function for anything you're iterating on.
- `TimerOutputs.jl` attributes time across named sections of a long driver — the right tool when you need a breakdown of a 60 s pipeline rather than one number.

### Benchmarks lie in specific, predictable ways
- **Dead code elimination.** If the result is unused, LLVM may delete the computation and you'll benchmark nothing. Make sure the value is returned or accumulated.
- **Constant folding.** A literal or `const` input can be folded at compile time, making the call look free. Interpolate a runtime value with `$`.
- **Unrealistically friendly caches and branch predictors.** A tight loop over the same small array runs entirely in L1 with a perfectly-trained predictor. Real workloads have cache misses and unpredictable branches, so BenchmarkTools often *underestimates* the cost of the memory-bound or branchy variant — and can therefore pick the wrong winner. Benchmark at realistic size with realistic data.
- **Global-scope benchmarking** defeats type inference entirely. Always benchmark a function, never a top-level script body.

### What to record each iteration
- Wall time (from `@btime` min, or `@time` second run).
- Allocation count and bytes (both printed by `@time` / `@btime`).
- GC % if it's significant (`@benchmark` shows it).

## Diagnosis tools

### Profile (where time goes)
```julia
using Profile
run_bench()                 # warm up
Profile.clear()
@profile for _ in 1:100; run_bench(); end
Profile.print(format=:flat, sortedby=:count)   # or :tree
```
For a flamegraph: `using ProfileView; ProfileView.@profview run_bench()`, `PProf.jl`, `StatProfilerHTML.jl` (shareable HTML), or VS Code's built-in `@profview` (no package needed). Focus on **self time** of the top frames.

Reading a flamegraph: **red** boxes are runtime/dynamic dispatch, **yellow** are garbage collection. Both point at fixable problems — red means fix type stability, yellow means cut allocations. Wide gray boxes are your actual compute.

### Allocation profiling (where allocations happen)
Julia ≥1.8:
```julia
using Profile
Profile.Allocs.clear()
Profile.Allocs.@profile sample_rate=1 run_bench()
using PProf; PProf.Allocs.pprof()
```
Or the classic route: run Julia with `--track-allocation=user`, exercise the code, exit, and read the generated `.mem` files (allocations annotated per source line). Remember to warm up before the tracked region, since compilation allocates.

### @code_warntype (type stability of one function)
```julia
@code_warntype f(x, y)
```
Look for:
- Variables typed `::Any` or small `Union{...}` (especially `Union{Missing,T}`, `Union{Nothing,T}`) — highlighted in red/yellow.
- `Body::Any` return type — the function isn't inferred to a concrete type.
- `Box` in the output — a captured closure variable got heap-boxed (see below).

Green/concrete everywhere = stable. Note that small `Union`s are cheap in modern Julia (union-splitting), so a `Union{Float64,Nothing}` is not automatically a problem; `Any` always is.

### Cthulhu (drill down through the call tree)
```julia
using Cthulhu
@descend f(x, y)
```
Interactively descend into called functions to find *where* instability originates — `@code_warntype` only shows one level. Toggle optimization/inlining views to see what the compiler actually produced.

### JET.jl (automated static analysis)
```julia
using JET
@report_opt f(x, y)          # optimization analysis: dynamic dispatch, inference failures, runtime throw
@report_call f(x, y)         # error analysis: potential MethodErrors, type errors
report_package(MyPkg)        # whole-package audit
```
- `@report_opt` is the workhorse for performance: it flags **runtime dispatch** and **optimization failures** that prevent the compiler from generating fast code.
- Filter noise: JET reports on Base/stdlib internals can be ignored; focus on your package's own frames.

### Inspecting generated code
```julia
@code_llvm debuginfo=:none f(x, y)
@code_native debuginfo=:none f(x, y)
```
Use when you need to confirm a tier-5 claim. What to look for:
- **Vector instructions** (`vaddpd`, `vmulpd`, x86 `vp*`) — confirms SIMD actually happened. If `@simd` produced no vector ops, it did nothing and should be reverted.
- **`callq` into runtime functions** (`jl_apply_generic`, `jl_gc_pool_alloc`) — dynamic dispatch or allocation you thought you'd removed.
- **Unexpected conversions** — integer↔float casts inside the loop, usually from a mixed-type literal.
- **Branches that should be arithmetic** — LLVM optimizes straight-line arithmetic far better than branches; `ifelse` or masking often wins.

## Optimization idioms

### Eliminate allocations in hot loops
```julia
# BAD: allocates a new array every iteration
for i in 1:n
    x = A[:, i] .* 2          # slice copies + new array
    s += sum(x)
end

# BETTER: view, no copy — but .*2 still allocates a temporary
for i in 1:n
    s += sum(@views A[:, i] .* 2)
end

# BEST: no temporary at all
for i in 1:n
    @inbounds for j in axes(A, 1)
        s += 2 * A[j, i]
    end
end
```
- `@views` turns slices into non-copying `SubArray`s. Apply to a whole block: `@views function f(...)`. Caveat: a view has indirection cost on every access — if you read the same slice many times, an explicit contiguous `copy` can be *faster*. Measure.
- Preallocate output buffers **outside** the loop and mutate with `.=`, `mul!`, `copyto!`, `fill!`.
- Reuse scratch buffers across iterations instead of allocating fresh ones.
- Prefer lazy generators (`sum(f(x) for x in xs)`) over materializing an intermediate array.
- Immutable `struct` over `mutable struct` — immutables can live in registers/stack and be elided entirely.

### Broadcast fusion (chained elementwise ops)
```julia
y = a .* b .+ c ./ d          # fused: one loop, no intermediate arrays
@. y = a * b + c / d          # same, in-place into preallocated y — zero allocation
```
Without fusion, `a .* b` then `.+ c` then `./ d` would allocate three temporaries. `@.` fuses an entire expression and, with `y =` → `y .=`, writes in place.

**Counter-case — deliberately unfusing.** Fusion recomputes shared subexpressions per element. If an expensive term appears twice, or a scalar reduction is inside the broadcast, hoist it into a variable first so it's computed once:
```julia
@. y = expensive(a) + expensive(a)   # computes expensive twice per element
t = expensive.(a); @. y = t + t      # once
```

### Fix type instability
- **Concrete struct fields.** `struct S; x::Float64; end`, not `struct S; x; end` or `x::Real` or `x::AbstractArray`. Abstract/untyped fields force boxing and dynamic dispatch on every access. Use type parameters if the type must vary: `struct S{T<:Real}; x::T; end`. Same for array fields: `A::Matrix{T}`, not `A::AbstractMatrix`.
- **Function barriers (kernel functions).** If a value's type can't be inferred until runtime, extract the hot work into a separate function that takes it as an argument — the barrier function specializes on the concrete type. This is the single most reliable fix for "the setup is unavoidably dynamic".
- **No non-`const` globals.** A global referenced in a hot function is type-unstable. Mark `const`, add a type annotation, or pass as an argument.
- **Consistent accumulator and return types.** `s = 0` then `s += 1.5` starts `s::Int` and promotes — initialize `s = zero(eltype(x))`. Don't return `Int` from one branch and `Float64` from another.
- **Avoid abstract containers** in hot paths: `Vector{Any}`, `Vector{Real}`, `Dict{String,Any}`.
- **Annotate values from untyped sources.** Reading from a `Dict{String,Any}`, a Parquet/JSON blob, or a `Vector{Any}`: `x = d["k"]::Float64` restores inference for everything downstream.
- **Closure captured-variable boxing.** If a closure captures a variable that is reassigned anywhere in the enclosing scope, Julia heap-boxes it as `Box` and inference dies — even in code that looks obviously typed. Fix with a `let` block binding the value, or by passing it as an argument:
  ```julia
  # BAD: n is reassigned later, so the closure boxes it
  n = 0; f = x -> x + n; n = 5
  # GOOD
  let n = 5; f = x -> x + n; end
  ```
  `FastClosures.@closure` automates this. Check for `Box` in `@code_warntype`.
- **Force specialization where Julia declines it.** Julia does not specialize on `Type`, `Function`, or `Vararg` arguments by default. Add a type parameter to force it: `f(::Type{T}) where {T}`, `g(cb::F) where {F<:Function}`.

### StaticArrays (small fixed-size arrays)
```julia
using StaticArrays
v = SVector(1.0, 2.0, 3.0)        # stack-allocated, immutable
m = SMatrix{3,3}(...)             # unrolled linear algebra
mv = MVector{3}(0.0, 0.0, 0.0)    # mutable, still stack-friendly
```
For vectors/matrices up to ~12 elements, `SVector`/`SMatrix` are stack-allocated and their operations fully unrolled — dramatically faster than heap `Array` in hot loops, with zero allocation. The size must be known at compile time. Often the single biggest win for small-linear-algebra hot loops. Beyond ~100 elements they get *worse* (compile-time blowup, register spilling).

Plain `Tuple`s and `NTuple{N,T}` are the dependency-free version of the same idea.

### "Mutating" immutables
```julia
using Accessors
s2 = @set s.x = 3.0        # returns a new immutable with x replaced
@reset s.x = 3.0           # rebinds s
```
Lets you keep immutable structs (fast, elidable) without the awkwardness of manual reconstruction. `Setfield.jl` is the older equivalent.

### In-place linear algebra
```julia
using LinearAlgebra
mul!(C, A, B)          # C .= A*B  with no allocation
ldiv!(x, factorization, b)
lu!(A)                 # factorize in place
```
Replace `C = A * B` in a loop with a preallocated `C` and `mul!`. Replace repeated scalar dot-product loops with `dot`/`mul!` where it maps cleanly (BLAS-backed for larger sizes).

If you also use Julia threads, BLAS oversubscription will destroy your scaling — set `BLAS.set_num_threads(1)` (or `OPENBLAS_NUM_THREADS=1`). Consider `MKL.jl` (Intel) or `AppleAccelerate.jl` (Apple silicon) as faster backends.

### @inbounds, @simd, @fastmath — use with care
- `@inbounds`: skips bounds checks. Only when you've proven indices are in range; a wrong `@inbounds` is memory corruption / segfault, not an error. Prefer `eachindex`/`axes`-driven loops, which are provably in-bounds and often let the compiler elide checks with no macro at all. Use `Base.@propagate_inbounds` on a small accessor so a caller's `@inbounds` reaches through it.
- `@simd`: asserts loop iterations are independent and reorderable. Must be on the innermost `for`; the loop needs a simple range and no early exit. `@simd ivdep` additionally promises no memory-access dependencies. **Verify with `@code_llvm` that vector instructions appeared** — often the compiler already vectorized and the macro is dead weight, or the loop can't vectorize and the macro is a lie.
- Branches block vectorization. `ifelse(cond, a, b)` (which evaluates both sides) or arithmetic masking often lets a loop vectorize where `if` didn't.
- `@fastmath`: relaxes IEEE floating-point (reassociation, assumes no NaN/Inf). **Changes numerical results.** Only where the correctness tolerance explicitly allows it, and always re-run the gate. Frequently the cause of a "faster but broke the test" row.

### Cheap numeric and misc wins
- `abs2(z)` instead of `abs(z)^2` (skips a `sqrt`, matters for complex).
- `div(a,b)` / `fld` / `cld` instead of `trunc(a/b)` / `floor` / `ceil` — integer path, no float round-trip.
- `muladd(a,b,c)` / `fma` where a fused multiply-add is valid.
- `Val{N}()` to pass a compile-time-known dimension so the compiler can unroll: `f(x, Val(3))`. Only when the value is genuinely known at the call site — otherwise you force a dynamic dispatch and a fresh compilation per value.
- `@lazy_str` / `LazyString` in error and `@warn` messages so string interpolation isn't paid on the happy path.
- Avoid string interpolation for I/O: `println(io, a, " ", b)` beats `println(io, "$a $b")`.
- `set_zero_subnormals(true)` if your data drifts into denormals (common in decaying physical simulations) — hardware-dependent, and it changes results slightly.
- `MutableArithmetics.jl` for `BigInt`/`BigFloat`-heavy code, where every operation otherwise allocates.

### Reduce redundant work / better layout
- **Column-major**: Julia arrays are column-major. Inner loop should iterate the first index (`for j in axes(A,2), i in axes(A,1)` accessing `A[i,j]`), walking contiguous memory. Getting this backwards can cost 10× on large arrays.
- **Hoist invariants** out of loops; cache values recomputed every iteration.
- **Copy irregularly-accessed data into a contiguous array** before reading it repeatedly — one gather beats N scattered reads.
- **StructArrays.jl** for struct-of-arrays layout when you iterate one field across many elements.
- Sometimes the biggest win is algorithmic — fewer passes, a cheaper formula, avoiding a sort — not micro-optimization.

## Idiomatic style under optimization

Every kept change should read like the package's own authors wrote it. Abstraction is the default; specialization is the exception you justify with a measurement.

### Generality is usually free — narrowness is not the goal
Type *stability* makes code fast; type *narrowness* does not. A fully generic parametric method is already stable, and it specializes per concrete call site.

```julia
# BAD: narrowed "for speed". No faster, and now Float32/unitful/GPU inputs error.
lapse(T::Vector{Float64}, Δz::Float64) = T .- 0.0065 * Δz

# GOOD: generic, stable, and specializes on each concrete call.
lapse(T::AbstractArray{<:Real}, Δz::Real) = T .- oneunit(eltype(T)) * 0.0065 * Δz
```

- Signatures constrained by *behaviour* (`AbstractArray{<:Real}`, `AbstractVector`, duck-typed iterables), not by concrete type. `Vector{Float64}` in a signature only when the method genuinely cannot work otherwise.
- `struct S{T<:Real}; x::T; end` — one parametric struct, not duplicated concrete ones, and not `x::Real`. This is how you get stability *and* generality at once.
- Multiple dispatch instead of `if isa(x, A) ... elseif isa(x, B)`. Unrolling dispatch into a type-tag `if`-chain is a de-optimization: it moves work the compiler does for free into a runtime branch, and it stops being extensible.
- Small composable functions over one long specialized one — they inline, and they're the natural function barriers from § Fix type instability.
- `eltype`/`zero`/`one`/`oneunit`/`similar`/`axes` instead of hardcoded `Float64` literals and `1:length(x)`. Hardcoded types are how a generic method silently stops being generic.

### Use the language's vocabulary
- Broadcasting, `map`/`reduce`/`mapreduce`, generators, `eachindex`/`axes`/`pairs` over manual index arithmetic. These are both idiomatic *and* the bounds-check-elidable form (§ @inbounds).
- Mutating variants named with `!`; options as keyword args; errors as the package's existing error types.
- Respect the package's own conventions — naming, argument order, docstring style — over your personal preference. An optimization that also restyles the code is two changes, and violates § One change at a time.
- Don't hand-roll what a dependency already in the Project does correctly and quickly.

### Idiomatic use of imported packages
Use each package's intended API and its documented fast path rather than reaching around it.

```julia
# BAD: unwraps to a raw array, loses dims/metadata, then rebuilds by hand.
A = parent(ras)
out = Raster(A .* 2, dims(ras); crs = crs(ras), metadata = metadata(ras))

# GOOD: the package's own rebuild path — dims, CRS, metadata carried for free.
out = rebuild(ras; data = parent(ras) .* 2)
```

- **DimensionalData / Rasters**: index by dimension (`At`, `Near`, `X = a .. b`, `Ti`); reconstruct with `rebuild`/`set`/`modify`. Reach for `parent()` only as a deliberate, measured optimization — and keep the raw-array work inside one small kernel function, which is exactly the function barrier you wanted anyway.
- **GeometryOps / Extents / Proj**: use the exposed operations; don't reimplement projection or geometry math inline. A hand-inlined transform is where axis-order bugs live.
- **Preallocating entry points a package already provides**: `mul!`, `ldiv!`, `copyto!`, `read!`, `lazy=true` loading flags. Preferring these is simultaneously the tier-3 allocation fix and the idiomatic call.
- If the fast path genuinely requires bypassing an abstraction, keep the bypass **local**, comment *why* the measurement justified it, and leave the public API generic.

### When idiom and speed conflict
Report it in the results table rather than quietly picking the ugly-and-fast version. Give the measured numbers for both and let the user choose. A 2% win that narrows a public signature or works around a dependency's API is usually a revert.

## Locking in gains

Once a win is measured, prevent silent regression:

```julia
using AllocCheck
@check_allocs my_kernel(x, y)                                    # errors if it allocates
@test isempty(AllocCheck.check_allocs(my_kernel, (Float64, Float64)))  # as a test

using DispatchDoctor
@stable function f(x)  ...  end    # errors on type instability
```

Also consider adding a `benchmark/benchmarks.jl` BenchmarkTools suite so `PkgBenchmark.judge` can compare commits. Suggest this if the package has none — it converts a one-off optimization pass into a durable guarantee.

## Common pitfalls
- Benchmarking without `$` interpolation → misleading numbers.
- Benchmarking without warmup → measuring the compiler.
- Benchmarking at unrealistically small size → cache-friendly numbers that don't transfer, sometimes ranking variants backwards.
- Benchmarking a result nobody uses → dead-code-eliminated to zero.
- "Optimizing" a function that isn't the bottleneck → wasted effort. Profile first, and check its share of total runtime.
- Adding `@inbounds`/`@simd`/`@fastmath` before the code is otherwise clean → risk without confirmed benefit.
- Keeping a micro-optimization that the compiler already did → no gain, added complexity. Always measure.
- Trusting a single `@time` (includes noise/GC) instead of `@btime` min for small functions.
- Assuming a slow *first* call is a runtime problem — it's compilation. See `julia-scaling.md` § Latency.
- De-abstracting working generic code on the theory that abstraction is slow. It usually isn't; measure before rewriting. See § Idiomatic style under optimization.
- Narrowing a signature to concrete types as a "type stability fix" — it wasn't unstable, and now it's less useful.
- Bypassing a dependency's API (raw `parent()`, field-by-field reconstruction, reimplemented operations) without a benchmark showing the idiomatic path was the hotspot.
