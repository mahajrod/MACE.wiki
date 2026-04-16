# Description
<p align="center">
    <img src="https://github.com/user-attachments/assets/947443c7-359a-40f0-b64e-2bf18c3d50e1" width="900"><br>
<em><b>Published example</b>: Macrosynteny between Mustelinae species (MNIG - NVIS) and some other Mustelidae (ELUT and MFOI). From Totikov et al, 2026. </em>
</p>


# Options
| Option | Usage | Type | Description | Comment | 
| --- | --- | --- | --- | --- |


# Examples
## Example A1. Basic example. Plot is controlled by files from the input/martes_data...
```bash
draw_macrosynteny.py -i input/martes_data --genome_orderlist MZIB,MMAR,MFOI,MFLA  \
                     -o example_A1 \
                     --title "Macrosynteny between martes species" \
                     --syn_file_key_column 0 --syn_file_value_column 1 \
                     --chromosome_label_fontsize 7 --genome_label_fontsize 11 \
                     --min_len_threshold 1000000 \
                     --remove_same_coords_blocks --remove_nested_blocks \
                     --output_formats svg 
```
<img width="1748" height="589" alt="example_A1" src="https://github.com/user-attachments/assets/165aebdc-95ce-4a5f-a733-24229f5266c1" />

## Example A2. Plot is mostly controlled by a config file. orderlist, invertlist, targetstrandswitchlist and querystrandswitchlis are ignored...
```bash
draw_macrosynteny.py -i input/martes_data --genome_orderlist MZIB,MMAR,MFOI,MFLA  \
                     --genome_config input/example_A2.conf \
                     -o example_A2 \
                     --title "Macrosynteny between martes species" \
                     --syn_file_key_column 0 --syn_file_value_column 1 \
                     --chromosome_label_fontsize 7 --genome_label_fontsize 11 \
                     --min_len_threshold 1000000 \
                     --remove_same_coords_blocks --remove_nested_blocks \
                     --output_formats svg 
```
<img width="1739" height="580" alt="example_A2" src="https://github.com/user-attachments/assets/dca1c78c-a4c5-4997-9517-4916f5551869" />

# References
1. Totikov AA, Tomarovsky AA, Perelman PL, Bulyonkova TM, Serdyukova NA, Yakupova AR, ..., and Kliver S. 2026. Comparative Genomics and Phylogenomics of the Mustelinae Lineage (Mustelidae, Carnivora). _Genome Biol Evol_ 18:evag014. https://doi.org/10.1093/gbe/evag014
