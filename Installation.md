## Dependencies

### Manual installation
Prior 3Dmapper installation, the following dependencies MUST be installed. 

-   BLAST standalone software version >= 2.6. Follow these [instructions](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download) to download and use the command line tool.
-   Python > 3.6
-   R version > 3.5
-   [GNU parallel](https://www.gnu.org/software/parallel/)

## 3Dmapper command line application installation

Execute in Terminal the following code:

``` bash
git clone https://github.com/vicruiser/3Dmapper.git
cd 3Dmapper
pip install . 
sh r_dependencies.sh
```

Congratulations, 3Dmapper is ready to use! 