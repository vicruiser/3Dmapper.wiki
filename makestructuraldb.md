To map variants or positions onto protein structures, we need a reference database of structural information. This database is generated using the `makestructuraldb` command. 

### Input files

* PDB file(s) or a file with a list of PDBs in `.pdb` or `.cif` formats. Also accepts compressed files in `.gz` format.
* A BLAST database that was generated using the `makeblastdb` BLAST command. 

### Input arguments
Note: Crystallographic artifacts can be removed with the option `-b`, based on the [BioLiP artifact ligand list](https://zhanggroup.org/BioLiP/ligand_list). For the full list of possible input arguments, execute 'makeinterfacedb -h'.

### What `makestructuraldb` does

The `makestructuraldb` command performs several tasks. :

1. **Extract PDB chain sequences**: `makestructuraldb` extracts the amino acid sequences of each chain in the PDB files provided. This is necessary because we need to compare the sequences of the proteins in our dataset to those in the PDBs.

2. **BLAST PDB chain sequences against target proteome**: The chain sequences extracted from the PDBs are compared against the proteome of interest using BLAST. This step involves two parts:

     * **Generate BLAST database**: First, we need to create a BLAST database from the proteome of interest. This is done using the makeblastdb command, which accepts a FASTA file containing the protein sequences.

     * **BLAST search**: the BLAST search is done automatically using the PDB chain sequences as queries and the target proteome as the subject. The search is performed using the blastp program from the BLAST suite of tools.

3. **Filtering of BLAST hits**: After running the BLAST search, we filter the hits based on user-defined criteria such as e-value, identity percent, and coverage. This step ensures that only high-quality hits are used to create the reference database.

4. **Retrieve structural data of hits**: For the hits that pass the filtering step, we retrieve the corresponding structural data. This includes information about the atomic coordinates of the protein.

5. **Calculate interfaces**: Finally, `makestructuraldb` calculates the interfaces between proteins, ligands, and nucleic acids based on a distance cutoff. 

### Output
The output is a set of compressed files, each containing the structural data for individual proteins that obtained hits in the filtering step. These files will be used in subsequent steps of the tutorial to map variants or positions onto the corresponding protein structures.
