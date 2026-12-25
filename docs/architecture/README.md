# Architecture notes

Non-obvious constraints, quirks, and invariants that a reader cannot derive from the code alone. Numbered chronologically — never renumber.

Not decisions (those live in [`../adr/`](../adr/)) and not guides (those live in [`../guides/`](../guides/)). An item here describes *how the world is*, not *what we chose* or *how to do something*.

## Items

- [001 — The flag and verb tables move when they grow](001-tables-move-when-they-grow.md) (1.4.0)
- [002 — Every write goes through an output session](002-every-write-goes-through-an-output-session.md) (1.4.0)
- [003 — Nothing process-wide lives on the heap](003-nothing-process-wide-lives-on-the-heap.md) (1.5.3)
