# Protein Conformation Distance Tool

Interactive single-file HTML tool that measures how far each residue's C-alpha atom moves between two conformations of the same protein, for example class I viral fusion protein prefusion to postfusion.

Download `protein_conformation_distance.html` and open it in your browser. No installation is needed.

## Features

- Load structures by PDB ID (fetched from RCSB, needs internet) or upload PDB / mmCIF files
- Choose the chain for each structure
- Match residues by residue number (with optional offset) or by sequence alignment
- Superpose structure B onto structure A using anchor regions you choose, all matched residues, or all matched residues with outlier rejection
- Per-residue C-alpha distance plot with shaded regions, threshold line, and SVG / PNG export
- 3D C-alpha trace viewer, colored by structure or by distance, with displacement lines
- CSV export of per-residue distances and aligned coordinates

## How to use

1. Load Structure A (for example prefusion) and Structure B (for example postfusion).
2. Add regions (name, start, end, in Structure A numbering). Tick Anchor on regions that stay rigid between the two conformations.
3. Click Calculate distances.

For trimeric proteins, compare one protomer (one chain from each structure). Distances depend on the superposition you choose, so report which anchor region was used.

## Notes

- Only C-alpha atoms of standard amino acids are used. The first model of each file is used.
- The synthetic demo button loads made-up data to try the interface. It is not a real protein.

## License

MIT License. See [LICENSE](LICENSE).
