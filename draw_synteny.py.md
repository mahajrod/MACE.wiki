# Description
<p align="center">
    <img src="https://github.com/user-attachments/assets/fb17b82f-ab53-4abc-bd75-bd892f2bef48" width="900"><br>
<em><b>Published example</b>: Synteny between Mustela putorius (domestic ferret genome, target, 2n=40) and Mustela nigripes (black-footed ferret, reference, 2n=38). From Kliver et al, 2023. </em>
</p>

# Options
| Option | Usage | Type | Description | Comment | 
| --- | --- | --- | --- | --- |


# Examples
## Example A1. Synteny between single query and reference...
```bash
draw_synteny.py -i ../../../common_files/martes_synteny/ --synteny_format psl \
                -o example_A1 --output_formats png \
                --reference MFOI --query_orderlist MZIB \
                --use_original_colors --rounded --stranded --hide_track_label
```
<img width="3460" alt="example_A1 initial_min_block_len_0" src="https://github.com/user-attachments/assets/2e855c83-ceef-4ace-937b-5687a3c679a2" />

## Example A2. Synteny between multiple queries and reference...
```bash
draw_synteny.py -i ../../../common_files/martes_synteny/ --synteny_format psl \
                -o example_A2 --output_formats png \
                --reference MFOI --query_orderlist MZIB,MMAR,MFLA \
                --use_original_colors --rounded --stranded
```
<img width="3960" alt="example_A2 initial_min_block_len_0" src="https://github.com/user-attachments/assets/c738e7cc-60ee-4e05-8a06-aaf05bd7af2e" />

# References
1. Kliver S, Houck ML, Perelman PL, Totikov A, Tomarovsky A, Dudchenko O, ..., and Koepfli K-P. 2023. Chromosome-length genome assembly and karyotype of the endangered black-footed ferret (_Mustela nigripes_). _Journal of Heredity_:esad035. https://doi.org/10.1093/jhered/esad035

