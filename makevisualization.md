Once you have the mapped positions or variants in the CSV files from the mapper command output, you can visualize your results in 3D using ChimeraX. Here is how to do it:

Usage Example:
```bash
makechimera -p PDB_code -i InterfacePositions.csv -s StructurePositions.csv -o output/folder/ -n script_base_name
```

### Input Arguments:
* -p / --pdb_code: Provide the PDB code for the protein structure to visualize in ChimeraX. If you have more than one PDB code, provide them separated by spaces. If no biological assembly is provided (i.e. pdb_code.pdb1 for biological assembly 1), one script will be generated for each biological assembly available in the CSV file/s provided.
* --pdb_list: Allows the string passed to the -p argument to be a TXT file containing any number of PDB codes separated by spaces, tabs or new lines.
* -i / --interface_positions: The CSV file resulting from the mapper command output, containing the positions or variants mapped to protein interfaces.
* -s / --structure_positions: The CSV file resulting from the mapper command output, containing the positions or variants mapped to any part of the protein structure other than the interfaces (Note: at least one CSV file containing either the interface positions or the structure positions must be provided).
* -o / --output: The output folder in which the script/s will be written.
* -n / --name: The base name for the script/s.
To learn about additional arguments (including filter and customization options for the scripts) run makevisualization -h.

