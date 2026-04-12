# Auxiliary files

MACE scripts often require or allow an option to use various auxiliary files. They provider an opportunity to include addition information, filter input, or adjust visualization.

# List of MACE auxiliary files
<p align="center">
  <h2 align="center">General files</h1>
</p>

| File type | Extension | Format | Header* | CS** | Description |
| :-------: | :-------: | :----: | :-----: | :--: | :---------: |
| length file | .len | TSV | No | # | Two column ('scaffold_id' and 'length' ) tab-separated file. NO HEADER. |
| syn file | .syn | TSV | No | # | Two ('scaffold_id' and 'length' ) or more column  tab-separated file. If it contains more than two columns, indexes (0-based) of columns containing scaffold ids must be set via script options. NO HEADER. |
| whitelist | .whitelist | ID | No | # | One column file with ids of scaffolds from a whitelist (one scaffold per line). Always must contain original ids of scaffolds even if synonym file is set |
| orderlist | .orderlist | ID | No | # | One column file with ordered ids of scaffolds (one scaffold per line). Scaffolds from whitelist absent in the orderlist are drawn last. If synonym file is set, orderlist MUST contain renamed ids of scaffolds |
| invertlist | .invertlist | ID | No | # | One column file with ids of scaffolds to invert on the plot (one scaffold per line). If synonym file is set, invertlist MUST contain renamed ids of scaffolds |
| centromere bed | .centromere.bed | BED | No | # | Three column BED file. Provides coordinates of centromeres. NO HEADER. |
| highlight bed | .highlight.bed | bed_colored | No | No | Four column BED file with fourth column containing color. NO HEADER. NO COMMENT LINES. |
| masking file | .mask.bed | BED | No | # | Three column BED file with masked regions |
| masking bedgraph | .mask.bedgraph | BEDgraph | No | # | Bedgraph file with counts of masked bases for each window |
| coverage bedgraph | .cov | BEDgraph | No | # | Bedgraph file with **mean or median** coverage for each window |
| mean coverage bedgraph | .mean.cov | BEDgraph | No | # | Bedgraph file with **mean**  coverage for each window |
| median coverage bedgraph | .median.cov | BEDgraph | No | # | Bedgraph file with **median** coverage for each window |
| legend file | .legend | TSV | No | No | Two column ('entry' and 'color') tab-separated file. NO HEADER. NO COMMENT LINES. |
| horizontal track subgroup file ||||| NOT IMPLEMENTED YET |
| vertical track group file ||||| NOT IMPLEMENTED YET |
| horizontal track group file ||||| NOT IMPLEMENTED YET |

<p align="center">
  <h2 align="center">Synteny related files</h1>
</p>

| File type | Extension | Format | Header* | CS** | Description |
| :-------: | :-------: | :----: | :-----: | :--: | :---------: |
| query switch strand list | .queryswitchstrandlist | ID | No | # | One column file with ids of query scaffolds to invert during calculation of synteny type (one scaffold per line). Selected scaffold are NOT inverted on the plot. If synonym file is set, queryswitchstrandlist MUST contain renamed ids of scaffolds |
| target switch strand list | .targetswitchstrandlist | ID | No | # | One column file with ids of query scaffolds to invert during calculation of synteny type (one scaffold per line). Selected scaffold are NOT inverted on the plot. If synonym file is set, targetswitchstrandlist MUST contain renamed ids of scaffolds |
| scaffold color list | .scaffold.color | TSV | No | No | Two column ('scaffold' and 'color') tab-separated file. NO HEADER. NO COMMENT LINES. |

_* Allowed or not_

_** Comment symbol, comment line should start from it_
