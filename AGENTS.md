# Engineering rules
Read docs/ARCHITECTURE.md before changes. World data is authoritative; view and animation never mutate it. Extend existing contracts before adding systems. Keep game rules outside core. Reuse Atlas smi-visual-pack/1; no parallel texture or animation format. Unknown chunks are not air. Test negative coordinates, boundaries, serialization and frozen simulation. No arbitrary code from manifests. Run node --test tests/*.test.mjs before publication. Report actual test results, not assumptions.

## Shared coding practice

For coding and documentation maintenance, use the [Superior MI agent-assisted engineering standard](https://github.com/Superior-MI-Labs/.github/blob/main/docs/architecture/AGENT-CODING.md). Keep this repository's existing owner, verification and release gates; use focused context, reproducible acceptance evidence and exact-revision review.
