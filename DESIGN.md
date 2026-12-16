# dagux design notes

These design notes explain why dagux keeps its bom detect report sorted, small and free of runtime dependencies.

Goal: bom detect for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- External entities can read local files if the parser resolves them (XXE), so this case is handled explicitly.
