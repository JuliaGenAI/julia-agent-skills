# Julia Latency, Parallelism, and Layout Reference

Companion to `julia-performance.md`. Covers the axes that are *not* single-threaded runtime: compile latency (TTFX), parallelism, accelerators, and data-oriented design.

Read this when the complaint is "slow to start", "won't use my cores", "too big for memory", or when you've exhausted tiers 1–5 of the optimization ladder.

---

## Latency / TTFX

**Diagnose first — is it load time or first-call time?** These have different fixes.

```julia
julia> @time_imports using MyPkg     # per-dependency load cost
julia> @time MyPkg.entrypoint(x)     # first call: compilation
julia> @time MyPkg.entrypoint(x)     # second call: actual runtime
```

If run 1 ≫ run 2, it's compilation. Micro-optimizing loops will not help at all.

**Fixes, in order of payoff:**

1. **`PrecompileTools.jl`** — run a representative workload at precompile time so the machine code is cached in the package image. This is the highest-leverage fix and usually the only one needed:
   ```julia
   using PrecompileTools
   @setup_workload begin
       data = make_small_representative_input()
       @compile_workload begin
           entrypoint(data)
       end
   end
   ```
   Keep the workload small but type-representative — it must exercise the same *types* as real use, not the same size.
2. **Fix type instabilities.** Unstable code can't be usefully precompiled — the specialization isn't reachable statically. Tier 2 work pays off twice.
3. **Cut dependencies and `__init__` work.** `@time_imports` names the offenders. A heavy dep loaded for one utility function is often replaceable.
4. **Fix method invalidations.** `SnoopCompile.jl` (`@snoop_inference`, `@snoop_invalidations`) shows where your package or a dep invalidates precompiled code, forcing recompilation. Common cause: adding methods to Base functions with overly broad signatures.
5. **`PackageCompiler.jl` sysimage** — nuclear option, for a fixed environment:
   ```julia
   create_sysimage(["Makie", "DifferentialEquations"]; sysimage_path="MySysimage.so")
   # julia --sysimage=MySysimage.so
   ```
   Also `create_app` / `create_library` for shipping executables or C-callable libs.

Don't reach for a sysimage before trying `PrecompileTools` — it's far more maintenance for often less benefit.

---

## Multithreading

Preconditions: the code is type-stable and allocation-lean. **Parallelizing allocation-heavy code often doesn't scale at all**, because GC is a shared, partially-serialized resource — you multiply the GC pressure and hit a wall. Fix allocations first.

```julia
# julia -t auto   (or --threads 8)
Threads.nthreads()

Threads.@threads for i in eachindex(x)
    y[i] = f(x[i])
end
```

- **Parallelize the outermost loop** with enough independent work per iteration. Threading an inner loop with 8 iterations of 3 ns each is pure overhead.
- **`OhMyThreads.jl`** is the better default for anything beyond a trivial `@threads` loop — `tmap`, `treduce`, `tforeach`, with proper chunking and scheduler control. `Threads.@threads` has a naive static schedule that stalls on uneven work.
- **Reductions need care.** `s += ...` inside `@threads` is a data race. Use `treduce`/`Folds.reduce`, or per-thread accumulators combined afterward. Per-thread buffers must be indexed by chunk, **not** by `Threads.threadid()` — task migration makes `threadid()` unsafe as a buffer index in modern Julia.
- **`Threads.@spawn`** for irregular / recursive task parallelism; `fetch` the results.
- **`BLAS.set_num_threads(1)`** when you thread over BLAS calls, or the two thread pools will oversubscribe the machine and run slower than serial.
- **`Polyester.@batch`** for very low-overhead threading of tight loops (cheaper than tasks, more restrictions).
- **`ThreadPinning.jl`** (`threadinfo()`, `pinthreads(:cores)`) on Linux/NUMA machines — pinning can be worth tens of percent.
- **Measure scaling, not just speed.** Report time at 1, 2, 4, 8 threads. Sublinear scaling that plateaus early usually means GC pressure, memory bandwidth saturation, or false sharing — not "we need more cores".

## Distributed

For multi-process / multi-node work:

```julia
using Distributed; addprocs(4)
@everywhere using MyPkg
pmap(f, items; batch_size=25)
@distributed (+) for i in 1:n; g(i); end
```
`MPI.jl` for HPC clusters. `Transducers.jl` / `Folds.jl` give one API across serial/threaded/distributed backends. Data movement is the usual bottleneck — minimize what crosses process boundaries.

## GPU

- **`CUDA.jl`** (NVIDIA), `AMDGPU.jl`, `Metal.jl`, `oneAPI.jl`. `KernelAbstractions.jl` to write one kernel that runs on all of them.
- Start with **array-level operations** (broadcast, `mul!`, reductions on `CuArray`) before writing custom kernels. Most wins come free.
- **Never scalar-index a GPU array in a loop** — it round-trips to the host per element and is catastrophically slow. `CUDA.allowscalar(false)` to make this an error instead of a silent 1000× regression.
- GPU kernels must be type-stable and allocation-free; tiers 2–3 are prerequisites, not optional.
- Time transfers separately from compute, and synchronize before timing (`CUDA.@sync`) or you'll measure kernel launch, not execution.

## Compiler-level: Reactant.jl / XLA

`Reactant.jl` traces Julia functions to MLIR and compiles them via XLA for CPU/GPU/TPU:

```julia
using Reactant
x = Reactant.to_rarray(ones(10))
f = @compile myfunction(x)
f(x)
```

Why it's interesting as an *optimization strategy*: tracing resolves all control flow and types at compile time, so the downstream compiler sees a fully-static dataflow graph and can fuse operations, eliminate intermediate buffers, and vectorize across an entire function — optimizations unavailable to Julia's per-function JIT. It's the logical endpoint of "make everything statically known".

The tradeoff: **control flow is baked in at trace time.** A compiled function assumes the same branches taken during tracing, so data-dependent control flow is silently wrong unless expressed with Reactant's control-flow constructs. Also: heavy dependency, array-oriented code only, and it's a genuine architectural change.

Treat this as a **proposal to the user, not a change you land** during an optimization pass. Appropriate when the workload is dense array math on an accelerator; wrong for general scalar/branchy Julia.

---

## Data-oriented design

When you're memory-bandwidth-bound (profile shows time in loads, not arithmetic; scaling flattens with threads), the layout *is* the bottleneck.

- **Array-of-structs → struct-of-arrays.** If you iterate one field across a million elements, AoS drags whole structs through cache to use 8 bytes of each. `StructArrays.jl` gives SoA layout behind an AoS interface, so call sites don't change.
- **Shrink field types.** `Int32` over `Int64`, `Float32` over `Float64` where precision allows, `UInt8` for small enums. Halving a struct doubles effective cache capacity and can double SIMD width. Check the numerical consequences.
- **Reorder struct fields** largest-to-smallest to eliminate alignment padding. `sizeof(T)` versus the sum of field sizes tells you how much is being wasted.
- **Drop computed-on-demand fields.** A field that's derivable from others is cache footprint you pay for on every load; recomputing arithmetic is often cheaper than fetching it from RAM.
- **Store indices, not pointers/references.** `Int32` indices into a flat array are smaller, GC-free, and contiguous where a `Vector{SomeRef}` is a pointer chase.
- **Custom compact types.** `InlineStrings.jl`'s `String15`/`String31` hold short strings inline in a register-sized integer rather than as heap `String`s — no allocation, no pointer chase, SIMD-comparable. `StringViews.jl` for zero-copy views into a byte buffer. The general lesson: a purpose-built type with a good memory layout often beats the generic one *and* reads better.

Sanity check before doing any of this: confirm you're actually bandwidth-bound. If the profile shows time in `sqrt` or `exp`, layout work buys nothing.
