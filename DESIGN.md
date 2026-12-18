# zovog design notes

These design notes explain why zovog keeps its encode trace report sorted, small and free of runtime dependencies.

Covers encode trace for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Default ports (80, 443) are usually dropped in canonical form, so this case is handled explicitly.
