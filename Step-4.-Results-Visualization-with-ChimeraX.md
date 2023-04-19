To visualize the mapping [results](https://github.com/vicruiser/3Dmapper/tree/master/example/3-mapper/3dmapper_results/csv) obtained in [Step 3](https://github.com/vicruiser/3Dmapper/wiki/Step-3.-Map-Variants-with-Structural-Database), execute the following code:

``` markdown
makevisualization -p list_pdbs.txt --pdb_list -i ../3-mapper/3dmapper_results/csv/InterfacePositions_pident20.0_isoform_all_consequence_all.csv --force -s ../3-mapper/3dmapper_results/csv/StructurePositions_pident20.0_isoform_all_consequence_all.csv -is sphere

```
The generated Chimera scripts are [here](https://github.com/vicruiser/3Dmapper/tree/master/example/4-makevisualization/chimerax_scripts). Below you can visualize examples of the execution of two of the scripts. 

**Figure 1**. PDB 2vyr with variants mapped to the interface (in red) and to the structure (in blue). 
![](https://github.com/vicruiser/3Dmapper/blob/master/docs/example_2vyr.png)

**Figure 2**. AlphaFold2 model O15151 with variants mapped to the structure (in blue) and chain colored in a red-blue gradient representing pLDDT scores (red, high pLDDT and blue low pLDDT). 
![](https://github.com/vicruiser/3Dmapper/blob/master/docs/example_AF_O15151.png)

