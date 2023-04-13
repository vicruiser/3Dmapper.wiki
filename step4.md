
# <a name="makechimera"></a>  Results visualization with ChimeraX

Once you have your positions or variants mapped to protein structures, you can use the CSV files from the `mapper` output to generate ChimeraX scripts to visualize your results in 3D. Here is a usage example:

``` markdown
makechimera -p PDB_code -i InterfacePositions.csv -s StructurePositions.csv -o output/folder/ -n script_base_name
```

Input arguments:

- `-p` / `--pdb_code`: PDB code for the protein structure to visualize in ChimeraX. If no biological assembly is provided (i.e. `pdb_code.pdb1` for biological assembly 1), one script will be generated for each biological assembly available in the CSV file/s provided *(Note: more than one PDB code can be provided separated by spaces).* 
- `--pdb_list`: allows the string passed to the `-p` argument to be a TXT file containing any number of PDB codes separated by spaces, tabs or new lines.
- `-i` / `--interface_positions`: CSV file resulting from the `mapper` command, containing the positions or variants mapped to protein interfaces. 
- `-s` / `--structure_positions`: CSV file resulting from the `mapper` command, containing the positions or variants mapped to any part of the protein structure other than the interfaces (*Note:  at least one CSV file containing either the interface positions or the structure positions must be provided*).
- `-o` / `--output`: the output folder in which the script/s will be written.
- `-n` / `--name`: base name for the script/s.

To learn about additional arguments (including filter and customization options for the scripts) run `makevisualization -h` .

Example: 
``` markdown
makevisualization -p list_pdbs.txt --pdb_list -i ../3-mapper/3dmapper_results/csv/InterfacePositions_pident20.0_isoform_all_consequence_all.csv --force -s ../3-mapper/3dmapper_results/csv/StructurePositions_pident20.0_isoform_all_consequence_all.csv -is sphere

```