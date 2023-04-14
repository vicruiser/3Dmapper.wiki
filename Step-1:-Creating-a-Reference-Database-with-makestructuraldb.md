To map variants or positions onto protein structures, we need a reference database of structural information. This database is generated using the `makestructuraldb` command. 
### Inputs

* PDB file(s) or a file with a list of PDBs in `.pdb` or `.cif` formats. Also accepts compressed files in `.gz` format.
* A BLAST database that was generated using the `makeblastdb` BLAST command. 

The `makestructuraldb` command performs several tasks. :

1. **Extract PDB chain sequences**: `makestructuraldb` extracts the amino acid sequences of each chain in the PDB files provided. This is necessary because we need to compare the sequences of the proteins in our dataset to those in the PDBs.

2. **BLAST PDB chain sequences against target proteome**: The chain sequences extracted from the PDBs are compared against the proteome of interest using BLAST. This step involves two parts:

     * **Generate BLAST database**: First, we need to create a BLAST database from the proteome of interest. This is done using the makeblastdb command, which accepts a FASTA file containing the protein sequences.

     * **BLAST search*: the BLAST search is done automatically using the PDB chain sequences as queries and the target proteome as the subject. The search is performed using the blastp program from the BLAST suite of tools.

3. **Filtering of BLAST hits**: After running the BLAST search, we filter the hits based on user-defined criteria such as e-value, identity percent, and coverage. This step ensures that only high-quality hits are used to create the reference database.

4. **Retrieve structural data of hits**: For the hits that pass the filtering step, we retrieve the corresponding structural data. This includes information about the atomic coordinates of the protein.

5. **Calculate interfaces*: Finally, `makestructuraldb` calculates the interfaces between proteins, ligands, and nucleic acids based on a distance cutoff. 

### Output
The output of Step 1 is a set of compressed files, each containing the structural data for individual proteins that obtained hits in the filtering step. These files will be used in subsequent steps of the tutorial to map variants or positions onto the corresponding protein structures.


***
### Example

In this example, we are going to **generate a structural database of human proteins**.

1)  Retrieve the human proteome in FASTA format. This can be done using a public repository such as [UniProt](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/reference_proteomes/Eukaryota/UP000005640/UP000005640_9606.fasta.gz) or [Ensembl](http://ftp.ensembl.org/pub/release-104/fasta/homo_sapiens/pep/Homo_sapiens.GRCh38.pep.all.fa.gz).

2)  Build a BLAST protein database for the BLAST search: 

``` markdown
makeblastdb -in target_proteome.fasta -dbtype prot -out target_proteome_db
```
This command will generate three files with name "target_proteome_db" and extensions `.phr`, `.pin` and `.psq`.

3)  Download a set of PDB files of interest. If you would like to retrieve structural data for proteins that currently do not have structure in PDB, you can download all the files in PDB and rely on sequence homology to find structural homologs.

4)  Build the structural database. You can input the PDB data in three different ways:

  - As a list of files directly specified in the command line:
``` markdown
makeinterfacedb -pdb pdb_dir/* --blast_db target_proteome_db
```
``` markdown
makestructuraldb -pdb pdbfile.cif --blast_db target_proteome_db
makestructuraldb --pdb 100d.cif.gz --blast_db human_proteome_uniprot --biolip --pident 50
```
-   As a plain text file (.txt) with one PDB file path per line: 
``` markdown
makeinterfacedb -pdb list_pdbs.txt --blast_db target_proteome_db
```
Note: Crystallographic artifacts can be removed with the option `-b`, based on the [BioLiP artifact ligand list](https://zhanggroup.org/BioLiP/ligand_list).

### Output

The output is a 22 column tab-delimited file. In all cases, **"PDB chain"** refers to the extracted PDB chain or query sequence from each PDB file and **"Protein"** refers to the hit sequence found with the BLAST search against the target proteome. A more detailed description of the meaning of each column ID is specified in the table below.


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



### Output
The following directories and files are generated:

    |__DBs
         |_____makepsdb.log
         |_____makepsdb.report
         |_____psdb
                |_____prot_ID1.txt
                |_____prot_ID2.txt        
                |_____...        
                |_____prot_IDn.txt        

By default, a directory called *DBs* is created containing files *makepsdb.log* and *makepsdb.report*, which inform about the the executed command and the *psdb* directory which contains the splitted files.