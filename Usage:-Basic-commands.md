## Commands

  - [`makestructuraldb`](#makestructuraldb): Create a protein structure database which includes protein-protein, protein-ligand and protein-nucleic interfaces.
``` markdown
makestructuraldb -pdb pdb_dir/* --blast_db target_proteome_db
```
  - [`makepsdb`](#makepsdb): Split the protein structure database. 
``` markdown
makepsdb -psdb makeinterfacedb_output.txt -s
```
  - [`makevariantsdb`](#makevardb): Split a variants file or positions file. 
``` markdown
makevariantsdb -vf variants.vep 
```
  - [`mapper`](#mapper): Map variants or protein positions to the structure of proteins, including their interfaces. 
``` markdown
mapper -pid ENSP00000356150 -psdb DBs/psdb -vdb DBs/varDB/ -ids dict_geneprot_GRCh38.txt  -csv
```
  - [`makechimera`](#makechim): Generate [ChimeraX](https://www.rbvi.ucsf.edu/chimerax/) scripts to visualize the mapping results. 
``` markdown
makechimera -p PDB_code -i InterfacePositions.csv -o output/folder/ -n script_base_name
```

The complete list of input arguments for each of the commands is available when typing `-h`. 