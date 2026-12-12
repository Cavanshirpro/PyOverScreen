# PyOverScreen · roadmap

## Proposed delivery order

Use the linked checks to identify gaps first. If the current implementation already passes, record the evidence and skip the change. These proposals carry no release commitment.

1. Make profile restoration resilient to missing local media. [Checks 1.1 and 1.2](ARCHITECTURE.md#L15-L27)
2. Resolve detached targets without losing access to locked overlays. [Checks 2.1 and 2.2](ARCHITECTURE.md#L29-L41)
3. Compare packaged resources and window-manager behavior on Windows and X11. [Checks 3.1 and 3.2](ARCHITECTURE.md#L43-L55)

## Verification plan

Baseline `cb3e4ae6f5`. Read the [architecture preamble](ARCHITECTURE.md#system-boundary) and [agent rules](AGENTS.md). These proposed checks track evidence separately from feature delivery. Existing release plans and policies retain their priority.

Start with 1.1. Use its baseline for downstream comparisons. Within each group establish the normal case before the edge case. Record revision, environment, path, input and observed result beside each completed leaf. Keep partial work open and add child IDs without renumbering. Recheck parents after every change.

- [ ] 1.0 Overlay state — [contract](ARCHITECTURE.md#L15-L19)
  - [ ] 1.1 Save and reload a profile with two differently sized overlays. [Evidence criteria](ARCHITECTURE.md#L21-L23)
  - [ ] 1.2 Lock one overlay and verify the other remains interactive and unlocking is reachable. [Evidence criteria](ARCHITECTURE.md#L25-L27)

- [ ] 2.0 Window targeting — [contract](ARCHITECTURE.md#L29-L33)
  - [ ] 2.1 Move a test window under X11 and compare overlay placement. [Evidence criteria](ARCHITECTURE.md#L35-L37)
  - [ ] 2.2 Close a target and verify the overlay does not attach to an unrelated window. [Evidence criteria](ARCHITECTURE.md#L39-L41)

- [ ] 3.0 Packaged runtime — [contract](ARCHITECTURE.md#L43-L47)
  - [ ] 3.1 Launch a locally built package from a clean directory and open a local image. [Evidence criteria](ARCHITECTURE.md#L49-L51)
  - [ ] 3.2 Remove a media fixture and verify a recoverable error leaves other overlays running. [Evidence criteria](ARCHITECTURE.md#L53-L55)
