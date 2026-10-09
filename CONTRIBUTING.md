# Maintained fork contribution instructions

YOU CANNOT HAVE AI AS A CO-AUTHOR, OR YOUR CONTRIBUTIONS WILL BE REJECTED.

AI author, committer and identity-bearing attribution trailers are also prohibited.
Preserve legitimate human credit and asset/license provenance. Technical discussion
of tools is permitted. Onboard identities through the reviewed registry when
approved mode is enabled. Run the installed common validator and consumer conformance
locally, then the component's documented checks. Authorship checks cover every
change, including documentation and content. Workflow/policy updates use the
coordinator's trusted review path. Never publish synthetic invalid fixture commits.

These instructions govern the maintained `Felipegalind0/jsbsim` fork. Its native
engine and `wasm/` SDK retain their existing owners, licenses and build contracts.
The root npm manifest is private development tooling only; it does not replace
`wasm/package.json`, add a runtime dependency, build native code or package WASM.
The shared component's AGPL-3.0-only license applies to that dependency; original
JSBSim, SDK and third-party notices remain intact.

Upstream contributions remain focused review branches under the existing
[upstream contribution policy](../../0sfs/docs/jsbsim-upstream-contribution-policy.md).
Do not send this fork's governance, caller, root tooling manifests or CI artifact
upstream. Preserve upstream human headers, history, review branches and open PR
ancestry. Do not invent addresses for historical non-mailbox or empty Git fields,
rewrite upstream history, hide a failing range or allow prohibited identities.

## Install and invoke the shared component

Use Node 22 or newer. Install the committed exact archive and lock from this
repository's root, independently of the SDK's locked build toolchain:

```sh
npm ci --offline --ignore-scripts --no-audit --no-fund --cache=build/npm-cache
```

The [development dependency record](ci/README.md) identifies the source, archive,
policy, required check and current distribution limits. The canonical config is
`.attribution.json`; `.attribution-release.json` records the reviewed dependency's
sealed executable/policy/fixture digests. No validator implementation is copied
into this fork.

After reserving the shared check slot, use an externally reviewed descriptor
stored in ignored `build/` and a new ignored fixture output directory:

```sh
npm run attribution:conformance -- --trusted-release build/attribution/trusted-release.json --output-root build/attribution/conformance
npm run attribution -- --repo . --refs-file build/attribution/publication.json
```

Obtain the trusted descriptor from the coordinator; a proposed change's own
descriptor is not its trust root. The publication manifest must explicitly list
the exact source, every intended branch/tag OID and full reachable ancestry,
including annotated tag metadata and the current metadata-only migration branch.
Preserved review and integration branches cannot be silently omitted to pass an
audit. Keep fixtures, logs, exact ref manifests and violation evidence in ignored
`build/`; synthetic invalid commits never enter this checkout's history.
Exit 0 means complete and clean, 1 means complete but rejected, and 2 means
incomplete or invalid. A range check does not replace a full publication audit.

The dedicated `.github/workflows/attribution-check.yml` is the canonical shared
caller for every pull request, push and merge-queue check request, with no path,
branch, tag or job filters. It is independent of the native/WASM workflows.
Its expected combined context is `attribution / Attribution policy`. The
coordinator must verify actual hosted source availability, context/App identity,
required settings, permitted admission methods, bypasses and negative/race
rehearsals before claiming remote enforcement. Local installation, source
preparation and fixture results are separate from hosted acceptance.
