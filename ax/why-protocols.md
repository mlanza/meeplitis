# Why Protocols

This note records a design dilemma in the codebase and the resolution that emerged from reviewing the game implementations.

## The dilemma

I use protocols because I want behavior to be explicit, checkable, and owned.

A protocol is not just a shape.
It is a promise:

- these verbs exist
- these verbs mean something specific
- this object really participates in this behavior

That is stronger than loose duck typing.
If something quacks, it may still not satisfy the contract.
A protocol makes the contract visible and inspectable.

The tension appears when a protocol is used as the visible face of a concept, but the implementation depends on other protocols underneath it.
For games, `IGame` describes the game-facing surface:

- `perspective`
- `status`
- `up`
- `may`
- `seats`
- `moves`
- `metrics`
- `comparator`
- `textualizer`

But the actual game objects also depend on other runtime protocols:

- `IDeref`
- `IActor`
- `IAppendable`
- `ICompactible`
- `IFunctor`

That raises the question:

> Should one protocol own everything it needs, even if that means absorbing or redefining verbs that are already used elsewhere?

## The confusion

There are two ways to think about protocols:

1. **As semantic ownership**
   - a protocol owns a meaningful behavioral promise
   - its verbs should be sharp and recognizable
   - the contract should be unmistakable

2. **As dependency bundles**
   - a protocol owns everything needed for a thing to be safely dropped in
   - the protocol becomes comprehensive
   - the contract includes all supporting mechanics

These two ideas are related, but not identical.

If a protocol tries to be both the semantic face of a concept and the complete runtime dependency bundle, it can become blurry.
That is where the discomfort comes from.

## The resolution

The resolution is to keep **semantic protocols** and **supporting protocols** separate.

### Semantic protocols

These define the behavior that callers care about.
For games, `IGame` is the semantic protocol.
It owns the game-facing verbs and queries.

### Supporting protocols

These define reusable mechanics that many domains may use.
Examples:

- `IDeref` for reading current value
- `IActor` for event history and actuation
- `IAppendable` for accumulating events
- `ICompactible` for producing a reduced form
- `IFunctor` for mapping across a wrapped value

These are real contracts too.
They should remain separate unless their meaning truly belongs to the same abstraction.

## Why this is reasonable

A protocol does not need to own every dependency it relies on.
It needs to own the behavior it promises.

That means a thing can be a valid drop-in implementation only when it satisfies the whole bundle of expectations, but those expectations do not all have to be merged into one super-protocol.

This is especially important in JS, where checks happen at runtime.
The solution is not to flatten everything into one protocol.
The solution is to document the dependency bundle clearly and, if useful, validate it explicitly.

## Reuse of verbs

Reusing verbs across protocols is fine when the meaning stays stable.
That is what makes `append`, `fmap`, and `compact` useful.
They can be shared across domains without losing their identity, so long as each protocol's contract remains clear.

The key is not to reuse a verb just because it is familiar.
The key is to reuse it when the behavior is genuinely the same enough to deserve the same name.

If the meaning drifts too far, define a new protocol or a new verb.

## Practical rule

Use protocols when you want:

- explicit ownership of behavior
- runtime-checkable conformance
- sharper contracts than duck typing
- composable abstractions

Split protocols when:

- the same verb starts meaning different things
- a semantic surface is getting entangled with implementation machinery
- a dependency is reusable outside the semantic domain

## Final takeaway

Protocols are valuable because they are checkable and precise.
They make the promise clear.

The right design is not necessarily a single comprehensive protocol.
The right design is often a small semantic protocol plus a clear bundle of supporting protocols.

If the surface behavior holds across entity-complete implementations, the design is good.
If needed, a runtime check can enforce the full bundle.
But the semantic contract itself should stay sharp.
