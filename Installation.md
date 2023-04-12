## Dependencies

### Manual installation
Prior installation, the following dependencies MUST be installed. 

-   BLAST standalone software version >= 2.6. Follow these [instructions](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download) to download and use the command line tool.
-   Python > 3.6
-   R version > 3.5
-   [GNU parallel](https://www.gnu.org/software/parallel/)

### Automatically installed

-   BCFtools 1.13
-   HTSlib 1.13
-   R packages: seqinr 4.2-4, reshape2 1.4.4, data.table 1.13.6, dplyr 1.0.4, plyr 1.8.6, bio3d 2.4-2, stringr 1.4.0, tidyr 1.1.2, flock 0.5, veriNA3d 1.0.3

## Installation of command line application

Execute in Terminal the following code:

``` bash
git clone https://github.com/vicruiser/3Dmapper.git
cd 3Dmapper
pip install . 
sh r_dependencies.sh
```

Congratulations, 3Dmapper is ready to use! 