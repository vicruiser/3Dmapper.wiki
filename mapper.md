Now we are ready to map positions or variants to protein structures. 

### Input arguments: 

Input arguments of the program:

* `-pid, --prot-id`: one or more IDs of protein, transcripts or genes provided via command line or from a file
* `-vid, --var-id`: single or list of variants ids provided via command line or from a file
* `-psdb`: interfaces database directory (required)
* `-vdb`, --vardb: variants database directory (required)
* `-o, --out`: output directory (default: ./3dmapper_results)
* `--id_mapping`: file that contains the conversion of protein, transcripts and gene IDs and optionally APPRIS isoforms IDs (required)
* `-i, --isoform`: if available in the ID mapping file, this parameter can filter by a single or a list of APPRIS isoforms. The principal isoform is set by default. Options are: principal1, principal2, ...
* `-c, --consequence`: filter by variant or position consequence type (default: None)
* `-d, --dist`: threshold of interface maximum distance allowed in angstroms. By default, the maximum value will be the one selected in makeinterfacedb
* `--pident`: threshold of sequence identity (percentage) (default: 20)
* `-e, --evalue`: threshold of evalue (default: None)
* `-f, --force`: force to overwrite? Inactive by default (default: False)
* `-a, --append`: two or more calls to the program write are able to append results to the same output file (default: False)
* `-p, --parallel`: parallelize process (default: False)
* `-j, --jobs`: number of jobs to run in parallel (default: 1)
* `-v, --verbose`: print progress (default: False)
* `-l, --location`: map all variants and detect their location (default: False)
* `-csv`: write the mapped data to a CSV file (default: False)
* `-hdf`: write the mapped data to an HDF5 file using HDFStore (default: False)