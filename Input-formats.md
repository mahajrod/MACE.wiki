# Input formats

MACE scripts can accept various formats as a main input. The set of allowed formats vary from script to script. For a particular list of allowed inputs for a specific script check the paragraph below and/or a script's help message. 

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
| PSL | psl | .psl | No | # | draw_synteny.py, draw_macrosynteny.py |  |

_* code of format used in script options_

_** Allowed or not_

_*** Comment symbol, comment line should start from it_

## Derivative or MACE-specific formats

| Format | Parent | Code* | Extension | Header** | CS*** | Input for | Columns |  Description | Source |
| :----: | :----: | :---: | :-------: | :------: | :--------: | :-------: | :-----: | :---------: | :----: |
| Colored BED | BED | bed_colored | .color.bed | No | No | draw_features.py | 4 | The forth column contains color code | MACE |
| BED track | BED | bed_track | .track.bed | No | No | draw_features.py | 5 | The forth and fifth columns contains numerical value and color code | MACE |
| BED with header | BED | bed_with_header | .header.bed | No | # | draw_features.py | ~ | Arbitrary number of columns. It is not BED compatible. | MACE |
| BedGraph | BED | bed | .bedgraph | No | # | draw_features.py | 4 | The forth column contains numerical value | https://genome.ucsc.edu/goldenpath/help/bedgraph.html |
| Colored BedGraph | BedGraph | bedgraph_colored | .color.bedgraph | No | No | draw_features.py | 5 | The fifth column contains color. Synonym for 'BED track' | MACE |
| Colored Table | Table | table_colored | .color.table | No | No | draw_features.py | ~ | Arbitrary number of columns. Contains color column. | MACE |
| Colored BLAST6 | BLAST6 | blast6_colored | .color.blast6 | Yes | # | draw_features.py | ~ | BLAST6 format with header and color column. | MACE |

_* code of format used in script options_

_** Allowed or not_

_*** Comment symbol, comment line should start from it_

# Examples
## General formats
1. **BED**. 

Most MACE scripts use only first three (coordinate) columns: scaffold_id, start and end. Comment lines are allowed and must start from '#'. NO HEADER ALLOWED! This format uses zero-based and right-open interval coordinate system similar to those used in Python.

_Example 1._
```
scaf_1	7400000	8850000
scaf_1	9210000	9410000
scaf_1	9710000	12950000
scaf_2	90710000	102950000
```
_Example 2._
```
scaf_1	7400000	8850000	1450000	+
scaf_1	9210000	9410000	200000	-
scaf_1	9710000	12950000	3240000	-
scaf_2	90710000	102950000	102950000	+
```

2. **GFF**. 

Standard GFF format. Most MACE scripts use only coordinates. Comment lines are allowed and must start from '#'. This format uses one-based and closed interval coordinate system

_Example 1._
```
HiC_scaffold_20	manual	gene	24429492	24429911	.	-	.	ID=PRM3;Name=PRM3
HiC_scaffold_20	manual	transcript	24429492	24429911	.	-	.	ID=PRM3.t1;Parent=PRM3
HiC_scaffold_20	manual	exon	24429492	24429911	.	-	.	ID=PRM3.t1.exon1;Parent=PRM3.t1
HiC_scaffold_20	manual	CDS	24429577	24429855	.	-	.	ID=PRM3.t1.cds;Parent=PRM3.t1
HiC_scaffold_20	manual	transcript	24429492	24429911	.	-	.	ID=PRM3.t2;Parent=PRM3
HiC_scaffold_20	manual	exon	24429492	24429911	.	-	.	ID=PRM3.t2.exon1;Parent=PRM3.t2
HiC_scaffold_20	manual	CDS	24429577	24429798	.	-	.	ID=PRM3.t2.cds;Parent=PRM3.t2
HiC_scaffold_20	manual	gene	24431096	24431808	.	-	.	ID=PRM2;Name=PRM2
HiC_scaffold_20	manual	transcript	24431096	24431808	.	-	.	ID=PRM2.t1;Parent=PRM2
HiC_scaffold_20	manual	exon	24431096	24431808	.	-	.	ID=PRM2.t1.exon1;Parent=PRM2.t1
HiC_scaffold_20	manual	CDS	24431256	24431711	.	-	.	ID=PRM2.t1.cds;Parent=PRM2.t1
```

3. **GTF**. 

Standard GTF format. Most MACE scripts use only coordinates. Comment lines are allowed and must start from '#'. This format uses one-based and closed interval coordinate system

_Example 1._
```
FNWR01000043.1	exonerate:protein2genome:local	gene	5299527	5336330	4100	-	.	gene_id GEN00000001;sequence BAE53380.1;gene_orientation +
FNWR01000043.1	exonerate:protein2genome:local	cds	5336145	5336330	.	-	.	gene_id GEN00000001 ; transcript_id GEN00000001 ; 
FNWR01000043.1	exonerate:protein2genome:local	exon	5336145	5336330	.	-	.	gene_id GEN00000001 ; transcript_id GEN00000001 ; insertions 0 ; deletions 0
```

4. **VCF**. 

Standard VCF format. Most MACE scripts use only coordinates. Comment lines are allowed and must start from '#'. This format uses one-based and closed interval coordinate system.

_Example 1._
```
##fileformat=VCFv4.2
##contig=<ID=ptg000001l,length=113954112>
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	default
ptg000001l	6149	.	G	C	4.9	PASS	.	GT:GQ:DP:AD:VAF:PL	0/1:4:13:9,4:0.307692:2,0,6
ptg000001l	63238402	.	T	TTA	28.2	PASS	.	GT:GQ:DP:AD:VAF:MID:PL	0/1:28:36:18,13:0.361111:small_model:28,0,43
ptg000001l	63239090	.	G	T	40.5	PASS	.	GT:GQ:DP:AD:VAF:MID:PL	0/1:40:35:15,20:0.571429:small_model:40,0,48
ptg000001l	63239415	.	C	T	39.3	PASS	.	GT:GQ:DP:AD:VAF:MID:PL	0/1:38:34:14,20:0.588235:small_model:39,0,44

```

5. **BLAST6**. BLAST output 6 format.

_Example 1._
```
ptg000001c	NC_011582.1	99.723	11911	32	1	5104	17014	11910	1	0.0	21811
ptg000001c	NC_011582.1	92.655	1838	121	12	844	2679	16172	14347	0.0	2634
ptg000001c	NC_011582.1	95.692	441	9	9	17391	17830	16172	15741	0.0	701
ptg000002l	NC_011582.1	99.721	10029	28	0	1	10029	1882	11910	0.0	18366
ptg000002l	NC_011582.1	99.792	2402	4	1	17471	19872	1	2401	0.0	4407
```

6. **Table** or *tsv with header*. 

A flexible tab separated table WITH a header line. Scaffold, start and end columns must be set via script options. Coordinate system can be either zero-based (with right-open intervals) or one-based (with closed intervals). MACE scripts by default assume zero-based coordinate system, for one-based system set corresponding option.

_Example 1._

```
source	scaffold	start	end	level
annotation	scaf_1	7400000	8850000	23.4
roh	scaf_1	9210000	9410000	5	blue
prediction	scaf_1	9710000	12950000	1.3
prediction	scaf_2	90710000	102950000	7.9
```

7. **PSL**.

Standard PSL format.

```
16  4 0 0 0 0 0 0 +-  INSR_HUMAN  1382  1146  1166  chr3  198022430 49928628  49928688  1 20, 1146, 148093742,
23  13  0 0 0 0 0 0 +-  INSR_HUMAN  1382  1143  1179  chr3  198022430 195608992 195609100 1 36, 1143, 2413330,
22  12  0 0 0 0 0 0 +-  INSR_HUMAN  1382  1145  1179  chr19 59128983  10463672  10463774  1 34, 1145, 48665209
```
## Derivative or MACE-specific formats

1. **Colored BED**. 

BED format with four columns: 'scaffold', 'start', 'end', 'color'. Comment lines are not allowed. NO HEADER!

_Example 1._
```
scaf_1	7400000	8850000	white
scaf_1	9210000	9410000	blue
scaf_1	9710000	12950000	#F54927
scaf_2	90710000	102950000	#25A97C
```

2. **BED track**. 

BED format with five columns: 'scaffold', 'start', 'end', 'value', 'color'. Comment lines are not allowed. NO HEADER!

_Example 1._
```
scaf_1	7400000	8850000	23.4	white
scaf_1	9210000	9410000	5	blue
scaf_1	9710000	12950000	1.3	#F54927
scaf_2	90710000	102950000	7.9	#25A97C
```

3. **BED with header**. 

'BED' format without track lines, but WITH a header line. Not a true BED!

_Example 1._
```
scaffold	start	end	value	strand
scaf_1	7400000	8850000	23.4	+
scaf_1	9210000	9410000	5	+
scaf_1	9710000	12950000	1.3	-
scaf_2	90710000	102950000	7.9	+
```

4. **BedGraph**. 

_Example 1._
```
scaf_1	7400000	8850000	23.4
scaf_1	9210000	9410000	5
scaf_1	9710000	12950000	1.3
scaf_2	90710000	102950000	7.9
```

5. **Colored BedGraph**. 

A synonym to '**BED track**'.

_Example 1._
```
scaf_1	7400000	8850000	23.4	white
scaf_1	9210000	9410000	5	blue
scaf_1	9710000	12950000	1.3	#F54927
scaf_2	90710000	102950000	7.9	#25A97C
```

6. **Colored table**. 

A tab separated table with a header line. Scaffold, start, end and color columns must be set via script options.

_Example 1._
```
source	scaffold	start	end	level	coloration
annotation	scaf_1	7400000	8850000	23.4	white
roh	scaf_1	9210000	9410000	5	blue
prediction	scaf_1	9710000	12950000	1.3	#F54927
prediction	scaf_2	90710000	102950000	7.9	#25A97C
```

7. **Colored BLAST6**. 

BLAST tab6 format with header and additional color column. Set color column via script options. Names of other columns are ignored

_Example 1._
```
qseqid	sseqid	pident	length	mismatch	gapopen	qstart	qend	sstart	send	evalue	bitscore	color
ptg000001c	NC_011582.1	99.723	11911	32	1	5104	17014	11910	1	0.0	21811	blue
ptg000001c	NC_011582.1	92.655	1838	121	12	844	2679	16172	14347	0.0	2634	green
ptg000001c	NC_011582.1	95.692	441	9	9	17391	17830	16172	15741	0.0	701	red
ptg000002l	NC_011582.1	99.721	10029	28	0	1	10029	1882	11910	0.0	18366	#3198FF
```
