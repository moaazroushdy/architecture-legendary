# ripple-dependency-analysis

Before coding, map what a change touches and where new code belongs.

Steps: 1) Name the change in domain language. 2) Find owning bounded context/module — placement is decided by ownership, not by file type. 3) Trace inbound dependents (who calls/imports it), outbound dependencies (what it needs), data ripple (tables, events, caches, indexes), contract ripple (API/event schema consumers), test ripple, deploy ripple. 4) Score blast radius: files, modules, teams, data migrations, public contracts. 5) If ripple crosses a module boundary through internals, stop: add/extend the public contract or move the code. 6) Record in templates/RIPPLE-REPORT.md before writing code. Tools: NetArchTest/ArchUnitNET (.NET), import-linter (Python), dependency-cruiser (JS).

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
