# Protein Conformation Distance Tool

Interactive single-file HTML tool that measures how far each residue's C-alpha atom moves between two conformations of the same protein, for example class I viral fusion protein prefusion to postfusion.

Download `protein_conformation_distance.html` and open it in your browser. No installation is needed.

## Features

- Load structures by PDB ID (fetched from RCSB, needs internet) or upload PDB / mmCIF files
- Choose the chain for each structure
- Match residues by residue number (with optional offset) or by sequence alignment
- Superpose structure B onto structure A using anchor regions you choose, all matched residues, or all matched residues with outlier rejection
- Compare only the residues you care about: enter ranges such as 150-190, 215, 400-420 (Structure A numbering). With 60 residues or fewer the plot labels every residue and distance
- Per-residue C-alpha distance plot with shaded regions, threshold line, and SVG / PNG export
- 3D view as cartoon (helix ribbons, strand arrows, loop tubes) or C-alpha trace, colored by structure or by distance, with optional displacement lines
- Export of per-residue distances and a summary as CSV or Excel (.xlsx)

## How to use

1. Load Structure A (for example prefusion) and Structure B (for example postfusion).
2. Add regions (name, start, end, in Structure A numbering). Tick Anchor on regions that stay rigid between the two conformations.
3. Click Calculate distances.
4. Optional: type residue ranges under Residues to show to focus the plot, table, 3D view and exports on those residues. The superposition does not change.

For trimeric proteins, compare one protomer (one chain from each structure). Distances depend on the superposition you choose, so report which anchor region was used.

## Notes

- Only C-alpha atoms of standard amino acids are used. The first model of each file is used.
- Secondary structure for the cartoon comes from HELIX / SHEET records in the file when present, otherwise it is estimated from C-alpha geometry.
- The synthetic demo button loads made-up data to try the interface. It is not a real protein.

## License

MIT License. See [LICENSE](LICENSE).
