  - [`makestructuraldb`](https://github.com/vicruiser/3Dmapper/wiki/makestructuraldb): Creates a protein structure database which automatically computes protein-protein, protein-ligand and protein-nucleic interfaces if any.
``` markdown
makestructuraldb -pdb /path/to/pdb/file.pdb --blast_db /path/to/target_proteomeDB
```
  - [`makevariantsdb`](https://github.com/vicruiser/3Dmapper/wiki/makevariantsdb): Splits a file containing protein variants/positions to enable efficient mapping onto 3D structures afterwards. 
``` markdown
makevariantsdb -vf /path/to/variants/file
```
  - [`mapper`](https://github.com/vicruiser/3Dmapper/wiki/mapper): Maps variants/protein positions to the structure of proteins, including their interfaces. 
``` markdown
mapper -pid protein *or* transcript *or* gene *or* variantID -psdb /path/to/structuralDB -vdb /path/to/variantDB/ -ids idmapping_file.txt -csv
```
  - [`makevisualization`](https://github.com/vicruiser/3Dmapper/wiki/makevisualization): Generate [ChimeraX](https://www.rbvi.ucsf.edu/chimerax/) scripts (.cxc) to visualize the mapping results. 
``` markdown
makevisualization -p PDB_code -i InterfacePositions.csv -o output/folder/ -n script_base_name
```

The complete list of input arguments for each of the commands is available when typing `-h`. 