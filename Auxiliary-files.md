# Auxiliary files

MACE script often require or allow an option to use various auxiliary files. They allow to provide addition information, filter input, or adjust visualization.

# List of auxiliary files

| File type | Extension | Format | Header* | CS** | Description |
| :-------: | :-------: | :----: | :-----: | :--: | :---------: |
| length file | .len | TSV | No | # | Two column ('scaffold_id' and 'length' ) tab-separated file. NO HEADER. |
| centromere bed | .centromere.bed | BED | No | # | Three column BED file. Provides coordinates of centromeres. NO HEADER. |
| highlight bed | .highlight.bed | bed_colored | No | No | Four column BED file with fourth column containing color. NO HEADER. NO COMMENT LINES. |
| masking file | .mask.bed | BED | No | # | Three column BED file with masked regions |
| masking bedgraph | .mask.bedgraph | BEDgraph | No | # | Bedgraph file with counts of masked bases |
| legend file | .legend | TSV | No | No | Two column ('legend text' and 'color') tab-separated file. NO HEADER. NO COMMENT LINES. |
| horizontal track subgroup file ||||| NOT IMPLEMENTED YET |
| vertical track group file ||||| NOT IMPLEMENTED YET |
| horizontal track group file ||||| NOT IMPLEMENTED YET |
