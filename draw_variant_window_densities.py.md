# Description
<p align="center">
    <img src="https://github.com/user-attachments/assets/5380a5a0-3fb9-4698-b18d-f8925b536401" width="900"><br>
<em><b>Published example</b>: Density of heterozygous SNPs for kidas (Martes zibelina x Martes martes) individual T87. From Tomarovsky et al, 2026.   </em>
</p>

# Options
| Option | Usage | Type | Description | Comment | 
| --- | --- | --- | --- | --- |


# Examples
## Example A1.
```bash
draw_variant_window_densities.py -i input/mustela_putorius.10x.musnig.bwa.gatk4.snp.good.masked.mean49.max2.5.min0.5.hetero.vcf.gz  \
                                 -o example_A1 \
                                 -w 1000000 \
                                 -s 100000 \
                                 -a input/mustela_nigripes.v2.smithsonian.chr.whitelist  \
                                 -z input/mustela_nigripes.v2.smithsonian.chr.orderlist \
                                 -n input/mustela_nigripes.v2.smithsonian.raw.fasta.len \
                                 --scaffold_syn_file input/mustela_nigripes.v2.smithsonian.chr.syn  \
                                 --syn_file_key_column 1 \
                                 --syn_file_value_column 0 \
                                 --density_thresholds 0,0.1,0.5,0.75,1.0,1.25,1.5,2.0,2.5 \
                                 --hide_track_label \
                                 --rounded
```
<img width="3100" alt="example_A1" src="https://github.com/user-attachments/assets/db743834-bcc1-4703-a1ea-ed46975c02af" />

## Example_B1. Simple plot...
```bash
draw_variant_window_densities.py -i input/common.data.track.bed \
    -t bedgraph -l 'SNP Densities' --colormap jet  \
    -n input/common.scaffold.len --hide_track_label --rounded \
    -o example_B1 \
    --output_formats png
```
<img width="3205" alt="example_B1" src="https://github.com/user-attachments/assets/f388763a-b75d-411d-9069-ce11537942db" />

## Example_B2. Centromeres...
```bash
draw_variant_window_densities.py -i input/common.data.track.bed \
    -t bedgraph -l 'SNP Densities' --colormap jet  \
    --centromere_bed input/common.scaffold.centromere.bed \
    -n input/common.scaffold.len --hide_track_label --rounded \
    -o example_B2 \
    --output_formats png
```
<img width="3205" alt="example_B2" src="https://github.com/user-attachments/assets/91cb3e8e-3375-4a53-8548-fde0bf510ad6" />

## Example_B3. Centromeres + Syn file...
```bash
draw_variant_window_densities.py -i input/common.data.track.bed \
    -t bedgraph -l 'SNP Densities' --colormap jet  \
    --centromere_bed input/common.scaffold.centromere.bed \
    --scaffold_syn_file input/common.scaffold.syn --syn_file_key_column 0 --syn_file_value_column 1 \
    -n input/common.scaffold.len --hide_track_label --rounded \
    -o example_B3 \
    --output_formats png
```
<img width="3058" alt="example_B3" src="https://github.com/user-attachments/assets/035288af-535d-4aed-9dd3-0a8d708db654" />

## Example_B4. Centromeres + Syn file + Whitelist...
```bash
draw_variant_window_densities.py -i input/common.data.track.bed \
    -t bedgraph -l 'SNP Densities' --colormap jet  \
    --centromere_bed input/common.scaffold.centromere.bed \
    --scaffold_syn_file input/common.scaffold.syn --syn_file_key_column 0 --syn_file_value_column 1 \
    -n input/common.scaffold.len --scaffold_whitelist input/example_B4.scaffold.whitelist \
    --hide_track_label --rounded \
    -o example_B4 \
    --output_formats png
```
<img width="3058" alt="example_B4" src="https://github.com/user-attachments/assets/0d87f8a2-cb75-424e-939b-619e79073894" />

## Example_B5. Centromeres + Syn file + Whitelist + Orderlist...
```bash
draw_variant_window_densities.py -i input/common.data.track.bed \
    -t bedgraph -l 'SNP Densities' --colormap jet  \
    --centromere_bed input/common.scaffold.centromere.bed \
    --scaffold_syn_file input/common.scaffold.syn --syn_file_key_column 0 --syn_file_value_column 1 \
    -n input/common.scaffold.len --scaffold_whitelist input/example_B5.scaffold.whitelist \
    --scaffold_orderlist input/example_B5.scaffold.orderlist \
    --hide_track_label --rounded \
    -o example_B5 \
    --output_formats png
```
<img width="3058" alt="example_B5" src="https://github.com/user-attachments/assets/4be943b9-6f65-4655-a8f9-9e71f35d0179" />

## Example_B6. Orderlist has scaffolds absent in whitelist...
```bash
draw_variant_window_densities.py -i input/common.data.track.bed \
    -t bedgraph -l 'SNP Densities' --colormap jet  \
    --centromere_bed input/common.scaffold.centromere.bed \
    --scaffold_syn_file input/common.scaffold.syn --syn_file_key_column 0 --syn_file_value_column 1 \
    -n input/common.scaffold.len --scaffold_whitelist input/example_B6.scaffold.whitelist \
    --scaffold_orderlist input/example_B6.scaffold.orderlist \
    --hide_track_label --rounded \
    -o example_B6 \
    --output_formats png
```
<img width="3058" alt="example_B6" src="https://github.com/user-attachments/assets/262b5bc8-06b1-49c9-8c88-7226b204f96f" />

## Example_B7. Whitelist has scaffolds absent in the orderlist...
```bash
draw_variant_window_densities.py -i input/common.data.track.bed \
    -t bedgraph -l 'SNP Densities' --colormap jet  \
    --centromere_bed input/common.scaffold.centromere.bed \
    --scaffold_syn_file input/common.scaffold.syn --syn_file_key_column 0 --syn_file_value_column 1 \
    -n input/common.scaffold.len --scaffold_whitelist input/example_B7.scaffold.whitelist \
    --scaffold_orderlist input/example_B7.scaffold.orderlist \
    --hide_track_label --rounded \
    -o example_B7 \
    --output_formats png
```
<img width="3058" alt="example_B7" src="https://github.com/user-attachments/assets/0db9e220-1116-405f-ace2-ffffc0fd1513" />

## Example_B8. Additional height for the plot ...
```bash
draw_variant_window_densities.py -i input/common.data.track.bed \
    -t bedgraph -l 'SNP Densities' --colormap jet  \
    --centromere_bed input/common.scaffold.centromere.bed \
    --scaffold_syn_file input/common.scaffold.syn --syn_file_key_column 0 --syn_file_value_column 1 \
    -n input/common.scaffold.len --scaffold_whitelist input/example_B8.scaffold.whitelist \
    --scaffold_orderlist input/example_B8.scaffold.orderlist \
    --hide_track_label --rounded \
    -o example_B8 \
    --output_formats png \
    --figure_header_height 2
```
<img width="3058" alt="example_B8" src="https://github.com/user-attachments/assets/8a49bad6-911d-442e-bdca-ecff488f3b22" />



# References
1. Tomarovsky AA, Totikov AA, Bulyonkova TM, Perelman PL, Abramov AV, Serdyukova NA, ..., and Kliver S. 2026. Genomics of Sable (_Martes zibellina_) × Pine Marten (_Martes martes_) Hybridization. _Genome Biol Evol_ 18:evag018. https://doi.org/10.1093/gbe/evag018
