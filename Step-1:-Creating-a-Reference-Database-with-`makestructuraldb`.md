In the first part of the tutorial, we are going to generate a protein structural database related to 2 human transcripts with Ensembl IDs **ENST00000367182** and **ENST00000374005**.

### Build a BLAST protein database

1)  Retrieve the human proteome in FASTA format. This can be done using a public repository such as [UniProt](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/reference_proteomes/Eukaryota/UP000005640/UP000005640_9606.fasta.gz) or [Ensembl](http://ftp.ensembl.org/pub/release-104/fasta/homo_sapiens/pep/Homo_sapiens.GRCh38.pep.all.fa.gz).

2)  Generate the BLAST protein database 

``` markdown
makeblastdb -in UP000005640_9606.fasta.gz -dbtype prot -out human_proteome_uniprot
```
This command will generate three files with name "human_proteome_uniprot" and extensions `.phr`, `.pin` and `.psq`. They can be found in the [human_proteome_blastdb](https://github.com/vicruiser/3Dmapper/tree/master/example/1-makestructuraldb/human_proteome_blastdb) folder.

### Download PDB files

If you would like to retrieve structural data for proteins that currently do not have structure in PDB, you can download all the files in PDB and rely on sequence homology to find structural homologs. To reproduce our example, we downloaded PDBs and AlphaFold2 models related to the transcripts of interest. These files can be found in the [pdbs](https://github.com/vicruiser/3Dmapper/tree/master/example/1-makestructuraldb/pdbs) folder.

### Execute `makestructuraldb`
In Terminal, `cd` to *1-makestructuraldb* and execute the following code:

``` markdown
makestructuraldb --pdb input_pdbs.txt --blast_db human_proteome_blastdb/human_proteome_uniprot --pident 95
```
The inputs are [list](https://github.com/vicruiser/3Dmapper/blob/master/example/1-makestructuraldb/input_pdbs.txt) and [human_proteome](https://github.com/vicruiser/3Dmapper/tree/master/example/1-makestructuraldb/human_proteome_blastdb)


### Output

The corresponding output can be found in folder [structural_db](https://github.com/vicruiser/3Dmapper/tree/master/example/1-makestructuraldb/structural_db). For the selected input PDBs, structural information was found for 11 proteins (see [structuralDB](https://github.com/vicruiser/3Dmapper/tree/master/example/1-makestructuraldb/structural_db/structuralDB)). 



