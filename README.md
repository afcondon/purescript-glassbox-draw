# glassbox-draw

The adapter between a [Glassbox](https://github.com/afcondon/purescript-glassbox)
machine and Hylograph's state-machine layout: it turns a machine's edge set
(`Glassbox.Edges.Edge`, identifiers only) into the vocabulary of
`DataViz.Layout.StateMachine` from
[hylograph-layout](https://github.com/afcondon/purescript-hylograph-layout).

```sh
spago install glassbox-draw
```

One module, `Glassbox.Draw`:

| | |
|---|---|
| `describe` | a `Spec` and its edge set as a `StateMachine`, labels resolved, commands carried on the states (`StateExtra`) and each edge's provenance on the edge (`EdgeExtra`) |
| `annotate` | each edge's place relative to the tree a navigator builds (spine, shortcut, ...) |
| `edgePairs` | the bare directed edge set |
| `inducedFrom` | the induced tree of a described machine, rooted at a given state |

It is a separate package from `glassbox` on purpose: running a machine needs
no drawing library, and a headless conformance runner or a host on a backend
without one should not have to take it. It draws nothing itself; the layout
gives geometry, and putting that on a page is the host's job.

Until 2026-12 it lived in `draw/` of the glassbox repository; its history
came with it.

MIT licensed.
