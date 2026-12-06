# Agent instructions

YOU CANNOT HAVE AI AS A CO-AUTHOR, OR YOUR CONTRIBUTIONS WILL BE REJECTED.

Never add AI author, committer or identity-bearing attribution trailers.
Preserve legitimate human history, including historical opaque or empty Git
addresses. Fork-only attribution tooling, pins, checks and upstream boundaries
are documented in [CONTRIBUTING.md](CONTRIBUTING.md). Invoke the installed
shared component; do not copy its validator. Reserve the shared check slot
before conformance or full-history audits, and preserve ignored build evidence.

Follow the shared 0SFS rules in [../.github/AGENTS.md](../.github/AGENTS.md).

This checkout is the maintained 0SFS fork of JSBSim. Its `master` carries the fork's
own work, the WASM SDK under `wasm/` among it, and pull requests to JSBSim-Team
are cut from review branches that hold only what each one changes. This file is
the fork's and never goes into one. How the fork is built, packaged and used by
0SFS: `../fly/docs/jsbsim.md`; how upstream contributions are made:
`../research/jsbsim-upstream-contribution-policy.md`.

## Compute

- Compute something once; compute it twice only when that is the cheapest way.
  A value the model reads every step and that changes rarely is computed when it
  changes, not every step; a check that runs repeatedly stops when it has
  nothing left to do.
- Anything here that draws, such as a demo page under `wasm/`, draws a frame only
  when what it shows changes, as FOSS Earth's
  [render on demand](../../foss-earth/docs/render-on-demand.md) describes.

## UI

- A dropdown is as wide as its own text, its longest option, and never stretched
  to its row, column or panel, as in FOSS Earth's
  [UI layout](../../foss-earth/docs/ui-layout.md#dropdowns-fit-their-own-text).
