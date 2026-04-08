# Input formats

MACE scripts can accept various formats as an input, and it vary from script to script. For a particular list of allowed inputs for a specific script check _Format Overview_ paragraph of a script's help message. 

# Format overview

## General formats

| Format | Code* | Extension | Header** | CS*** |  Input for | Description |
| :----: | :---: | :-------: | :------: | :---: | :--------: | :---------: |
| BED | bed | .bed | No | # | draw_features.py |  |
| GFF | gff | .gff | No | # | draw_features.py |  |
| GTF | gtf | .gtf | No | # | draw_features.py |  |
| VCF | vcf | .vcf | Yes | # | draw_variant_window_densities.py |  |
| BLAST6 | blast6 | .blast6 | No | # | draw_features.py |  |
| Table | table | .tsv, .tbl | Yes | # | draw_features.py |  |
| PSL | psl | .psl | Yes | # | draw_synteny.py, draw_macrosynteny.py |  |

_* code of format used in script options_

_** Allowed or not_

_*** Comment symbol, comment line should start from it_

## Derivative or MACE-specific formats

| Format | Parent | Code* | Extension | Header** | Comment*** | Input for | Columns |  Description | Source |
| :----: | :----: | :---: | :-------: | :------: | :--------: | :-------: | :-----: | :---------: | :----: |
| Colored BED | BED | bed_colored | .color.bed | No | No | draw_features.py | 4 | The forth column contains color code | MACE |
| BED track | BED | bed_track | .track.bed | No | No | draw_features.py | 5 | The forth and fifth columns contains numerical value and color code | MACE |
| BED with header | BED | bed_with_header | .header.bed | No | # | draw_features.py | ~ | Arbitrary number of columns. It is not BED compatible. | MACE |
| BedGraph | BED | bed | .bedgraph | No | # | draw_features.py | 4 | The forth column contains numerical value | https://genome.ucsc.edu/goldenpath/help/bedgraph.html |
| Colored BedGraph | BedGraph | bedgraph_colored | .color.bedgraph | No | No | draw_features.py | 5 | The fifth column contains color. Synonym for 'BED track' | MACE |
| Colored Table | Table | table_colored | .color.table | No | No | draw_features.py | ~ | Arbitrary number of columns. Contains color column. | MACE |
| Colored BLAST6 | BLAST6 | blast6_colored | .color.blast6 | Yes | # | draw_features.py | ~ | BLAST6 format with header and color column. | MACE |

# Examples
## General formats
1. **BED**.
All columns except first three are ignored. Comment lines are allowed and must start from '#'. NO HEADER ALLOWED!

2. **GFF**. Only coordinates are used. Comment lines are allowed and must start from '#'.\n"

3. **GTF**. Only coordinates are used. Comment lines are allowed and must start from '#'.\n"

4. **VCF**.

5. **BLAST6**.
  BLAST output 6 format.

6. **BLAST6**.

5. **PSL**.

7. **Table** or *tsv with header* A tab separated table WITH a header line. Scaffold, start and end columns must be set via script options.

## Derivative or MACE-specific formats

1. **Colored BED**. BED format with four columns: 'scaffold', 'start', 'end', 'color'. Comment lines are not allowed. NO HEADER!
2. **BED track**. BED format with five columns: 'scaffold', 'start', 'end', 'value', 'color'. Comment lines are not allowed. NO HEADER!
3. **BED with header**. 'BED' format without track lines, but WITH a header line. Not a true BED!
4. **BedGraph**. A synonym to 'bed'. Fourth column of bedgraph is ignored.
5. **Colored BedGraph**. A synonym to '**BED track**'.
6. **Colored table**. A tab separated table with a header line. Scaffold, start, end and color columns must be set via script options.
7. **Colored BLAST6**. BLAST tab6 format with header and additional color column. Set color column via script options. Names of other columns are ignored
