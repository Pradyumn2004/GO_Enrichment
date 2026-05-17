# GO Enrichment — Pradyumn Kejriwal (23114081)

Genomic BED files for transcription start sites (TSS) and promoter regions, used in regulation studies, overlap analysis, and genome-browser visualization.

## Files

### `genes_tss.bed`

Transcription start site coordinates per gene.

| Column | Description |
|--------|-------------|
| Chromosome | Chromosome identifier |
| Start | Start coordinate (0-based) |
| End | End coordinate |
| Gene Name | Gene identifier |
| Score | Optional score |
| Strand | `+` or `-` |

### `promoter.bed`

Promoter regions upstream of TSS sites.

## BED format

Tab-delimited intervals:

```text
chromosome    start    end    annotation
```

Example:

```text
chr1    12000    12500    GeneA
```

## Example usage

```bash
# Overlap promoters with ChIP-seq peaks
bedtools intersect -a promoter.bed -b peaks.bed

# Overlap TSS with promoters
bedtools intersect -a genes_tss.bed -b promoter.bed
```

## Compatible tools

BEDTools, UCSC Genome Browser, IGV, SAMtools, Bioconductor, pybedtools, pyranges
