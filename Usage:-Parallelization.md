


# Paralellization

## with Joblib
To run `makeinterfacesdb` and `mapper` in parallel, activate the option `-p` or `--parallel` and specify the number of cores you want to use at the same time with `-j` or `--jobs`.

## in a computer cluster
In cluster computing, the option of using parallelization with joblib is not always the optimal approach. Instead, submitting individual tasks is possible as an strategy of parallelization using job arrays or greasy as the results will be appended to the same output file. In 3Dmapper, this option is avaialble for `makeinterfacesdb` and `mapper`. Below you can find two examples on how to run this 

``` markdown
makeinterfacedb -pdb file1.pdb --blast_db target_proteome_db
makeinterfacedb -pdb file2.pdb --blast_db target_proteome_db
makeinterfacedb -pdb file3.pdb --blast_db target_proteome_db
...
makeinterfacedb -pdb fileN.pdb --blast_db target_proteome_db
```

``` markdown
mapper -pid protID1  -psdb DBs/psdb -vdb DBs/varDB -ids dict.txt  -csv -l
mapper -pid protID2  -psdb DBs/psdb -vdb DBs/varDB -ids dict.txt  -csv -l
mapper -pid protID3  -psdb DBs/psdb -vdb DBs/varDB -ids dict.txt  -csv -l
...
mapper -pid protIDN  -psdb DBs/psdb -vdb DBs/varDB -ids dict.txt  -csv -l
```

## with GNU parallel
The splitting process of `makepsdb` and `makevariantsdb` can be greatly improved thanks to GNU parallel \nocite{Tange2011a}. Activate this option with `-p` or `--parallel` and specify the number of cores you want to use at the same time with `-j` or `--jobs`. Manual installation of GNU parallel is required for this step. 