---
name: holy-traits
description: Use when designing or implementing the Holy Traits pattern (Tim Holy Trait Trick, THTT) in Julia: adding behavior categories that cut across the type hierarchy, dispatching on a trait instead of a concrete type, or making behavior open to extension by downstream packages. Triggers when the user mentions "holy traits", "trait trick", "THTT", `IteratorSize`/`IndexStyle`-style dispatch, SimpleTraits.jl, WhereTraits.jl, or asks how to share behavior across unrelated Julia types without forcing them into a common abstract supertype or a closed `Union`.
---

# Holy Traits

The Holy Traits pattern (Tim Holy Trait Trick, **THTT**) attaches behavioral categories to types using multiple dispatch on zero-cost singleton values. Reach for it when types `A` and `B` from different branches of the type hierarchy need to share behavior `X`, and downstream packages need to opt their own types into `X` without modifying your code.

Use traits when:

- Behavior cuts across the type hierarchy (e.g. "is iterable with known length", "is liquid", "has a total ordering").
- Downstream packages need to opt their types in without modifying your code.
- A `Union{A, B, C}` would work but is closed: you cannot add `D` later from another package.

Skip traits when a plain abstract supertype already captures the behavior. The pattern fits when the categorization is orthogonal to the type hierarchy.

## The Pattern (3 Parts)

### 1. Trait types: an abstract supertype plus singleton subtypes

```julia
abstract type LiquidityStyle end
struct IsLiquid <: LiquidityStyle end
struct IsIlliquid <: LiquidityStyle end
```

Singleton (zero-field) structs compile away. Dispatching on a trait value has no runtime cost.

### 2. A trait function with a value forwarder and a default fallback

```julia
# Value entry point: forwards an instance to the type-dispatched method.
LiquidityStyle(x) = LiquidityStyle(typeof(x))

# Default: everything is illiquid unless stated otherwise.
LiquidityStyle(::Type) = IsIlliquid()

# Opt specific types in.
LiquidityStyle(::Type{<:Investment}) = IsLiquid()
LiquidityStyle(::Type{Cash}) = IsLiquid()
```

The default fallback makes the pattern open. New types get a sensible answer by default, and authors opt in by adding one method.

**Define the real methods on `Type{T}`; expose a one-line value forwarder.** This matches `Base.IteratorSize` and `Base.IndexStyle`: you can call `LiquidityStyle(my_cash)` or `LiquidityStyle(Cash)`, and you can query the trait inside library code without an instance.

For traits that depend on runtime field contents, add a value method that shadows the default:

```julia
struct Container; contents; end
LiquidityStyle(c::Container) = LiquidityStyle(c.contents)
```

### 3. A user-facing function that forwards through the trait

```julia
# Public entry point: dispatches on the trait value.
tradable(x) = tradable(LiquidityStyle(x), x)

# Trait-specific methods.
tradable(::IsLiquid, x) = true
tradable(::IsIlliquid, x) = false
```

Skip the forwarding line and the trait is never consulted. This is the step most easily omitted.

## Why This Beats the Alternatives

| Alternative | What breaks |
|---|---|
| `tradable(x::Union{Cash, Investment}) = true` | Closed. A downstream package cannot extend the `Union` to cover their own type. |
| `abstract type Liquid end` and force opt-in via subtyping | Each Julia type can have only one supertype. If `MyAsset <: Investment`, you cannot also make it `<: Liquid`. |
| `if x isa Cash || x isa Investment` | Brittle, not extensible, defeats multiple dispatch. |

Traits cover all three: types from unrelated branches can share a trait, a type can carry many independent traits, and downstream packages can add methods to your `LiquidityStyle` function for their own types.

## Canonical Examples in Base

Point at these when explaining the pattern:

- `Base.IteratorSize(::Type{<:Iter})` returns `HasLength()`, `HasShape{N}()`, `IsInfinite()`, or `SizeUnknown()`. Functions like `collect` dispatch on it.
- `Base.IteratorEltype(::Type{<:Iter})` returns `HasEltype()` or `EltypeUnknown()`.
- `Base.IndexStyle(::Type{<:AbstractArray})` returns `IndexLinear()` or `IndexCartesian()`. `getindex` fallbacks dispatch on it.

Read their source if the pattern is not yet familiar.

## Worked Example: Adding a Trait to an Existing Type Hierarchy

```julia
# Existing hierarchy (cannot be modified).
abstract type Asset end
struct Cash <: Asset end
struct Stock <: Asset end
struct RealEstate <: Asset end

# Define the trait.
abstract type LiquidityStyle end
struct IsLiquid <: LiquidityStyle end
struct IsIlliquid <: LiquidityStyle end

LiquidityStyle(x) = LiquidityStyle(typeof(x))  # value forwarder
LiquidityStyle(::Type) = IsIlliquid()  # default
LiquidityStyle(::Type{Cash}) = IsLiquid()
LiquidityStyle(::Type{Stock}) = IsLiquid()
# RealEstate keeps the default (IsIlliquid).

# Trait-dispatched behavior.
tradable(x) = tradable(LiquidityStyle(x), x)
tradable(::IsLiquid, _) = true
tradable(::IsIlliquid, _) = false

quick_sell!(x) = quick_sell!(LiquidityStyle(x), x)
quick_sell!(::IsLiquid, x) = "sold $(x) at market price"
quick_sell!(::IsIlliquid, x) = error("$(typeof(x)) cannot be quick-sold")
```

A downstream package can extend the trait without touching this code:

```julia
# In another package:
struct CryptoToken <: Asset end
LiquidityStyle(::Type{CryptoToken}) = IsLiquid()
# `tradable(CryptoToken())` and `quick_sell!(CryptoToken())` now work.
```

## Gotchas

- **Forgetting the forwarding method.** `tradable(::IsLiquid, x) = true` alone does nothing until you also define `tradable(x) = tradable(LiquidityStyle(x), x)`. Symptom: `MethodError: no method matching tradable(::Cash)`.
- **Defining the trait methods on instances instead of types.** `LiquidityStyle(::Cash) = IsLiquid()` works for value calls but breaks `LiquidityStyle(Cash)` and library code that queries the trait without an instance. Put the real methods on `Type{T}` and let the value forwarder `LiquidityStyle(x) = LiquidityStyle(typeof(x))` handle value calls. Add a value method only when the trait depends on runtime field contents.
- **Missing the value forwarder.** Without `LiquidityStyle(x) = LiquidityStyle(typeof(x))`, `LiquidityStyle(my_cash)` errors and every caller has to write `typeof(x)` themselves.
- **Missing the default fallback.** Without `LiquidityStyle(::Type) = IsIlliquid()`, every new type errors until a method is added.
- **Using `::Type{Investment}` when you mean `::Type{<:Investment}`.** The former matches `Investment` itself only, not its subtypes. Use `<:` for "this type and all its subtypes".
- **Trait values that are not singletons.** Adding fields to `IsLiquid` introduces runtime cost and defeats compile-time specialization. Keep trait types as empty structs.
- **Over-engineering.** If only two concrete types share the behavior and nothing downstream will extend it, a `Union` or a shared abstract supertype is simpler. Reach for traits when extensibility or cross-hierarchy sharing is the requirement.
- **Performance check.** Trait dispatch resolves at compile time. If `@code_warntype` shows runtime dispatch on the trait, the trait function is not type-stable. The cause is often dispatch on an instance with an abstract field rather than on a concrete `Type{T}`.

## Related Packages

- **SimpleTraits.jl**: macro-based syntax (`@traitfn`, `@traitimpl`) that hides the forwarding boilerplate. Useful when many functions dispatch on the same trait.
- **WhereTraits.jl**: extends method definitions with `where {...}` trait clauses for more expressive trait constraints.

Both expand to the handwritten THTT shown above. Hand-rolled THTT is what you will see in Base and across the ecosystem. Pull in one of these packages when the boilerplate gets painful across many trait-dispatched functions; for a handful, hand-rolling is clearer and adds no dependencies.
