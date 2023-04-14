To map variants or positions onto protein structures, we need a reference database of structural information. This database is generated using the `makestructuraldb` command. 

### Input files

* **PDB file(s)** or **a file with a list of PDBs** in **.pdb** or **.cif** formats. Also accepts compressed files in **.gz** format.
* A BLAST database that was generated using the `makeblastdb` BLAST command. 

### Input arguments
The program accepts the following input arguments:

* `--pdb` (required): the path to one or more PDB files.
* `--blast_db` (required): the path to the proteome files, which are the output of makeblastdb.
* `-o/--out`: the output directory where results will be saved. By default, the directory is set to "./structural_db".
* `-d/--dist`: the inter-residue distance threshold in angstroms. The default value is 5.
* `-t/--int-type`: the interface definition. The options are: 'noh' (by default) to calculate distance considering heavy atoms only; 'calpha' to compute CA-CA distance; or 'cbeta' to measure distances between CB-CB (CA in the case of Glycine).
* `-e/--evalue`: the e-value threshold in BLAST. The default value is 1e-7.
* `--pident`: the percent identity threshold between the query (PDB chain) and hit (protein) sequences. The default value is 20 percent.
* `-c/--coverage`: the percent coverage threshold of the protein sequence (how much of the protein sequence is covered by the PDB sequence). The default value is 0 percent.
* `--interaction`: the interaction type. The options are: 'protein', 'ligand', 'nucleic', a combination of the previous separated by space, or 'all' (by default).
* `--biolip`: consider the BioLiP list (https://zhanggroup.org/BioLiP/ligand_list) to remove artifact ligands? The default value is False.
* `-p/--parallel`: parallelize the process. The default value is False.
* `-j/--jobs`: the number of jobs to run in parallel. The default value is 1.

### What `makestructuraldb` does

The `makestructuraldb` command performs several tasks:

1. **Extracts PDB chain sequences**: `makestructuraldb` extracts the amino acid sequences of each chain in the PDB files provided. This is necessary because we need to compare the sequences of the proteins in our dataset to those in the PDBs.

2. **BLAST PDB chain sequences against target proteome**: The chain sequences extracted from the PDBs are compared against the proteome of interest using BLAST. This step involves two parts:

     * **Generate BLAST database**: First, we need to create a BLAST database from the proteome of interest. This is done using the makeblastdb command, which accepts a FASTA file containing the protein sequences.

     * **BLAST search**: the BLAST search is done automatically using the PDB chain sequences as queries and the target proteome as the subject. The search is performed using the blastp program from the BLAST suite of tools.

3. **Filtering of BLAST hits**: After running the BLAST search, we filter the hits based on user-defined criteria such as e-value, identity percent, and coverage. This step ensures that only high-quality hits are used to create the reference database.

4. **Retrieves structural data of hits**: For the hits that pass the filtering step, we retrieve the corresponding structural data. This includes information about the atomic coordinates of the protein.

5. **Calculates interfaces**: Finally, `makestructuraldb` calculates the interfaces between proteins, ligands, and nucleic acids based on a distance cutoff. 

### Output
The output is a set of compressed files, each containing the structural data for individual proteins that obtained hits in the filtering step. These files will be used in subsequent steps of the workflow to map variants or positions onto the corresponding protein structures.

In summary, the following directories and files are generated:

    |__structural_db
         |_____makestructuraldb.report
         |_____pdb_chainseqs
         |      |_____PDB_prot_nuc_lig_db.txt
         |_____structuralDB
                |_____prot_ID1.txt.gz
                |_____prot_ID2.txt.gz        
                |_____...        
                |_____prot_IDn.txt.gz        

By default, a directory called *structural_db* is created containing file *makepsdb.report* which informs about the the executed command and the *structuralDB* directory which contains the protein structural database by protein ID.

Regarding the *PDB_prot_nuc_lig_db.txt* file, it contains information about the existing chains within the processed PDBs, such as their length, how many are they or their name. 

Each of the files in the structurealDB directory consist of a 26 column tab-delimited file. In all cases, **"PDB chain"** refers to the extracted PDB chain or query sequence from each PDB file and **"Protein"** refers to the hit sequence found with the BLAST search against the target proteome. A more detailed description of the meaning of each column ID is specified in the table below.


| Column name                              | Notes                                                                                                                                           |
|:-----------------------------------------|:--------------------------------------------------------------------------------------------------------------------|
| **Protein_accession**  | Target protein ID Length of the target protein sequence   |
| **Protein_length**     | Length of protein sequence  |
| **Protein_position**                     | Positions relative to the target protein sequence  |
| **Protein_aa**                           | Amino acids corresponding to the target protein positions                                                                                           |
| **PDB_code**                             | PDB ID                                                                                                                                              |
| **PDB_chain**                            | ID of the template PDB protein chain                                                                                                                |
| **PDB_chain_length**                     | Length of PDB chain sequence                                                                                                                    |
| **PDB_3D_position**                      | Position in the PDB chain **structure**                                                                                                           |
| **PDB_seq_position**                     | Position in the PDB chain **sequence**                                                                                                              |
| **PDB_aa**                               | Amino acids corresponding to both the PDB sequence and 3D positions                                                                                 |
| **Evalue**                               | E-value of the alignment between the query or PDB chain sequence and the target protein                                                             |
| **Pident**                               | Identity percent between the query (PDB chain) and the target sequence (protein).                                                                   |
| **Protein_coverage**                     | Coverage (%) of the target protein by the PDB chain sequence                                                                                        |
| **Length_alignment**                     | Total length of the alignment between the query or PDB chain sequence and the target protein                                                        |
| **Interaction_type**                     | Type of interface interaction: "protein","nucleic" or "ligand". NA means no interaction which represents the positions of the rest of the structure |
| **PDB_interacting_chain**                | Interacting PDB chain ID with the template PDB chain. NA means no interaction which represents the positions of the rest of the structure           |
| **PDB_interacting_3D_position**          | Position in the interacting PDB chain **structure**                                                                                                 |
| **PDB_interacting_aa**                   | Amino acids corresponding to the interacting PDB structure positions                                                                                |
| **Interface_min_distance**               | Minimum existing distance between the pair of selected positions participating in the interface                                                     |
| **PDB_B\_factor**                        | Minimum B factor (or pLDDT in the case of AF2 models) observed in each PDB 3D position                                                              |
| **PDB_interacting_B\_factor**            | Minimum B factor (or pLDDT in the case of AF2 models) observed in each PDB interacting 3D position                                                  |
| **Protein_alignment_start**              | Alignment start position in target protein sequence                                                                                                 |
| **Protein_alignment_end**                | Alignment end position in target protein sequence                                                                                                   |
| **PDB_alignment_start**                  | Alignment start position in PDB chain protein sequence                                                                                              |
| **PDB_alignment_end**                    | Alignment end position in PDB chain protein sequence                                                                                                |
| **Structure_feature_id**                 | As `PDB_code`\_`Protein_accession`\_`PDB_chain`\_`PDB_interacting_chain`\_`Interaction_type`                                                        |

