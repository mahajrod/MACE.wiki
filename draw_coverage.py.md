# Description
<p align="center">
    <img src="https://github.com/user-attachments/assets/a11473bf-98e3-4e4a-8173-b4ec588f6aaa" width="900"><br>
<em><b>Published example</b>: Coverage of the Mustela nivalis (the least weasel) individual S8606. From Totikov et al, 2026. </em>
</p>

# Options
| Option | Usage | Type | Description | Comment | 
| --- | --- | --- | --- | --- |


# Examples
## Example Example A1. Use a table with median and mean coverages to show both...
```bash
draw_coverage.py -i input/nemertina_coverage.table.gz \
                 -t table -o example_A1 \
                 -n input/nemertina_coverage.len \
                 --scaffold_whitelist input/nemertina_coverage.whitelist \
                 --scaffold_orderlist input/nemertina_coverage.orderlist \
                 -w 100000 -s 10000 --rounded --coverage_column_name median,mean -m 21,24 \
                 --output_formats png
```
<img width="3200" alt="example_A1" src="https://github.com/user-attachments/assets/3db60954-978b-49d9-93b0-1882564822ca" />

## Example A2. Use the same table to show only median coverages...
```bash
draw_coverage.py -i input/nemertina_coverage.table.gz \
                 -t table -o example_A2 \
                 -n input/nemertina_coverage.len \
                 --scaffold_whitelist input/nemertina_coverage.whitelist \
                 --scaffold_orderlist input/nemertina_coverage.orderlist \
                 -w 100000 -s 10000 --rounded --coverage_column_name median -m 21 \
                 --output_formats png
```
<img width="3200" alt="example_A2" src="https://github.com/user-attachments/assets/597b20ad-4f60-4a65-88cf-b1d47254c21d" />

## Example A3. Use bedgraph with median coverage track as input...
```bash
draw_coverage.py -i input/nemertina_coverage.median.bedgraph \
                 -t bedgraph -o example_A3 \
                 -n input/nemertina_coverage.len \
                 --scaffold_whitelist input/nemertina_coverage.whitelist \
                 --scaffold_orderlist input/nemertina_coverage.orderlist \
                 -w 100000 -s 10000 --rounded -m 21 \
                 --output_formats png
```
<img width="3200" alt="example_A3" src="https://github.com/user-attachments/assets/5360c4f9-0085-48e4-adc7-25d3e75165df" />

## Example A4. Use bedgraph with mean coverage track as input...
```bash
draw_coverage.py -i input/nemertina_coverage.mean.bedgraph \
                 -t bedgraph -o example_A4 \
                 -n input/nemertina_coverage.len \
                 --scaffold_whitelist input/nemertina_coverage.whitelist \
                 --scaffold_orderlist input/nemertina_coverage.orderlist \
                 -w 100000 -s 10000 --rounded -m 24 \
                 --output_formats png
```
<img width="3200" alt="example_A4" src="https://github.com/user-attachments/assets/edc429cb-38b7-4344-baf5-2168ffc90e07" />


## Example A5. Use bedgraph with median coverage track as input and hide track labels...
```bash
draw_coverage.py -i input/nemertina_coverage.median.bedgraph \
                 -t bedgraph -o example_A5 \
                 -n input/nemertina_coverage.len \
                 --scaffold_whitelist input/nemertina_coverage.whitelist \
                 --scaffold_orderlist input/nemertina_coverage.orderlist \
                 -w 100000 -s 10000 --rounded -m 21 \
                 --hide_track_label \
                 --output_formats png
```
<img width="2700" alt="example_A5" src="https://github.com/user-attachments/assets/7bf09a70-7983-4524-a262-08df34252fdc" />


# References
1. Totikov AA, Tomarovsky AA, Perelman PL, Bulyonkova TM, Serdyukova NA, Yakupova AR, ..., and Kliver S. 2026. Comparative Genomics and Phylogenomics of the Mustelinae Lineage (Mustelidae, Carnivora). _Genome Biol Evol_ 18:evag014. https://doi.org/10.1093/gbe/evag014
