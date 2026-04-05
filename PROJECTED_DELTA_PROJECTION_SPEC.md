# Projected Delta Projection Spec

## Summary

This document specifies a projection architecture for `@y/prosemirror` that preserves source-native Yjs attribution while allowing applications to store collaborative documents in arbitrary Yjs-backed structures.

The design is based on five principles:

1. The real source Yjs document remains the single source of truth.
2. Attribution managers continue to run on the real source document, not on a derived copy.
3. `@y/prosemirror` renders a **projected attributed delta**, not necessarily a delta read directly from a tree-shaped `Y.Type`.
4. Position mapping, awareness, and accept/reject flows are projection-aware.
5. A built-in identity projection preserves today's plug-and-play behavior when no projection is needed.

This is a design spec, not an implementation plan.

## Normative Language

The key words `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, and `MAY` in this document are to be interpreted as described in RFC 2119.

## Goals

- Preserve Yjs v14 attribution, diff, and suggestion semantics at the source layer.
- Allow arbitrary source document models backed by Yjs types.
- Keep the ProseMirror rendering pipeline delta-oriented.
- Support stable identity and reorder-heavy structures such as blocks, lists, rows, and columns.
- Support projection-aware cursor, selection, and awareness mapping.
- Preserve a simple default API for the common tree-shaped case.

## Non-Goals

- Replacing Yjs attribution managers with a projection-owned diffing system.
- Requiring all source models to mirror the ProseMirror tree.
- Requiring every projection to define a rich semantic operation algebra.
- Defining a mandatory staged rollout.

## Architectural Model

The system has three layers.

### Source Layer

The source layer is the application's real collaborative Yjs model.

It owns:

- the actual `Y.Doc`
- source `Y.Type`s and other Yjs-backed structures
- source-native attribution managers such as `DiffAttributionManager`
- source-native suggestion and accept/reject semantics
- source-native undo/redo

### Projection Layer

The projection layer maps source state into a logical document shape suitable for ProseMirror.

It owns:

- projecting source content into projected content
- projecting source attributions into projected attributed deltas
- observing source changes and producing projected incremental deltas
- mapping projected edits back into source mutations
- mapping projected positions and ranges back into source-stable addresses and change sets

### ProseMirror Integration Layer

The ProseMirror layer remains the responsibility of `@y/prosemirror`.

It owns:

- plugin lifecycle
- editor updates
- cursor and awareness decoration rendering
- conversion from projected attributed deltas into ProseMirror transactions

## Core Decision: Projected Delta Is The Rendering Contract

The rendering contract between the projection layer and `@y/prosemirror` is a **projected attributed delta**.

This is the key design decision.

The current v2 code is already built around:

- reading attributed deltas from Yjs
- mapping attribution metadata to ProseMirror marks
- turning deltas into PM steps

That architecture should be preserved.

Therefore, a projection does not expose a projected PM node as its primary rendering product. Its primary rendering product is:

- a projected attributed delta in the same delta family that `@y/prosemirror` already consumes

The projection may additionally expose projected PM nodes internally or for debugging, but the integration contract should stay delta-oriented.

## Why Attribution Must Stay Source-Native

Attribution managers in Yjs v14 are based on the real source document:

- they diff actual Yjs stores
- they reconstruct inserted and deleted content from source structs
- they define suggestion semantics against the source docs
- they define accept/reject over source-level ids and ranges

Those semantics belong at the source layer.

If attribution were moved to a projection-owned layer, the system would either:

- duplicate complex logic already implemented in Yjs, or
- weaken the guarantee that suggestions and diffs describe the real collaborative content

This design therefore requires:

- attribution managers stay attached to the source docs
- projections become attribution-aware consumers of source-native attribution data

## Default No-Projection Path

The default user path should remain simple.

When the source model already mirrors the ProseMirror tree:

- the built-in identity projection is used automatically
- the user-facing API remains close to current v2

Illustrative default usage:

```ts
syncPlugin()
configureYProsemirror({
  ytype,
  attributionManager
})
```

Conceptually, this is just a built-in projection whose source model is the tree-shaped `ytype`.

## Projection Contract

This section defines the projection interface.

### Projection Types

```ts
type ProjectedDelta = import('lib0/delta').DeltaAny

type ProjectionContext = {
  doc: Y.Doc
  origin: any
  mutex: <T>(fn: () => T) => T
  cache: Map<any, any>
  attributionManager: Y.AbstractAttributionManager | null
}
```

Notes:

- `ProjectedDelta` is the canonical rendering and write-back representation.
- `ProjectionContext` is intentionally concrete. It is not an unbounded escape hatch.
- `cache` is created per active projection binding and persists across transactions.
- the sync layer owns cache lifetime and MUST discard the cache when the binding is replaced or destroyed.
- the projection owns cache contents and invalidation rules within that lifetime.

### Projection Interface

```ts
type Projection<
  SourceModel = unknown,
  Address = unknown,
  ChangeSet = unknown
> = {
  readProjectedDelta(args: {
    source: SourceModel
    context: ProjectionContext
  }): ProjectedDelta

  readProjectedAttributedDelta(args: {
    source: SourceModel
    attributionManager: Y.AbstractAttributionManager
    context: ProjectionContext
  }): ProjectedDelta

  applyProjectedDelta(args: {
    source: SourceModel
    delta: ProjectedDelta
    context: ProjectionContext
  }): void

  observeProjectedChanges(args: {
    source: SourceModel
    attributionManager: Y.AbstractAttributionManager | null
    context: ProjectionContext
    onChange: (delta: ProjectedDelta) => void
  }): () => void

  pmPosToProjectedAddress(args: {
    pos: import('prosemirror-model').ResolvedPos
    source: SourceModel
    pmDoc: import('prosemirror-model').Node
    attributionManager: Y.AbstractAttributionManager | null
    context: ProjectionContext
  }): Address

  projectedAddressToPmPos(args: {
    address: Address
    source: SourceModel
    pmDoc: import('prosemirror-model').Node
    attributionManager: Y.AbstractAttributionManager | null
    context: ProjectionContext
  }): number | null

  projectedRangeToSourceChangeSet(args: {
    from: number
    to: number
    source: SourceModel
    pmDoc: import('prosemirror-model').Node
    attributionManager: Y.AbstractAttributionManager
    context: ProjectionContext
  }): ChangeSet
}
```

## Rationale For The Interface

### `readProjectedDelta`

This returns the projection of source content without attribution.

It is used when:

- computing the visible projected content
- comparing current PM content against projected source content
- handling non-attributed bindings

### `readProjectedAttributedDelta`

This returns the projection of source content with source-native attributions lifted into projected space.

This is the most important method in the contract.

Its output MUST be directly consumable by the current PM rendering pipeline:

- attribution metadata can be mapped to PM marks
- delta content can be turned into PM steps

This resolves the design ambiguity around `readAttributed`: it returns a projected attributed delta, not an arbitrary logical tree.

### `applyProjectedDelta`

This is the primary PM → source write-back contract.

`@y/prosemirror` already has a delta-oriented local write path. The projection design should preserve that.

The flow is:

1. read projected source content as delta
2. read current PM content as delta
3. compute the projected delta diff
4. call `applyProjectedDelta(...)`

The projection is responsible for applying that projected delta back into source Yjs mutations.

This avoids requiring every projection to expose a bespoke semantic op algebra.

### `observeProjectedChanges`

This is the primary source → PM remote update contract.

It solves the biggest omission in earlier proposals: how remote source changes become projected incremental updates.

The projection may implement this in different ways internally:

- project source events incrementally
- re-read projected deltas and diff them internally
- combine both strategies

But the public contract is always the same:

- emit projected deltas suitable for the PM update pipeline

If `attributionManager` is `null`, the emitted deltas must be non-attributed projected deltas.

If `attributionManager` is present, the emitted deltas must be projected deltas that already carry projected attribution metadata suitable for the PM rendering pipeline.

Implementations may satisfy this in different ways internally:

- incrementally project attributed source events directly
- re-read the full projected attributed state and compute a projected diff internally
- combine both strategies

However, the callback contract is fixed: `onChange(...)` receives the actual projected delta to apply, not merely a notification that something changed.

Implementations for large projected documents SHOULD prefer truly incremental projection where full re-read-and-diff becomes too expensive, but correctness takes precedence over minimal recomputation.

The unsubscribe function returned by `observeProjectedChanges(...)` is owned by the sync layer. It MUST be called when:

- the active source binding changes
- the active projection changes
- the plugin view is destroyed

### `pmPosToProjectedAddress` / `projectedAddressToPmPos`

These are the primary position and awareness hooks.

They replace the assumption that PM positions always map directly to a tree-shaped Y path.

### `projectedRangeToSourceChangeSet`

This is required.

If a projection supports attribution-aware rendering, it must also support mapping projected ranges back to source change sets for accept/reject semantics.

The `from` and `to` inputs are positions in the currently rendered ProseMirror document. When attribution is active, that rendered document MAY include visible deletions, suggestion content, or other attribution-derived structure, and the projection MUST interpret the range against that rendered view.

The returned `ChangeSet` MUST be compatible with the accept/reject API exposed by the source-side attribution manager used by the binding.

## SourceModel Requirements

`SourceModel` is not arbitrary application data.

It must be a source root backed by actual Yjs types and reachable from a real `Y.Doc`.

Examples:

- a tree-shaped `Y.XmlFragment`
- a `Y.Map` containing block content and ordering arrays
- a table model composed of `Y.Map`s and `Y.Array`s
- a normalized store of rows, columns, and cell fragments

The projection is responsible for reading those source Yjs types and lifting their source-native attribution information into projected deltas.

## Projected Delta Semantics

Projected deltas should use the same structural assumptions as the current `@y/prosemirror` sync utilities:

- inserted projected content
- retained projected content
- deleted projected content where attribution makes it visible
- projected formatting / mark metadata
- nested projected structures where needed

The projection may reorder, normalize, or reassemble source content into projected structure, but its delta output must still obey the delta invariants expected by the PM rendering layer.

## Applying Projected Deltas Back To Source

`applyProjectedDelta(...)` is the central hard problem for non-trivial projections.

The design intentionally leaves the internal strategy open, but it constrains the observable behavior.

The projection may:

- translate projected delta changes directly into Yjs edits on source types
- interpret certain projected delta patterns as reorder or structural operations
- fall back to coarser replacement semantics where exact inversion is not practical

For reorder-heavy projections, this usually requires delta-pattern recognition.

Example:

- a projected delete at position A followed by a projected insert at position B may represent a move of an existing logical entity rather than a true delete plus re-create

The projection is responsible for recognizing such patterns when it wants to preserve source identity.

If the projection cannot recognize or preserve that semantic structure, it MAY fall back to coarser replacement behavior. In that case, source identity may be lost, and projection authors MUST treat that as a real tradeoff rather than an implementation detail.

The important constraint is:

- the user-facing write contract is projected delta in, source mutation out

Not every projection must expose or persist intermediate semantic operations.

## Optional Semantic Operations

Although semantic ops are not the core write contract, projections may still define them internally or expose them for debugging.

Examples:

- move block
- reorder list item
- move row
- move column
- update cell

These are useful for:

- better projection implementations
- testing and debugging
- future higher-level APIs

But they are not required by the core spec.

## Remote Change Propagation

The projection must provide remote change propagation through `observeProjectedChanges(...)`.

This is necessary because the current v2 remote path is incremental and delta-based:

- Yjs emits events
- those events produce deltas
- deltas become PM steps

The projection spec preserves that shape.

Internal implementation is deliberately flexible, but the projection MUST guarantee:

- a remote source change causes a corresponding projected delta to be emitted
- the delta is valid against the currently rendered projected document
- repeated source changes are observed consistently under the same mutex model

If a projection cannot cheaply produce an incremental projected attributed delta, it MAY internally re-read the full projected state and compute the projected delta diff before emitting the callback result.

This preserves correctness while allowing implementations to trade computation for simplicity.

## Transaction And Mutex Semantics

The current v2 plugin already relies on mutex and transaction discipline to prevent re-entrancy and inconsistent state. The projection model must do the same.

The following rules apply:

- all source writes triggered from `applyProjectedDelta(...)` MUST occur within source `doc.transact(...)`
- all remote projected change notifications emitted by `observeProjectedChanges(...)` MUST be guarded by the sync mutex
- projection callbacks MUST NOT dispatch PM updates outside the sync layer's mutex discipline
- projection caches, if any, MUST be invalidated only at source transaction boundaries or in response to observed source changes

The projection is allowed to cache derived state, but cache behavior must be deterministic and transaction-safe.

## Undo / Redo Semantics

Undo and redo remain source-native.

This spec assumes:

- source mutations produced by `applyProjectedDelta(...)` are normal Yjs transactions
- Yjs undo machinery operates over those source transactions
- projections do not need to define their own inverse operation algebra

This preserves the most coherent source-of-truth model.

If a projection internally interprets projected deltas as semantic operations, that is an implementation detail. Undo/redo still works through the underlying source Yjs mutations.

## Schema Validity

Projected deltas MUST describe content that is valid for the active ProseMirror schema.

The current PM rendering pipeline ultimately turns deltas into ProseMirror transactions and nodes. If a projection emits a delta that would create schema-invalid content, the PM application path will fail.

Projection implementations MUST therefore ensure that:

- projected structure is schema-valid
- required attributes are present
- nesting rules are obeyed
- emitted deltas remain valid against the schema currently used by the editor

Schema validity should be treated as part of projection correctness and should be covered by conformance testing.

## Position Mapping And Address Model

Projected positions should not be modeled as plain PM positions or as plain source-tree paths.

The projection must define a **projected address** model.

In most practical cases, projected addresses should be hybrid:

- a structural address that identifies the projected entity
- a source-native `Y.RelativePosition` within the content-bearing source type

Examples:

- block id + `RelativePosition` inside the block content
- list item id + `RelativePosition` inside item content
- row id + column id + `RelativePosition` inside cell content

This is the recommended address model because it preserves:

- structural identity through reorder
- sub-content stability through Yjs native relative positions

## Awareness And Selection Mapping

Awareness should use projected addresses, not raw PM positions.

The local flow is:

1. local PM selection
2. `pmPosToProjectedAddress(...)`
3. publish projected addresses into awareness

The remote flow is:

1. receive projected addresses from awareness
2. `projectedAddressToPmPos(...)`
3. render decorations in the current PM document

This preserves awareness semantics through reorder-heavy projections.

Selections must also resolve against the currently rendered projected view, including attribution-visible deletions and insertions where applicable.

## Accept / Reject Changes

Accept/reject remains source-native.

The projection's role is only to map projected selections and ranges back into source change sets.

The required flow is:

1. user selects a projected PM range
2. projection maps the projected range to a `ChangeSet`
3. source attribution manager applies accept/reject using that source change set

This is why `projectedRangeToSourceChangeSet(...)` is required.

## Error Handling And Fallback Behavior

Projection implementations MUST handle failure explicitly.

### `applyProjectedDelta(...)`

If a projection cannot meaningfully reverse-project a delta, it MUST either:

- apply a documented coarse fallback that still produces a correct source state, or
- throw without committing a partial write

Partial source application is not allowed.

### `observeProjectedChanges(...)`

If a projection detects that an emitted incremental delta is no longer trustworthy against the current projected document state, the sync layer SHOULD fall back to:

- a full projected re-read
- a projected diff against current PM content
- a replace-style reconciliation

This fallback is allowed because correctness is more important than preserving the smallest possible remote incremental patch.

### `projectedAddressToPmPos(...)`

If an address no longer resolves because the target entity or content is gone, the method returns `null`.

The caller may then:

- drop the awareness decoration
- collapse to a nearest boundary if the projection defines such behavior

The resolution behavior MUST be deterministic.

## Lists, Blocks, And Tables

This spec is intended to support structures where projection matters.

### Blocks

Source model examples:

- `blocksById: Y.Map`
- `blockOrder: Y.Array`

Projected addresses:

- block id + `RelativePosition`

### Lists

Source model examples:

- `itemsById`
- `itemOrder`

Projected addresses:

- list item id + `RelativePosition`

### Tables

Source model examples:

- `rowsById`
- `rowOrder`
- `columnsById`
- `columnOrder`
- cells stored by row/column identity

Projected addresses:

- row id + column id + `RelativePosition`

These examples are not special cases in the spec. They are ordinary uses of the projection contract.

## Nested Projections

The spec allows, but does not require, nested projections.

If nested projections are supported, they must compose deterministically:

- parent projections define how child projected regions are discovered
- child projections define projected deltas, addresses, and range mapping for those regions
- composed projected addresses must remain unambiguous

Nested composition is an advanced capability, but it does not require changing the core projection contract.

## Relationship To Existing v2 Code

The projection spec is intended to slot into the current v2 architecture with minimal conceptual churn.

The key generalization is:

- current v2 reads deltas directly from `ytype`
- the projection model reads projected deltas from the projection

Everything else remains familiar:

- projected attributed delta
- attribution metadata mapped to PM marks
- projected delta applied as PM steps
- projected delta diff used for local write-back

This preserves the strongest parts of the existing codebase.

## Virtual YType Compatibility

A projection may internally be implemented as a virtual type adapter that offers methods analogous to:

- `toDeltaDeep(...)`
- `applyDelta(...)`
- `observeDeep(...)`

This can be a useful compatibility technique because the current plugin already revolves around that interface style.

However, the public abstraction in this spec remains a projection contract, not a requirement to literally implement `YType`.

This keeps the design flexible while still allowing compatibility-oriented implementations.

## Invariants

Every projection implementation MUST satisfy the following invariants.

### Content Invariants

- projected content is deterministic for a given source state
- projected attributed content is deterministic for a given source state and attribution manager
- projected deltas emitted by observation are valid against the current projected document

### Address Invariants

- projected addresses are stable across reorder of the entities they identify
- projected addresses resolve deterministically to PM positions when the target remains representable
- when the target is no longer representable, resolution fails deterministically or falls back to a defined nearest boundary

### Change-Set Invariants

- projected ranges map deterministically to source change sets
- accept/reject on a projected range must act on the intended source changes

### Transaction Invariants

- source writes occur inside source transactions
- remote notifications respect mutex discipline
- caches are invalidated consistently

### Schema Invariants

- projected deltas are valid for the active ProseMirror schema
- fallback reconciliation paths also preserve schema validity

## Conformance And Testing

Projection correctness is subtle. Implementations should be validated by a conformance suite.

At minimum, such a suite should verify:

- `readProjectedDelta` round-trips with rendered PM state
- `readProjectedAttributedDelta` preserves attribution traceability
- `applyProjectedDelta` produces the intended source mutations
- `applyProjectedDelta` either preserves source identity where intended or falls back in a documented way
- remote source changes produce correct projected incremental deltas
- remote source changes with attribution produce projected attributed deltas when attribution is active
- projections remain schema-valid under both normal and fallback reconciliation paths
- projected addresses survive reorder
- awareness addresses resolve consistently on multiple clients
- projected range to source change-set mapping behaves correctly for accept/reject

The spec strongly recommends that `@y/prosemirror` ship a reusable conformance harness for projection implementations.

## Recommended Built-In Projection

The library should include a built-in identity projection that formalizes today's default tree-shaped behavior.

That projection should:

- read deltas directly from the bound tree-shaped source type
- apply projected deltas directly to that source type
- observe projected changes directly from that source type
- use Yjs `RelativePosition` for projected addresses

This preserves the existing plug-and-play API while making the general projection model explicit.

## User-Facing API Shape

The default path remains:

```ts
syncPlugin()
configureYProsemirror({
  ytype,
  attributionManager
})
```

The projected path becomes:

```ts
syncPlugin({
  projection
})

configureYProsemirror({
  source,
  projection,
  attributionManager
})
```

Where:

- `source` is the projection's source root
- `projection` is the projection implementation
- `attributionManager` is still a source-native Yjs attribution manager

## Open Questions

- What exact projected delta schema should be standardized for non-tree projections?
- Should projected addresses have a standard envelope for serialization over awareness?
- How should nested projections encode composed projected addresses?
- Should the conformance harness be part of the public package or development tooling?
- Which debug hooks should the projection contract expose without making semantic ops part of the core API?

## Recommendation

`@y/prosemirror` should adopt projected attributed delta as its generalized binding contract while keeping attribution source-native.

This yields a coherent design:

- source docs remain real
- attribution remains real
- suggestions remain real
- PM rendering remains delta-based
- arbitrary source document models become possible
- the common tree-shaped case remains simple

That combination is the strongest generalization of the current v2 direction.
