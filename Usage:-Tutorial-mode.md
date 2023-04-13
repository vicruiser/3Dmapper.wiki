## <a name="makevardb"></a>  3. Split variants / annotated positions files with `makevariantsdb`

Similar the previous step,to accelerate the mapping process, we need to split variants or annotated positions files by individual transcript IDs. 

### Input files

#### Variants file

The input annotated genomic variants file must be either in [VCF](https://en.wikipedia.org/wiki/Variant_Call_Format), [VEP](https://www.ensembl.org/info/docs/tools/vep/vep_formats.html#defaultout) or [MAF](https://docs.gdc.cancer.gov/Data/File_Formats/MAF_Format/) default format. Additionally, a VEP-like format is admissible which must contain at least the following columns: 

    Uploaded_variation
    Gene
    Feature
    Consequence
    Protein_position
    Amino_acids

#### Positions file

If we want to *map a set of positions to protein structures that are NOT mutations*, we have to create a "positions" file. Its format imitates the one of variants files. More specifically, the easiest way to generate a "positions file" is to replicate the VEP-like format, keeping the same column names but adding some modifications. 

An example of a position file would be: 

    Uploaded_variation: contains the position ID
    Gene: can be aprotein ID
    Feature: can be a protein ID
    Consequence: description of this position, if any. Examples could be "conserved_position", "functional_position", etc 
    Protein_position: position in the protein sequence
    Amino_acids: corresponding amino acid

This file it is not only useful to map positions or variants to protein structures, but also to find analogous positions of one protein in other protein structures across evolution. For example, if we have identified interesting positions in the spike protein of SARS-CoV-2, we can map this positions not only to the true structure, but also to other protein homologs like the spikes of MERS and SARS-CoV, avoiding the obstacle of manual alignment and mapping. 

### Split files

If the input is an annotated VCF, VEP or VEP-like file we can split it entering the following: 
``` markdown
makevariantsdb -vf variants.vep 
```
If it is a MAF file, then use: 
``` markdown
makevariantsdb -maf variants.maf 
```

### Output
The following directories and files are generated:

    |__DBs
         |_____makevariantsdb.log
         |_____makevariantsdb.report
         |_____varDB
                |_____transcript_ID1.txt
                |_____transcript_ID2.txt        
                |_____...        
                |_____transcript_IDn.txt        

By default, a directory called *DBs* is created containing files *makevariantsdb.log* and *makevaraintsdb.report*, which inform about the the executed command and the *varDB* directory which contains the splitted files by individual transcript ID.

## <a name="mapper"></a>  4. Map variants

Now we are ready to map positions or variants to protein structures. To this extent, as an example, we can execute the following: 

``` markdown
mapper -pid protID  -psdb DBs/psdb -vdb DBs/varDB -ids dict.txt  -csv -l
```

Input arguments: 

- `-pid`: can be a single or a list of protein, transcripts or gene IDs 
- `-ids`: takes a **CSV** file with 3 columns, with **fixed column names** that are **"geneID","transcriptID"** and **"protID"** which contains the conversion between these 3 IDs. More specifically, this conversion file must contain the IDs appearing in the structural dataset and the positions/variants files. In other words, if the structural dataset was generated with a UniProt target proteome, then the protID column would contain UniProt IDs. Additionally, if we use a variants file generated with VEP, then the geneID and transcriptID would correspond to Ensembl IDs. 
- `-csv`: it tells `mapper`to write the results in an output format. `hdf`format is also avaialble. 
- `-l`, `--location`: maps variants or positions and classify them according to their possible location. If this argument is not True, results are reported only in then  which are: 
  - Interface: positions mapping to the computed interfaces
  - Structure: positions mapping to the rest of the structure, i.e.: it does not include interface residues. 
  - Unmapped : positions mapping to the protein sequence but not structure was found for this piece of sequence. 
  - NonCoding: positions that are not in protein coding genes.


To learn about additional arguments, run ``` mapper -h ```.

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