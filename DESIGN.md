# bomuf design notes

These design notes explain why bomuf keeps its flash report report sorted, small and free of runtime dependencies.

Goal: flash report for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- XMP and IPTC can hold conflicting values for the same field, so this case is handled explicitly.
