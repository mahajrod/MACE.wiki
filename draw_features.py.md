# Description
<p align="center">
    <img src="https://github.com/user-attachments/assets/0a3c059e-d7a2-42eb-b0f3-989368771090" width="600"><br>
<em><b>Main example</b>: Runs of homozigosity for Martes zibelina (sable) individual 10xmzib. From Tomarovsky et al, 2026.  </em>
</p>


# Options
| Option | Usage | Type | Description | Comment | 
| --- | --- | --- | --- | --- |


# Examples
## Example A1. Simple command for BED file as an input...
```bash
draw_features.py -i input/common.records.bed -n input/common.scaffold.len -t bed -o example_A1 \
                 --output_formats png
```
<img width="3240" alt="example_A1" src="https://github.com/user-attachments/assets/1677bb19-49aa-4471-b7a5-5d64ec1b85bd" />


## Example A2. Hide track labels...
```bash
draw_features.py -i input/common.records.bed -n input/common.scaffold.len -t bed -o example_A2 \
                 --hide_track_label \
                 --output_formats png
```
<img width="2740" alt="example_A2" src="https://github.com/user-attachments/assets/8637e47d-9298-49b1-b34c-59be78493c21" />

## Example A3. 
Hidden track labels and rounded ends of chromosomes...
```bash
draw_features.py -i input/common.records.bed -n input/common.scaffold.len -t bed -o example_A3 \
                 --hide_track_label --rounded \
                 --output_formats png
```
<img width="2740" alt="example_A3" src="https://github.com/user-attachments/assets/2dd74929-14ae-4859-8273-3d0bf02d791d" />


## Example A4. Hidden track labels, rounded ends of chromosomes, and renamed chromosomes...
```bash
draw_features.py -i input/common.records.bed -n input/common.scaffold.len -t bed -o example_A4 \
                 --hide_track_label --rounded  --scaffold_syn_file input/common.scaffold.syn \
                 --syn_file_key_column 0 --syn_file_value_column 1 \
                 --output_formats png
```
<img width="2593" alt="example_A4" src="https://github.com/user-attachments/assets/3fa7d603-ad24-4a61-aaea-f157d1b0e23b" />

## Example A5. 'BED' file with header as input...
```bash
draw_features.py -i input/common.records_header.bed -n input/common.scaffold.len -t bed_with_header -o example_A5 \
                 --hide_track_label --rounded  --scaffold_syn_file input/common.scaffold.syn \
                 --syn_file_key_column 0 --syn_file_value_column 1 \
                 --output_formats png
```
<img width="2593" alt="example_A5" src="https://github.com/user-attachments/assets/ec22ba24-dadd-4fe3-a0ed-7600119a5914" />


## Example A6. 'BED' file with header as input but parsed as a table format (tsv file with header)...
```bash
draw_features.py -i input/common.records_header.bed -n input/common.scaffold.len -t table -o example_A6 \
                 --scaffold_column_name scaffold --start_column_name start --end_column_name end  \
                 --hide_track_label --rounded  --scaffold_syn_file input/common.scaffold.syn \
                 --syn_file_key_column 0 --syn_file_value_column 1 \
                 --output_formats png
```
<img width="2593" alt="example_A6" src="https://github.com/user-attachments/assets/8ac03524-02b0-44d8-95cc-73df5fe7b9d1" />

## Example A7. Syn file and centromere bed...
```bash
draw_features.py -i input/common.records.bed -n input/common.scaffold.len -t bed \
                 --centromere_bed input/common.scaffold.centromere.bed -o example_A7 \
                 --hide_track_label --rounded  --scaffold_syn_file input/common.scaffold.syn \
                 --syn_file_key_column 0 --syn_file_value_column 1 \
                 --output_formats png
```
<img width="2593" alt="example_A7" src="https://github.com/user-attachments/assets/a686db5b-24fe-4455-bc87-54f1b3a87a23" />

## Example A8. Syn file, centromere bed and orderlist...
```bash
draw_features.py -i input/common.records.bed -n input/common.scaffold.len -t bed \
                 --centromere_bed input/common.scaffold.centromere.bed -o example_A8 \
                 --hide_track_label --rounded  --scaffold_syn_file input/common.scaffold.syn \
                 --syn_file_key_column 0 --syn_file_value_column 1 \
                 --scaffold_orderlist input/example_A8.scaffold.orderlist \
                 --output_formats png
```
<img width="2593" alt="example_A8" src="https://github.com/user-attachments/assets/36ee0ec5-e15b-4c1d-9386-833e3a119d94" />

## Example A9. Syn file, centromere bed, orderlist and whitelist (A9)...
```bash
draw_features.py -i input/common.records.bed -n input/common.scaffold.len -t bed \
                 --centromere_bed input/common.scaffold.centromere.bed -o example_A9 \
                 --hide_track_label --rounded  --scaffold_syn_file input/common.scaffold.syn \
                 --syn_file_key_column 0 --syn_file_value_column 1 \
                 --scaffold_orderlist input/example_A9.scaffold.orderlist \
                 --scaffold_whitelist input/example_A9.scaffold.whitelist \
                 --output_formats png
```
<img width="2593" alt="example_A9" src="https://github.com/user-attachments/assets/a1653e6f-0583-4e8c-a13c-e9a4e8a5f16b" />


## Example A10. Syn file, centromere bed, orderlist and a different whitelist(A10)...
```bash
draw_features.py -i input/common.records.bed -n input/common.scaffold.len -t bed \
                 --centromere_bed input/common.scaffold.centromere.bed -o example_A10 \
                 --hide_track_label --rounded  --scaffold_syn_file input/common.scaffold.syn \
                 --syn_file_key_column 0 --syn_file_value_column 1 \
                 --scaffold_orderlist input/example_A10.scaffold.orderlist \
                 --scaffold_whitelist input/example_A10.scaffold.whitelist \
                 --output_formats png
```
<img width="2593" alt="example_A10" src="https://github.com/user-attachments/assets/c84550bc-9315-4b47-81a0-543d847fc57f" />

# References
1. Tomarovsky AA, Totikov AA, Bulyonkova TM, Perelman PL, Abramov AV, Serdyukova NA, ..., and Kliver S. 2026. Genomics of Sable (_Martes zibellina_) × Pine Marten (_Martes martes_) Hybridization. _Genome Biol Evol_ 18:evag018. https://doi.org/10.1093/gbe/evag018
