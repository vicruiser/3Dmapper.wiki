To map the variants with the previously generated structural database, we need to follow these steps:

1. Open the terminal and navigate to the 3-mapper directory in the 3Dmapper repository.

2. Execute the following command:

```bash
mapper -pid P09769 O15151 -psdb ../1-makestructuraldb/structural_db/structuralDB/ -vdb ../2-makevariantsdb/DBs/varDB/ --id_mapping dict_geneprot_GRCh38_uniprot.txt -csv -a -l
```

This command maps the variants to the protein structures in the structural database and produces four CSV files containing information about the variants based on whether they are mapped to the interface, structure, not mapped, or non-coding.

*  Input files: 

    * [ID mapping table](https://github.com/vicruiser/3Dmapper/blob/master/example/3-mapper/dict_geneprot_GRCh38_uniprot.txt)
    * [structuralDB](https://github.com/vicruiser/3Dmapper/tree/master/example/1-makestructuraldb/structural_db/structuralDB)
    * [varDB](https://github.com/vicruiser/3Dmapper/tree/master/example/2-makevariantsdb/DBs/varDB)

3. Once the command has finished executing, you can find the resulting CSV files in the [3-mapper directory](https://github.com/vicruiser/3Dmapper/tree/master/example/3-mapper/3dmapper_results/csv). Note that the columns of these files contain information present in both the variants and the structural database files.

Congratulations! Mapping of variants to the structural database is now complete. Great job!